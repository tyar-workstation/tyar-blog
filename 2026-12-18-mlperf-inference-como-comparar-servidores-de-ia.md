---
title: "MLPerf Inference: como usar para comparar servidores de IA"
slug: "mlperf-inference-como-comparar-servidores-de-ia"
description: "Como ler o MLPerf Inference para comparar servidores de IA: cenários Server, Offline e Interactive, divisão Closed, categoria Available e armadilhas."
date: "2026-12-18"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["MLPerf Inference", "MLCommons", "benchmark de servidor de IA", "TTFT e TPOT", "cenário Offline e Server", "inferência de LLM", "gpt-oss-120b"]
focus_keyword: "MLPerf Inference"
link_terms: ["MLPerf Inference", "MLPerf", "resultados do MLPerf", "benchmark MLCommons"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é o MLPerf Inference?"
    a: "É o conjunto de benchmarks de inferência mantido pelo consórcio MLCommons. Fabricantes e integradores submetem resultados de sistemas reais rodando modelos definidos (como gpt-oss-120b, DeepSeek-R1 e Llama 3.1), sob regras comuns de precisão e latência, e os resultados passam por revisão entre os participantes antes da publicação."
  - q: "Qual a diferença entre os cenários Offline, Server e Interactive?"
    a: "Offline mede vazão máxima com todas as requisições disponíveis de uma vez (processamento em lote). Server envia requisições em intervalos aleatórios (distribuição de Poisson) e exige respeitar limites de latência. Interactive usa a mesma lógica do Server, mas com limites bem mais rígidos de TTFT e TPOT, próximos de um chat em tempo real."
  - q: "Posso comparar um resultado Closed com um resultado Open?"
    a: "Não diretamente. Na divisão Closed todos usam o mesmo modelo da implementação de referência, o que permite comparar hardware e software lado a lado. Na Open é permitido trocar o modelo ou retreiná-lo, então o número mostra uma técnica, não uma comparação equivalente."
  - q: "O resultado do MLPerf vale para o meu servidor?"
    a: "Serve como referência relativa entre plataformas, não como promessa. O seu modelo, o tamanho dos prompts, a quantização, o motor de inferência e a versão do software mudam o resultado; só um teste com a sua carga confirma o desempenho."
---

# MLPerf Inference: como usar para comparar servidores de IA

O MLPerf Inference é o benchmark público mais usado para comparar servidores de IA, porque todos os participantes rodam os mesmos modelos sob as mesmas regras de precisão e latência, com revisão entre concorrentes. Para usá-lo numa decisão de compra, compare apenas resultados da divisão Closed, da categoria Available, no mesmo modelo e no mesmo cenário (Offline, Server ou Interactive), e normalize pelo número de GPUs.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O MLPerf Inference é publicado pelo MLCommons duas vezes por ano; a rodada v6.1 (setembro de 2026) teve 30 organizações e 486 resultados de datacenter e edge, segundo a cobertura da StorageReview.
- **Closed** compara hardware e software com o mesmo modelo; **Open** permite trocar ou retreinar o modelo e não serve para comparação direta.
- **Available** é hardware que se pode comprar ou alugar hoje; **Preview** e **RDI** ainda não estão à venda.
- O cenário certo depende do uso: **Offline** para lote, **Server** para API com usuários, **Interactive** para chat com resposta rápida.
- O mesmo hardware melhora de uma rodada para outra só com software, então compare resultados da mesma rodada.

## O que o MLPerf Inference mede?

O MLCommons define uma lista de modelos e conjuntos de dados, um nível mínimo de precisão e a forma de gerar a carga (pelo LoadGen). Cada participante roda esses testes no próprio sistema e publica vazão (amostras, consultas ou tokens por segundo) e, opcionalmente, consumo de energia. Na rodada v6.0, de abril de 2026, cinco dos onze testes de datacenter eram novos ou atualizados, entre eles um benchmark de LLM baseado no gpt-oss-120b, um DeepSeek-R1 ampliado com cenário interativo, o primeiro teste de geração de texto para vídeo e um de modelo de visão e linguagem (VLM). Na v6.1 entraram um teste de RAG de ponta a ponta (com gpt-oss-120B, gpt-oss-20B, e5-base-v2 e ColBERTv2) e um de agente para edge.

Para o comprador, o valor está em ter números auditados entre concorrentes, publicados com a lista completa de hardware e versões de software. Como o próprio MLCommons diz no anúncio da v6.0, os resultados trazem "informação técnica crítica para clientes que estão comprando e ajustando sistemas de IA".

## Como ler a tabela: divisão, categoria e cenário

Antes de olhar qualquer número, filtre três colunas.

| Campo | Opções | O que significa para quem compra |
|---|---|---|
| Divisão | Closed / Open | Closed usa o mesmo modelo da referência (comparação "maçã com maçã"). Open permite outro modelo ou retreino. |
| Categoria | Available / Preview / RDI | Available: componentes à venda ou para alugar na nuvem. Preview: precisa virar Available na rodada seguinte. RDI: experimental ou de uso interno. |
| Cenário | Offline / Server / Interactive | Lote, serviço com latência máxima ou serviço com latência de chat. |

Na Closed é permitida a calibração para quantização, mas não o retreino. Por isso um resultado em FP4 ou FP8 pode aparecer na Closed, desde que atinja a meta de precisão do teste, expressa como porcentagem da referência (por exemplo, 99% ou 99,9% da referência FP32 ou BF16, conforme o modelo). Se quiser entender por que a precisão numérica muda tanto a vazão, veja [quantização FP8 e INT4 e o efeito na memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

## Qual cenário corresponde ao meu uso?

No cenário **Offline**, todas as amostras (no mínimo 24.576) são entregues de uma vez e mede-se a vazão máxima. Corresponde a processamento em lote: resumir milhares de documentos durante a noite, classificar um acervo, gerar embeddings.

No cenário **Server**, as consultas chegam em intervalos aleatórios (distribuição de Poisson) e o sistema precisa respeitar um limite de latência por percentil. Nos LLMs, o limite é definido em TTFT (tempo até o primeiro token) e TPOT (tempo por token de saída). O cenário **Interactive** usa a mesma lógica, com limites mais apertados. Os valores das regras atuais:

| Modelo | Server: TTFT / TPOT | Interactive: TTFT / TPOT |
|---|---|---|
| Llama 2 70B | 2.000 ms / 200 ms | 450 ms / 40 ms |
| Llama 3.1 8B | 2.000 ms / 100 ms | 500 ms / 30 ms |
| Llama 3.1 405B | 6.000 ms / 175 ms | 4.500 ms / 80 ms |
| DeepSeek-R1 | 2.000 ms / 80 ms | 1.500 ms / 15 ms |
| gpt-oss-120b | 3.000 ms / 80 ms | 2.000 ms / 20 ms |

Um TPOT de 20 ms equivale a 50 tokens por segundo por usuário; 80 ms equivale a 12,5. Para um chatbot interno ou um copiloto de código, o Interactive se aproxima mais da experiência que o usuário espera; para uma API interna sem pressa, o Server basta. Essas métricas são as mesmas que recomendamos medir no seu ambiente, como explicado em [benchmark de LLM: como medir TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/).

## Como comparar dois servidores na prática

1. **Mesmo teste, mesma rodada.** Escolha um modelo próximo do seu (por exemplo, gpt-oss-120b para um LLM de porte médio, Llama 3.1 8B para modelos pequenos) e compare só resultados da mesma versão do benchmark.
2. **Closed + Available.** Descarte Open, Preview e RDI se a decisão é de compra imediata.
3. **Normalize por acelerador.** Um sistema com 72 GPUs sempre vence um com 8. Divida a vazão pelo número de aceleradores e compare também o custo e a energia da configuração inteira.
4. **Leia a ficha do sistema.** Ela traz GPU, CPU, memória, rede, motor de inferência e versões. Diferenças de software explicam boa parte do resultado; a escolha do motor é tema de [vLLM, SGLang ou TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).
5. **Olhe Server e Interactive, não só Offline.** A vazão em lote costuma ser a maior; o que importa para usuários simultâneos é quanto sobra quando a latência é cobrada.

Exemplo de como o software pesa: a Lambda relatou até 9% mais vazão no Llama 3.1 8B em um HGX B200 de 8 GPUs apenas ao atualizar de CUDA 12.9 para 13.1 entre rodadas. Na v6.1, a AMD informou ganhos de 28% (Offline) e 38% (Server) no gpt-oss-120b em um nó MI355X de 8 GPUs com o ROCm 7, e a Intel relatou 2,4 vezes mais vazão no Llama 3.1 8B (Server) em um Xeon 6980P sem trocar o silício. Ou seja, comparar um resultado antigo de uma plataforma com um recente de outra distorce a conclusão.

## Exemplo de uso num processo de compra

Uma empresa quer servir um LLM de 120 bilhões de parâmetros para cerca de 200 funcionários, com resposta fluida. O caminho:

| Etapa | O que fazer |
|---|---|
| 1. Escolher o teste | gpt-oss-120b, cenário Interactive (TTFT 2 s, TPOT 20 ms) |
| 2. Filtrar | Closed, Available, rodada v6.1 |
| 3. Normalizar | Tokens/s por GPU para cada plataforma candidata (por exemplo, H200, B200, RTX PRO 6000) |
| 4. Estimar | Quantos usuários simultâneos cabem por GPU com a sua taxa de uso, como em [chatbot interno: quantos usuários por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/) |
| 5. Validar | Prova de conceito com seus prompts e o seu motor de inferência |

Com as plataformas candidatas definidas, a comparação entre gerações e memória está em [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/). Para times menores que vão experimentar modelos antes de levar ao servidor, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) permite rodar os mesmos testes localmente.

## Erros comuns ao usar o MLPerf

- **Comparar sistemas de tamanhos diferentes sem normalizar.** O recorde de uma rodada costuma vir de racks com dezenas ou centenas de GPUs (a v6.1 teve uma execução com 512 GPUs MI355X em 64 nós).
- **Misturar Closed e Open.** Um ganho na Open pode vir de outro modelo ou de alteração na arquitetura, não do hardware.
- **Usar resultado Preview como prazo de entrega.** Preview só garante que o sistema será submetido como Available na próxima rodada.
- **Ignorar a energia.** Quando há medição de potência, ela é feita na tomada (AC) para o sistema inteiro, o que ajuda a comparar eficiência; nem todos os resultados trazem essa medição.
- **Tratar o número como garantia.** O teste usa um conjunto de dados fixo; prompts longos, RAG e contexto grande mudam o resultado. Leve a meta de desempenho para o [termo de referência do servidor de IA](https://blog.tyar.com.br/termo-de-referencia-servidor-de-ia-como-especificar/) e confirme na entrega com um [teste de aceitação e burn-in de GPU](https://blog.tyar.com.br/teste-de-aceitacao-servidor-de-ia-burn-in-gpu/).

Vale acompanhar também a mudança anunciada para 2027: segundo a StorageReview, o MLPerf Endpoints, com submissões contínuas a partir de outubro de 2026, vai substituir o MLPerf Inference como benchmark de datacenter.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations para IA, com mais de 25 anos de experiência e mais de 3.600 projetos. Usamos benchmarks públicos como ponto de partida, mas dimensionamos a partir do seu modelo, do número de usuários e da latência que o negócio exige, com marcas homologadas e suporte pós-venda.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU para inferência](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [MLCommons – MLPerf Inference: Datacenter (categorias, divisões e medição de energia)](https://mlcommons.org/benchmarks/inference-datacenter/)
- [MLCommons – Regras do MLPerf Inference (cenários, limites de TTFT/TPOT e metas de precisão)](https://github.com/mlcommons/inference_policies/blob/master/inference_rules.adoc)
- [MLCommons Releases New MLPerf Inference v6.0 Benchmark Results (GlobeNewswire, abr. 2026)](https://www.globenewswire.com/news-release/2026/04/01/3266801/0/en/mlcommons-releases-new-mlperf-inference-v6-0-benchmark-results.html)
- [StorageReview – MLPerf Inference v6.1: 5.7x per-accelerator gains, a 512-GPU run and Vera Rubin's first peer-reviewed numbers](https://www.storagereview.com/news/mlperf-inference-v6-1-5-7x-per-accelerator-gains-a-512-gpu-run-and-vera-rubins-first-peer-reviewed-numbers)
- [Lambda – MLPerf Inference v6.0: hardware leap, software maturity, research breakthrough](https://lambda.com/blog/lambdas-mlperf-inference-v6.0-hardware-leap-software-maturity-research-breakthrough)
