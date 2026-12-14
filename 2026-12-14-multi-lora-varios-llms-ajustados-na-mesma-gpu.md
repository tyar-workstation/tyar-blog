---
title: "Multi-LoRA: como servir vários LLMs ajustados na mesma GPU"
slug: "multi-lora-varios-llms-ajustados-na-mesma-gpu"
description: "Como o multi-LoRA serve dezenas de LLMs ajustados com um único modelo base na GPU: memória, vLLM, S-LoRA, Punica e como dimensionar o servidor na empresa."
date: "2026-12-14"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["multi-LoRA", "LoRA", "vLLM", "S-LoRA", "Punica", "adaptadores LoRA", "fine-tuning"]
focus_keyword: "multi-LoRA"
link_terms: ["multi-LoRA", "adaptadores LoRA", "vários modelos ajustados na mesma GPU"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é multi-LoRA?"
    a: "É servir vários adaptadores LoRA, cada um resultado de um fine-tuning diferente, sobre uma única cópia do modelo base carregada na GPU. Cada requisição escolhe o adaptador, e o servidor mistura requisições de adaptadores diferentes no mesmo lote."
  - q: "Quanto espaço ocupa um adaptador LoRA?"
    a: "Muito pouco em relação ao modelo. No artigo original do LoRA, com rank 4 aplicado às projeções query e value do GPT-3 175B, o checkpoint caiu de 350 GB para cerca de 35 MB. O modelo base de 350 GB continua necessário para a inferência."
  - q: "Multi-LoRA deixa a inferência mais lenta?"
    a: "Um pouco. A NVIDIA afirma que adaptadores dinâmicos aumentam a latência e reduzem a vazão em comparação com o modelo base ou com pesos mesclados. O Punica, por exemplo, mediu 2 ms adicionais por token, com vazão 12 vezes maior que sistemas que não compartilham o modelo base."
  - q: "Como habilitar multi-LoRA no vLLM?"
    a: "Inicie o servidor com --enable-lora e registre os adaptadores com --lora-modules nome=caminho. A requisição escolhe o adaptador pelo campo model. O parâmetro --max-lora-rank deve ser igual ao maior rank entre os adaptadores, porque valores maiores desperdiçam memória."
---

# Multi-LoRA: como servir vários LLMs ajustados na mesma GPU

Multi-LoRA é a técnica de manter uma única cópia do modelo base na GPU e aplicar, por requisição, o adaptador LoRA de cada fine-tuning (jurídico, atendimento, engenharia). Como cada adaptador ocupa megabytes, e não gigabytes, uma mesma GPU pode atender dezenas ou centenas de "modelos" ajustados, com custo extra pequeno de latência. Para a empresa, isso troca vários servidores dedicados por um servidor bem dimensionado.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Um adaptador LoRA é minúsculo: no GPT-3 175B, com rank 4, o checkpoint caiu de 350 GB para cerca de 35 MB.
- Mesclar o adaptador nos pesos elimina a latência extra, mas o modelo passa a atender uma tarefa só; manter separado permite misturar tarefas no mesmo lote.
- vLLM, NVIDIA NIM, S-LoRA e Punica servem vários adaptadores sobre um único modelo base; o S-LoRA relata vazão até 4 vezes maior que soluções ingênuas.
- O que dimensiona a GPU continua sendo o modelo base e o KV cache; os adaptadores somam pouco, desde que o rank máximo seja configurado com critério.
- Custo: alguns milissegundos por token. O Punica mediu 2 ms a mais por token.

## Por que a empresa acaba com vários modelos ajustados?

O caminho comum é este: o RAG resolve boa parte dos casos, mas algumas áreas precisam que o modelo adote formato, vocabulário ou estilo próprios, e aí entra o fine-tuning. A diferença de impacto no hardware entre as duas abordagens está em [fine-tuning ou RAG: impacto no hardware](https://blog.tyar.com.br/fine-tuning-ou-rag-impacto-no-hardware/). Em pouco tempo surgem um modelo para contratos, outro para tickets de suporte, outro para gerar SQL. Se cada um for um modelo completo, cada um ocupa a VRAM inteira de um modelo de 8B, 32B ou 70B parâmetros, e a conta de GPUs se multiplica.

O LoRA (Low-Rank Adaptation) muda essa conta. Em vez de alterar todos os pesos, o treinamento congela o modelo base e aprende duas matrizes pequenas, A e B, por camada adaptada. Segundo o artigo original, isso reduz os parâmetros treináveis em até 10.000 vezes e a memória de GPU no treino em cerca de 3 vezes: no GPT-3 175B, o consumo de VRAM caiu de 1,2 TB para 350 GB. O hardware do treino em si está em [servidor para fine-tuning de LLM: GPU, VRAM e RAM](https://blog.tyar.com.br/servidor-para-fine-tuning-de-llm-gpu-vram-e-ram/).

## Quanto ocupa um adaptador LoRA?

Para uma matriz de pesos de dimensão d × k, o LoRA adiciona B (d × r) e A (r × k), ou seja, r × (d + k) parâmetros, em que r é o rank. Exemplo de conta para uma única matriz 4.096 × 4.096:

| Rank (r) | Parâmetros extras por matriz | Em BF16 (2 bytes) |
|---|---|---|
| 8 | 65.536 | 128 KiB |
| 16 | 131.072 | 256 KiB |
| 64 | 524.288 | 1 MiB |
| Matriz original (sem LoRA) | 16.777.216 | 32 MiB |

Multiplique pelo número de matrizes adaptadas e de camadas e o adaptador completo fica na casa de dezenas a centenas de megabytes. A referência publicada: no GPT-3 175B, com r = 4 só nas projeções query e value, o checkpoint caiu de 350 GB para cerca de 35 MB. A NVIDIA cita 8, 16, 32 e 64 como ranks mais usados, e observa que ranks altos, como 64, se aproximam da capacidade de aprendizado de um fine-tuning completo.

## Mesclar ou manter os adaptadores separados?

Há duas formas de colocar um LoRA em produção:

| Forma | Como funciona | Vantagem | Limitação |
|---|---|---|---|
| Pesos mesclados | Calcula W = W0 + BA e serve como um modelo comum | Nenhuma latência extra | Um modelo atende uma tarefa; cada fine-tuning vira uma cópia completa |
| Multi-LoRA (adaptadores separados) | Modelo base único na GPU; adaptador escolhido por requisição | Dezenas ou milhares de tarefas na mesma GPU | Algum custo de latência e vazão |

O próprio artigo do LoRA aponta a limitação da mesclagem: não é simples agrupar no mesmo passo de inferência entradas de tarefas diferentes, com A e B diferentes, se eles foram absorvidos em W. A NVIDIA descreve a mesclagem como "mais simples, porém menos flexível" e recomenda adaptadores separados quando vários, ou mesmo centenas e milhares de LoRAs, compartilham o mesmo modelo base.

## Como os servidores de inferência fazem multi-LoRA?

O desafio técnico é processar no mesmo lote requisições que usam adaptadores diferentes, sem perder a eficiência do batching. As soluções principais:

| Solução | Como lida com vários adaptadores | Número publicado |
|---|---|---|
| vLLM | `--enable-lora`, adaptadores registrados com `--lora-modules`; a requisição escolhe pelo campo `model` | Sem números de vazão na documentação |
| S-LoRA (pesquisa) | Adaptadores na RAM do host, trazidos à GPU sob demanda; Unified Paging para adaptadores e KV cache | Milhares de adaptadores; vazão até 4x maior que HuggingFace PEFT e vLLM com suporte ingênuo a LoRA |
| Punica (pesquisa) | Kernel SGMV agrupa requisições de LoRAs diferentes; uma cópia do modelo base por GPU | Vazão 12x maior que sistemas de referência, com 2 ms a mais por token |
| NVIDIA NIM | GEMM em lote com CUTLASS; cache em camadas, adaptadores na GPU ou na RAM conforme o uso recente | Sem números publicados no anúncio |

No vLLM, três cuidados práticos. Primeiro, `--max-lora-rank` deve ser o maior rank entre os adaptadores que você vai usar; a documentação alerta que um valor muito maior que o necessário desperdiça memória e pode prejudicar o desempenho. Segundo, `--max-loras` e `--max-cpu-loras` controlam quantos adaptadores ficam ativos na GPU e quantos ficam em cache na memória do host. Terceiro, o carregamento dinâmico de adaptadores em tempo de execução (variável `VLLM_ALLOW_RUNTIME_LORA_UPDATING`) traz riscos de segurança e, segundo a documentação, não deve ser usado em produção fora de ambiente isolado e confiável. A escolha do motor de inferência como um todo está em [vLLM, SGLang ou TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

## Como dimensionar o servidor para multi-LoRA?

A regra é simples: dimensione como se fosse servir só o modelo base, e reserve uma margem para os adaptadores ativos. O que define a VRAM é:

1. **Pesos do modelo base**, na precisão escolhida (BF16, FP8 ou INT4).
2. **KV cache**, que cresce com usuários simultâneos e tamanho de contexto. Ele continua sendo o maior consumidor variável de memória; a conta está em [KV cache e contexto longo na memória da GPU](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).
3. **Slots de adaptadores** na GPU, proporcionais a `--max-loras` e ao rank máximo.
4. **RAM do host** para o cache de adaptadores inativos, que é barata em comparação com VRAM.

| Cenário | Arquitetura sugerida |
|---|---|
| 3 a 5 adaptadores de um modelo de 8B, poucos usuários | Uma GPU de 48 GB atende com folga; [workstation para IA sob medida](https://workstations.tyar.com.br/) para piloto |
| 10 a 30 adaptadores de um modelo de 32B, uso por vários departamentos | GPU de 96 GB ou duas GPUs, com RAM no host para cache dos adaptadores |
| Centenas de adaptadores (um por cliente ou por unidade) sobre um modelo de 70B | Servidor com várias GPUs e paralelismo de tensor, RAM ampla e storage NVMe para o repositório de adaptadores |

Uma alternativa é isolar áreas em partições de GPU com [MIG da NVIDIA](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/). Ela garante isolamento, mas cada partição carrega sua própria cópia do modelo base. Multi-LoRA faz o oposto: compartilha o modelo e economiza VRAM. Quando o isolamento entre áreas for exigência, combine as duas.

## Erros comuns

- **Mesclar todos os adaptadores.** Cada fine-tuning vira um modelo completo e a frota de GPUs cresce sem necessidade.
- **Rank máximo exagerado.** Configurar `--max-lora-rank` acima do maior adaptador real reserva memória que nunca é usada.
- **Ranks muito diferentes no mesmo servidor.** Um único adaptador de rank alto força slots maiores para todos; agrupe adaptadores por faixa de rank.
- **Ignorar o modelo base.** Todos os adaptadores precisam ter sido treinados sobre exatamente o mesmo modelo base (mesma versão e mesmos pesos).
- **Não medir com tráfego misto.** Testar só um adaptador esconde o custo do batching heterogêneo; meça TTFT e tokens por segundo com requisições de vários adaptadores ao mesmo tempo.
- **Carregamento dinâmico sem controle.** Liberar a carga de adaptadores via API em produção abre espaço para modelos não auditados.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations com GPU para IA, com mais de 25 anos de experiência e mais de 3.600 projetos. Partimos do seu cenário real (modelo base, número de adaptadores, usuários simultâneos e contexto) para definir GPU, RAM e storage, com marcas homologadas e suporte pós-venda. Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para inferência de LLM](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Hu et al. – LoRA: Low-Rank Adaptation of Large Language Models (arXiv 2106.09685)](https://arxiv.org/abs/2106.09685)
- [Sheng et al. – S-LoRA: Serving Thousands of Concurrent LoRA Adapters (arXiv 2311.03285)](https://arxiv.org/abs/2311.03285v3)
- [Chen et al. – Punica: Multi-Tenant LoRA Serving (arXiv 2310.18547)](https://arxiv.org/abs/2310.18547v1)
- [vLLM – LoRA Adapters (documentação)](https://docs.vllm.ai/en/stable/features/lora/)
- [NVIDIA Technical Blog – Seamlessly Deploying a Swarm of LoRA Adapters with NVIDIA NIM](https://developer.nvidia.com/blog/seamlessly-deploying-a-swarm-of-lora-adapters-with-nvidia-nim)
