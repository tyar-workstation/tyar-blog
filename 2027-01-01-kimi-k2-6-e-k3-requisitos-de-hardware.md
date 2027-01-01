---
title: "Kimi K2.6 e Kimi K3: requisitos de hardware para rodar on-premise"
slug: "kimi-k2-6-e-k3-requisitos-de-hardware"
description: "Quanta GPU e memória o Kimi K2.6 (1T, INT4) e o Kimi K3 (2,8T, MXFP4) exigem on-premise: servidores de 8 GPUs, modo híbrido CPU+GPU e GGUF para testes."
date: "2027-01-01"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["Kimi K2.6", "Kimi K3", "Moonshot AI", "INT4 nativo", "MXFP4", "KTransformers", "HGX B300"]
focus_keyword: "Kimi K2.6 requisitos de hardware"
link_terms: ["Kimi K2.6", "Kimi K3", "requisitos de hardware do Kimi"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quantas GPUs são necessárias para rodar o Kimi K2.6 em produção?"
    a: "A referência publicada para a família K2 com pesos INT4 nativos é um servidor com 8 GPUs H200 ou 8 GPUs H20, com tensor parallel 8 no vLLM ou no SGLang. O K2.6 usa o mesmo método de quantização INT4 do K2 Thinking."
  - q: "Dá para rodar o Kimi K2.6 em uma workstation?"
    a: "Só para teste. Com a versão GGUF de 1,8 bit, uma GPU de 24 GB e 256 GB de RAM, a Unsloth relata cerca de 1 a 2 tokens/s. A regra é que disco, RAM e VRAM somados passem de 247 GB."
  - q: "O Kimi K3 cabe em um servidor de 8 GPUs?"
    a: "Os pesos MXFP4 ocupam cerca de 1,4 TB em memória. Um HGX B200 tem 1,4 TB no total, sem folga. Um HGX B300 tem 2,1 TB, o que comporta os pesos, mas contexto longo e muitos usuários pedem mais de um nó."
  - q: "Qual é a licença do Kimi K2.6 e do Kimi K3?"
    a: "O K2.6 usa a Modified MIT License. O K3 usa a Kimi K3 License, que traz condições extras para empresas de grande receita que revendem inferência. Leia o texto completo antes do uso comercial."
---

# Kimi K2.6 e Kimi K3: requisitos de hardware para rodar on-premise

O Kimi K2.6 tem 1 trilhão de parâmetros com pesos INT4 nativos e, em produção, pede um servidor de 8 GPUs de data center com HBM (a referência publicada é 8× H200 ou 8× H20). O Kimi K3, com 2,8 trilhões de parâmetros, ocupa cerca de 1,4 TB só de pesos e exige pelo menos um HGX B300 ou, na prática, um cluster com vários nós. Para avaliação, dá para rodar o K2.6 quantizado em uma máquina com 24 GB de VRAM e 256 GB de RAM, mas a 1 a 2 tokens/s.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Kimi K2.6:** 1T parâmetros totais, 32B ativos por token, 384 experts (8 por token), contexto de 256K, INT4 nativo, licença Modified MIT.
- **Kimi K3:** 2,8T parâmetros totais, 104B ativos, 896 experts (16 por token), contexto de 1M tokens, pesos MXFP4, download de 1,56 TB.
- **Produção com o K2.6:** servidor de 8 GPUs (H200 ou H20) com vLLM ou SGLang em tensor parallel 8.
- **Produção com o K3:** os pesos já enchem um HGX B200 (1,4 TB). Um HGX B300 (2,1 TB) é o mínimo na conta, e contexto longo leva a vários nós.
- **Orçamento menor:** modo híbrido CPU+GPU com KTransformers ou GGUF no llama.cpp, com vazão bem menor.

## O que são o Kimi K2.6 e o Kimi K3?

São modelos de pesos abertos da Moonshot AI, ambos do tipo MoE (Mixture of Experts). O K2.6 saiu em 20 de abril de 2026 e é a evolução do K2 Thinking, voltado a programação e agentes. O K3 teve a API lançada em 16 de julho de 2026 e os pesos publicados em 27 de julho. Quando saiu, foi apresentado como o maior modelo aberto já lançado. A página do K3 no Hugging Face já aponta uma versão mais nova, o Kimi K3.1-Pro.

Como todo MoE, eles precisam de memória para **todos** os parâmetros, mas calculam só com os ativos a cada token. Se esse conceito é novo para você, veja antes o artigo sobre [requisitos de hardware de modelos MoE](https://blog.tyar.com.br/modelo-moe-mixture-of-experts-requisitos-de-hardware/).

| Característica | Kimi K2.6 | Kimi K3 |
|---|---|---|
| Parâmetros totais | 1T | 2,8T |
| Parâmetros ativos por token | 32B | 104B |
| Experts (selecionados por token) | 384 (8) + 1 compartilhado | 896 (16) + 2 compartilhados |
| Contexto | 256K | 1.048.576 tokens |
| Precisão dos pesos | INT4 nativo (QAT) | MXFP4 nos pesos, MXFP8 nas ativações (QAT) |
| Tamanho | ~1 TB de download na família K2 Thinking | 1,56 TB de download; ~1,4 TB em memória |
| Motores recomendados | vLLM, SGLang, KTransformers | vLLM, SGLang, TokenSpeed |
| Licença | Modified MIT | Kimi K3 License |

## Quanta memória de GPU o Kimi K2.6 precisa?

O K2.6 usa o mesmo método de quantização INT4 do K2 Thinking: os pesos dos experts foram treinados já pensando em INT4 (quantization-aware training), então não há perda relevante em relação à versão de referência. As atenções ficam em BF16.

A conta básica é 1T parâmetros × cerca de 0,5 byte (INT4), o que dá aproximadamente 500 GB só para os experts, mais as camadas em BF16, o KV cache e os buffers. Uma estimativa publicada para o K2.6 em INT4 fala em cerca de 630 GB. Por isso a Moonshot indica como menor unidade de implantação do K2 Thinking em INT4, com contexto de 256K, **um servidor com 8 GPUs H200**. A receita do vLLM aceita 8× H200 ou 8× H20, sempre com `--tensor-parallel-size 8`.

Para entender como os pesos e o cache se dividem entre as placas, veja o artigo sobre [LLM em várias GPUs com tensor, pipeline e expert parallelism](https://blog.tyar.com.br/llm-em-varias-gpus-tensor-pipeline-expert-parallelism/).

### Quanto rende um servidor de 8 GPUs?

No benchmark da receita do vLLM para o K2 Thinking em 8× H200 (1.000 requisições, 8.000 tokens de entrada e 4.000 de saída):

| Configuração no vLLM | Vazão de saída |
|---|---|
| TP8 | 485,78 tokens/s |
| TP8 + DCP8 (decode context parallel) | 695,13 tokens/s |

São números de carga em lote, somando todos os usuários, e não a velocidade de uma única conversa.

## Dá para rodar o Kimi K2.6 sem 8 GPUs de data center?

Sim, com duas abordagens, cada uma com sua limitação.

**Modo híbrido CPU+GPU com KTransformers.** Parte dos experts fica na RAM do servidor e é calculada pela CPU (com instruções AMX dos Xeon), e o restante fica nas GPUs. O guia de implantação da Moonshot registra 577,74 tokens/s de prefill e 45,91 tokens/s de decodificação, com 37 requisições simultâneas, em 8× NVIDIA L20 + 2× Intel Xeon 6454S. É uma opção para uma equipe que usa agentes internamente e não precisa da vazão de um HGX.

**GGUF no llama.cpp.** A Unsloth publica versões quantizadas dinâmicas da família K2. Para a de 1,8 bit, a regra é que **disco + RAM + VRAM somem pelo menos 247 GB**. Com uma GPU de 24 GB e 256 GB de RAM, os experts ficam na memória do sistema e a velocidade é de cerca de 1 a 2 tokens/s. Com 247 GB de memória unificada ou RAM+VRAM somadas, passa de 5 tokens/s. Na família K2-Instruct, as versões vão de 245 GB (1,66 bit) a 588 GB (UD-Q4_K_XL). Serve para avaliar a qualidade do modelo antes de comprar, não para atender usuários.

## Quanto de hardware o Kimi K3 exige?

O K3 muda de patamar. Os pesos MXFP4 ocupam cerca de 1,4 TB em memória antes de qualquer KV cache. Comparando com os servidores HGX de 8 GPUs (memória total informada pela NVIDIA):

| Servidor de 8 GPUs | Memória total de GPU | Kimi K3 (~1,4 TB de pesos) |
|---|---|---|
| HGX B200 | 1,4 TB | Não sobra espaço para KV cache |
| HGX B300 | 2,1 TB | Pesos cabem, com ~0,7 TB para cache e buffers |

Na conta, um HGX B300 é o mínimo. O contexto de 1M tokens e vários usuários simultâneos consomem muito KV cache. A análise da NYU Shanghai estima que servir o K3 em produção exige um cluster com vários nós e 64 ou mais aceleradores. Isso envolve rede de alta velocidade entre servidores, energia e refrigeração de data center. As gerações de GPU estão comparadas no artigo [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).

Outro ponto é o formato. Os pesos vêm em MXFP4, um formato de 4 bits em ponto flutuante. A geração Blackwell tem suporte nativo a FP4 nos tensor cores, e a Hopper (H100/H200) não. Antes de planejar o K3 em GPUs Hopper, confirme no motor de inferência como ele trata esse formato.

## Exemplos práticos de dimensionamento

| Cenário | Modelo | Hardware de referência | O que esperar |
|---|---|---|---|
| Avaliação / prova de conceito | K2.6 GGUF 1,8 bit | 1 GPU de 24 GB + 256 GB de RAM | 1 a 2 tokens/s, um usuário |
| Agentes para uma equipe técnica | K2.6 INT4 | 8× L20 + 2× Xeon com KTransformers | ~46 tokens/s somados com 37 requisições |
| Produção departamental ou corporativa | K2.6 INT4 | 8× H200 com vLLM TP8 | 486 a 695 tokens/s de saída em lote |
| Modelo de fronteira in-house | K3 MXFP4 | HGX B300 no mínimo; vários nós para contexto longo | Projeto de data center |

Antes de fechar a configuração, vale medir o uso real: quantos usuários simultâneos, qual o tamanho médio do contexto e se o modelo menor já resolve. Para testes com uma GPU e a CPU carregando os experts, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com bastante RAM é o caminho mais barato para validar o modelo.

## Erros comuns

- **Dimensionar pelos parâmetros ativos.** Os 32B ativos do K2.6 definem a velocidade, não a memória. O modelo inteiro precisa estar carregado.
- **Tomar o GGUF de 1,8 bit como opção de produção.** Ele mostra se o modelo serve para o seu caso de uso, mas 1 a 2 tokens/s não atende uma equipe.
- **Esquecer o KV cache.** Com 256K (K2.6) ou 1M tokens (K3) de contexto, o cache pode ocupar centenas de GB com poucos usuários.
- **Ignorar a licença.** O K2.6 usa Modified MIT. A Kimi K3 License tem condições para empresas de grande receita que revendem inferência e para produtos com muitos usuários. Confira o texto e o artigo sobre [licença de LLM open source para uso comercial](https://blog.tyar.com.br/licenca-de-llm-open-source-uso-comercial/).
- **Não comparar com modelos menores.** Para muitos casos, modelos de 100B a 235B resolvem com um quarto do hardware. Veja os [requisitos do gpt-oss, Qwen3 e DeepSeek](https://blog.tyar.com.br/gpt-oss-qwen3-deepseek-requisitos-de-hardware/).

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores de IA com GPUs NVIDIA para rodar modelos como o Kimi K2.6 on-premise. São +25 anos de experiência e +18.700 máquinas entregues, com consultoria desde o primeiro contato e suporte pós-venda. Veja as opções em [servidores para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e, para projetos com vários nós, em [cluster de GPU](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [Kimi K3 – model card (Hugging Face)](https://huggingface.co/moonshotai/kimi-k3)
- [Kimi K2.6 – model card (Dell Enterprise Hub / Hugging Face)](https://dell.huggingface.co/models/moonshotai/Kimi-K2.6)
- [Kimi K2 Thinking – receita do vLLM](https://recipes.vllm.ai/moonshotai/Kimi-K2-Thinking)
- [Kimi K2 Thinking – guia de implantação](https://huggingface.co/volvetech/Kimi-K2-Thinking/blob/main/docs/deploy_guidance.md)
- [Unsloth – Kimi K2 Thinking: how to run locally](https://unsloth.ai/docs/models/kimi-k2-thinking-how-to-run-locally)
- [Kimi K2.6 for local AI in 2026 (DEV Community)](https://dev.to/jovan_chan_9500711396d4e6/kimi-k26-for-local-ai-in-2026-what-vram-and-system-ram-you-need-to-actually-run-the-1t-parameter-3hnd)
- [Kimi K3 open weights ship: 2.8T parameters, 1.4 TB to run (NYU Shanghai RITS)](https://rits.shanghai.nyu.edu/ai/kimi-k3-open-weights-ship-2-8t-parameters-1-4-tb-to-run/)
- [China's Moonshot AI releases Kimi K3 (VentureBeat)](https://venturebeat.com/2026/07/16/chinas-moonshot-ai-releases-kimi-k3-the-largest-open-source-model-ever-rivaling-top-u-s-systems)
- [Moonshot AI releases Kimi K2.6 (SiliconANGLE)](https://siliconangle.com/2026/04/20/moonshot-ai-releases-kimi-k2-6-model-1t-parameters-attention-optimizations/)
- [NVIDIA HGX Platform](https://www.nvidia.com/en-us/data-center/hgx/)
