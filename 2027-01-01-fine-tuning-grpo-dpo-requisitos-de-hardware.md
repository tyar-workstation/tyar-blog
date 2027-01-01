---
title: "Fine-tuning com GRPO e DPO: requisitos de hardware"
slug: "fine-tuning-grpo-dpo-requisitos-de-hardware"
description: "Quanta VRAM o fine-tuning por reforço (GRPO, DPO, PPO) exige, por que a geração de respostas pesa tanto e como dividir as GPUs entre treino e vLLM."
date: "2027-01-01"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["GRPO", "DPO", "PPO", "aprendizado por reforço em LLM", "TRL", "vLLM colocate", "Unsloth"]
focus_keyword: "fine-tuning com GRPO"
link_terms: ["GRPO", "fine-tuning por reforço", "DPO", "treino de modelo de raciocínio"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanta VRAM preciso para treinar um LLM com GRPO?"
    a: "Com QLoRA em 4 bits, a Unsloth indica cerca de 1 GB de VRAM por bilhão de parâmetros como regra inicial; LoRA em 16 bits pede de 2 a 4 vezes mais. Prompts e respostas longos e mais gerações por prompt aumentam a conta. Em implementações padrão, um 8B com 20 mil tokens de contexto e 8 gerações foi estimado em 510,8 GiB."
  - q: "GRPO usa menos memória que PPO?"
    a: "Sim. O PPO clássico mantém o modelo em treino, um modelo de referência, um modelo de recompensa e um modelo de valor. O GRPO elimina o modelo de valor, usando a média das recompensas de um grupo de respostas, e pode trocar o modelo de recompensa por funções de recompensa em código."
  - q: "DPO precisa de uma GPU maior que o fine-tuning supervisionado?"
    a: "Normalmente um pouco maior. Por padrão, o DPOTrainer do TRL usa como referência o estado inicial do modelo, que fica congelado durante o treino. A opção precompute_ref_log_probs calcula as probabilidades de referência antes do treino e descarta o modelo de referência, economizando memória."
  - q: "É melhor colocar o vLLM nas mesmas GPUs do treino ou em GPUs separadas?"
    a: "Em uma ou duas GPUs, o modo colocate (padrão do TRL) compartilha a memória entre geração e treino. Com 8 GPUs ou mais, o modo servidor dedica parte das placas à geração; o exemplo da documentação usa 4 GPUs para o vLLM e 4 para o treino."
---

# Fine-tuning com GRPO e DPO: requisitos de hardware

Fine-tuning com GRPO exige mais memória e mais tempo de GPU do que o ajuste supervisionado comum, porque a cada passo o modelo precisa gerar várias respostas por prompt antes de aprender com elas. O DPO fica no meio: não gera respostas durante o treino, mas mantém um modelo de referência. Na prática, o servidor é dimensionado pela soma de dois motores na mesma máquina: o de treino e o de inferência.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **GRPO** gera um grupo de respostas por prompt, pontua cada uma e treina o modelo a favorecer as melhores. Sem modelo de valor, gasta menos memória que o PPO, mas a geração vira o gargalo.
- **Regra inicial (Unsloth):** em QLoRA 4 bits, cerca de 1 GB de VRAM por bilhão de parâmetros; LoRA 16 bits pede de 2 a 4 vezes mais.
- **Contexto e número de gerações** pesam tanto quanto o tamanho do modelo: 8 gerações de 20 mil tokens em um 8B somaram 510,8 GiB em uma implementação padrão.
- **DPO** mantém por padrão uma cópia congelada do modelo inicial como referência; pré-calcular as probabilidades de referência libera essa memória.
- Em servidores de 8 GPUs, separar placas para geração (vLLM) e para treino é o arranjo documentado pelo TRL.

## O que muda entre SFT, DPO, PPO e GRPO?

No fine-tuning supervisionado (SFT), o modelo aprende a copiar respostas de exemplo. As técnicas de preferência e reforço ensinam o modelo a preferir respostas melhores, e é isso que está por trás dos [modelos de raciocínio e do seu impacto no hardware](https://blog.tyar.com.br/modelos-de-raciocinio-llm-impacto-no-hardware/).

| Técnica | O que fica na memória | Gera respostas durante o treino? | Impacto no hardware |
|---|---|---|---|
| SFT (LoRA/QLoRA) | Modelo em treino | Não | Base de comparação |
| DPO | Modelo em treino + referência congelada | Não (usa pares prontos) | Pesos extras da referência, salvo se pré-calculada |
| PPO | Modelo em treino, referência, recompensa e valor | Sim | O mais pesado: até quatro modelos |
| GRPO | Modelo em treino (+ referência se houver termo de KL) | Sim, várias por prompt | Sem modelo de valor, mas soma motor de inferência e cache de contexto |

O artigo do DeepSeekMath apresentou o GRPO como uma variante do PPO que melhora o raciocínio matemático "otimizando o uso de memória do PPO". A Unsloth resume a diferença: no GRPO, o modelo de valor é removido e substituído por estatísticas de várias chamadas de recompensa, e o modelo de recompensa pode ser trocado por funções de recompensa escritas em código.

No TRL, biblioteca de treino da Hugging Face, o coeficiente de KL (`beta`) do GRPO vem como 0,0 por padrão, "o que significa que o termo de divergência KL não é usado". Se a equipe ativar o KL para manter o modelo próximo do original, precisa contar também com a memória da referência.

## Por que o GRPO consome tanta memória?

Porque a mesma GPU precisa, ao mesmo tempo, de dois conjuntos de memória. A Unsloth descreve: o motor de inferência (pesos e cache de contexto) e o motor de treino (pesos, ativações, gradientes e estados do otimizador).

A documentação do TRL lista quatro etapas por passo: gerar as respostas, calcular a vantagem, estimar o KL e calcular a perda. A primeira domina. Nas palavras do TRL, gerar respostas com o `generate` do próprio modelo "é o gargalo", e por isso o treino usa o vLLM para a geração. Se você ainda está escolhendo motor de inferência, veja [vLLM, SGLang ou TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

O exemplo da Unsloth mostra a escala do problema, para um Llama 3.1 8B com 20 mil tokens de contexto e 8 gerações por prompt:

| Item de memória | Unsloth | Implementação padrão + FA2 |
|---|---|---|
| Treino | 42 GiB | 414 GiB |
| Cálculo do GRPO (logits) | 9,8 GiB | 78,3 GiB |
| Inferência (pesos duplicados) | 0 GiB | 16 GiB |
| Cache de contexto (20K) | 2,5 GiB | 2,5 GiB |
| **Total** | **54,33 GiB** | **510,8 GiB** |

*Fonte: Unsloth, Reinforcement Learning Guide. Números do próprio fornecedor.*

Dois pontos práticos saem dessa tabela. Primeiro, o número de gerações multiplica o contexto: a Unsloth explica que um contexto máximo de 6.144 tokens no Qwen3-32B com 2 gerações equivale a 12.288 tokens, e o GRPO precisa de pelo menos 2 gerações. Segundo, a otimização de software muda a ordem de grandeza da máquina. O mesmo treino pode caber em uma GPU de 80 GB ou pedir um servidor inteiro. O comportamento do cache está detalhado em [KV cache e contexto longo na memória da GPU](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).

## Quanta VRAM cada cenário pede?

Referências publicadas pela Unsloth para GRPO:

| Cenário | Configuração citada | Memória |
|---|---|---|
| Modelos até 1,5B | Unsloth, 1 GPU | 5 GB de VRAM |
| Modelos até ~16B (Llama 3.1 8B, Phi-4 14B) | Unsloth, 1 GPU | 16 GB de VRAM |
| Llama 3.1 8B, QLoRA 4 bits | 1× H100 80 GB | até 47.500 tokens de contexto |
| Qwen3-32B, LoRA 16 bits | 1× H100 80 GB | até 6.144 tokens de contexto |
| Qwen2.5-3B, LoRA 16 bits, 8 gerações | A100 40 GB, 4K de contexto | 34 GiB sem Standby, 18 GiB com Standby |

O modo "Standby" da Unsloth compartilha os pesos entre vLLM e treino e libera o espaço do cache quando a etapa de treino precisa dele. A empresa ainda relata que, com TRL e LoRA sem essas otimizações, só conseguiu ajustar um modelo de 8B com contexto máximo de 1.024 tokens em uma H100 de 80 GB.

Para comparação com o ajuste supervisionado, as tabelas de QLoRA, LoRA e fine-tuning completo estão em [servidor para fine-tuning de LLM: GPU, VRAM e RAM](https://blog.tyar.com.br/servidor-para-fine-tuning-de-llm-gpu-vram-e-ram/).

## Como dividir as GPUs entre geração e treino?

O TRL oferece dois modos de usar o vLLM:

- **Colocate (padrão):** o vLLM roda dentro do processo de treino e divide a memória das mesmas GPUs. É o caminho para uma ou duas placas, com o risco de disputa de memória. A documentação recomenda ativar o modo sleep do vLLM (`vllm_enable_sleep_mode`) se faltar memória.
- **Servidor:** o vLLM roda em GPUs dedicadas e conversa com o treino por HTTP. No exemplo do TRL, um nó de 8 GPUs usa as GPUs 0 a 3 para o vLLM, com o modelo dividido por paralelismo de tensor, e as GPUs 4 a 7 para o treino. Os pesos são sincronizados via NCCL a cada passo do otimizador.

Para modelos grandes, o TRL afirma que o ZeRO Stage 3 é necessário, porque o modelo não cabe em uma GPU. O exemplo de 70B da documentação usa 4 nós de treino e 1 nó de vLLM, o que já é um cluster com rede de alta velocidade. As diferenças entre ZeRO e FSDP estão em [DeepSpeed ZeRO ou FSDP: memória por GPU no treino](https://blog.tyar.com.br/deepspeed-zero-ou-fsdp-memoria-por-gpu-no-treino/).

## Exemplos práticos de dimensionamento

**1. Prova de conceito de raciocínio em um modelo de 4B a 8B (GRPO + QLoRA).** Pelas referências da Unsloth, 16 GB já rodam; uma GPU de 48 a 96 GB dá folga para contextos longos e mais gerações por prompt. Esse perfil cabe em uma [workstation para IA sob medida](https://workstations.tyar.com.br/), que também serve para testar o modelo ajustado.

**2. Alinhamento de um 8B a 14B com DPO em pares de preferência.** Sem geração durante o treino, a conta se parece com a do LoRA, somada à referência congelada. Com `precompute_ref_log_probs`, o TRL calcula as probabilidades de referência antes e descarta esse modelo. Uma GPU de 80 a 96 GB atende com folga.

**3. GRPO em um 32B com LoRA 16 bits.** Na H100 de 80 GB, o teto de contexto citado é de 6.144 tokens com Unsloth. Para respostas de raciocínio longas, o caminho é um servidor com várias GPUs em modo servidor: parte delas gera, parte treina.

**4. GRPO em 70B.** Siga o desenho do TRL: vários nós de treino com ZeRO-3 e um nó para geração. Aqui entram rede RDMA, storage para checkpoints e agendador de jobs.

## Erros comuns

- **Dimensionar só pelo tamanho do modelo.** No GRPO, contexto × número de gerações pesa tanto quanto os parâmetros.
- **Ignorar o tempo de geração.** Mesmo com memória sobrando, o treino pode levar dias: o quick start do TRL com um modelo de 0,5B leva cerca de 1 dia em 8 GPUs.
- **Esquecer a referência do DPO ou do KL.** São pesos extras na VRAM se não forem pré-calculados ou desativados.
- **Rodar vLLM e treino nas mesmas GPUs em modo servidor.** O TRL alerta que isso pode causar erros de NCCL.
- **Comparar benchmarks de fornecedores como se fossem garantia.** Os ganhos da Unsloth são medições da própria empresa; valide com o seu modelo e o seu dataset.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega workstations, servidores e clusters para fine-tuning de LLM, incluindo o desenho de quantas GPUs ficam na geração e quantas no treino. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e, para treino em vários nós, as opções de [Cluster](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [Unsloth — Reinforcement Learning (RL) Guide](https://unsloth.ai/docs/get-started/reinforcement-learning-rl-guide)
- [Unsloth — Memory Efficient RL](https://unsloth.ai/docs/get-started/reinforcement-learning-rl-guide/memory-efficient-rl)
- [Hugging Face TRL — GRPO Trainer](https://huggingface.co/docs/trl/en/grpo_trainer)
- [Hugging Face TRL — vLLM Integration](https://huggingface.co/docs/trl/en/vllm_integration)
- [Hugging Face TRL — DPO Trainer](https://huggingface.co/docs/trl/en/dpo_trainer)
- [Shao et al. — DeepSeekMath (arXiv 2402.03300)](https://arxiv.org/abs/2402.03300)
