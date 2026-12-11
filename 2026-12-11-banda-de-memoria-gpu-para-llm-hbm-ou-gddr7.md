---
title: "Banda de memória da GPU para LLM: por que pesa mais que TFLOPS"
slug: "banda-de-memoria-gpu-para-llm-hbm-ou-gddr7"
description: "Banda de memória da GPU para LLM: por que ela limita os tokens por segundo, como calcular o teto e comparar HBM3e e GDDR7 em H200, B200, L40S e RTX PRO."
date: "2026-12-11"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["banda de memória", "HBM3e", "GDDR7", "tokens por segundo", "decode", "H200", "RTX PRO 6000 Blackwell"]
focus_keyword: "banda de memória GPU para LLM"
link_terms: ["banda de memória da GPU", "HBM ou GDDR7", "memory-bound", "teto de tokens por segundo"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Por que a banda de memória importa mais que os TFLOPS na inferência de LLM?"
    a: "Porque na fase de geração (decode) a GPU precisa ler todos os pesos do modelo da memória a cada token gerado, fazendo pouquíssimo cálculo por byte lido. O tempo mínimo por token é aproximadamente o tamanho do modelo em bytes dividido pela banda de memória, então a banda define o teto de velocidade."
  - q: "Como calcular o máximo de tokens por segundo de uma GPU?"
    a: "Para uma única requisição, divida a banda de memória pelo tamanho dos pesos. Um modelo de 70B em FP16 (cerca de 140 GB) numa GPU de 3,35 TB/s fica limitado a cerca de 24 tokens por segundo. O valor real é menor, porque nenhuma GPU usa 100% da banda e o KV cache também é lido a cada passo."
  - q: "HBM3e ou GDDR7: qual é melhor para LLM?"
    a: "HBM3e entrega muito mais banda: 4,8 TB/s na H200 e 8 TB/s por GPU na B200, contra 1.792 GB/s da RTX PRO 6000 Blackwell com GDDR7. GDDR7 atende bem modelos médios e poucos usuários com custo menor; HBM se paga quando a meta é velocidade por usuário em modelos grandes ou alta concorrência."
  - q: "Quantizar o modelo aumenta a velocidade de geração?"
    a: "Em geral, sim. Em FP8 o modelo ocupa metade dos bytes do BF16, então a GPU lê metade dos dados por token e o teto teórico de tokens por segundo praticamente dobra, desde que o software de inferência tenha kernels otimizados para esse formato."
---

# Banda de memória da GPU para LLM: por que pesa mais que TFLOPS

Na inferência de LLM, a banda de memória da GPU é o que mais limita a velocidade de geração de texto. A cada token gerado, a GPU precisa ler todos os pesos do modelo (e o KV cache de cada usuário) da memória, fazendo pouco cálculo por byte lido. Por isso, para servir LLM, uma GPU com HBM3e de 4,8 a 8 TB/s gera tokens muito mais rápido do que uma com GDDR de 0,9 a 1,8 TB/s, mesmo quando os TFLOPS parecem próximos.

Este artigo aprofunda um capítulo do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O LLM trabalha em duas fases: o prefill (leitura do prompt) é limitado pelo cálculo; o decode (geração token a token) é limitado pela banda de memória.
- Teto por requisição: tempo mínimo por token ≈ bytes do modelo ÷ banda de memória.
- Banda por GPU: L40S 864 GB/s · RTX PRO 6000 Blackwell 1.792 GB/s · H200 4,8 TB/s · B200 e B300 8 TB/s.
- Capacidade decide se o modelo cabe; banda decide quão rápido ele responde. As duas precisam ser dimensionadas juntas.
- Quantizar em FP8 ou INT4 reduz os bytes lidos por token e eleva o teto de velocidade.

## Por que a geração de texto depende da banda de memória?

Um LLM gera texto um token por vez. Para cada token novo, o modelo inteiro passa pela GPU: todos os pesos são lidos da memória, multiplicados por um vetor pequeno e descartados até o próximo passo. Com uma requisição só, isso é uma multiplicação matriz-vetor com intensidade aritmética de cerca de 1 operação por byte, muito abaixo do que uma GPU moderna consegue calcular por byte lido. Ou seja, os núcleos ficam esperando a memória.

Um artigo de pesquisadores da NVIDIA resume assim: o decode de LLM é fortemente limitado pela banda e, quando o cálculo está razoavelmente provisionado, raramente ele é o gargalo. O mesmo trabalho lista a capacidade de memória como primeiro desafio e a banda como segundo, e mostra que, mesmo com 32 requisições em lote, a intensidade aritmética fica em torno de 42 operações por byte no Llama3-405B e 90 no DeepSeek-V3, ainda no regime limitado pela memória.

Já o prefill, que processa o prompt inteiro de uma vez, faz muitas operações por byte e é limitado pelo cálculo. Isso explica por que o tempo até o primeiro token (TTFT) e a velocidade de geração respondem a recursos diferentes da GPU. As duas métricas estão explicadas em [benchmark de LLM: como medir TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/).

## Como calcular o teto de tokens por segundo?

Para uma única requisição, a conta é direta:

**tempo mínimo por token ≈ tamanho do modelo em bytes ÷ banda de memória**

Exemplo clássico: um modelo de 70B em FP16 ocupa cerca de 140 GB. Numa H100 com 3,35 TB/s, cada token leva no mínimo ~42 ms, o que limita a geração a cerca de 24 tokens por segundo, não importa quantos TFLOPS a GPU tenha.

Aplicando a mesma conta às GPUs mais comuns em projetos de IA (valores teóricos, só pesos, uma requisição):

| GPU | Memória | Banda | 8B em BF16 (~16 GB) | 70B em FP8 (~70 GB) |
|---|---|---|---|---|
| L40S | 48 GB GDDR6 | 864 GB/s | ~54 tokens/s | Não cabe em 1 GPU |
| RTX PRO 6000 Blackwell Server | 96 GB GDDR7 | 1.597 GB/s | ~100 tokens/s | ~23 tokens/s |
| RTX PRO 6000 Blackwell Workstation | 96 GB GDDR7 | 1.792 GB/s | ~112 tokens/s | ~26 tokens/s |
| H200 | 141 GB HBM3e | 4,8 TB/s | ~300 tokens/s | ~69 tokens/s |
| B200 | 180 GB HBM3e* | 8 TB/s* | ~500 tokens/s | ~114 tokens/s |
| B300 | 288 GB HBM3e | 8 TB/s | ~500 tokens/s | ~114 tokens/s |

\* O DGX B200 traz 8 GPUs com 1.440 GB e 64 TB/s no total, o que dá 180 GB e 8 TB/s por GPU.

Na prática, os números reais ficam abaixo desses tetos: nenhuma GPU aproveita 100% da banda, e o KV cache também é lido a cada passo. Mesmo assim, a proporção entre as GPUs se mantém, e a tabela já mostra o essencial: para o mesmo modelo, a H200 tem um teto cerca de 2,7 vezes maior que a RTX PRO 6000 Workstation, e a B200 cerca de 4,5 vezes.

## E quando há vários usuários ao mesmo tempo?

Com várias requisições em lote, os pesos são lidos uma vez por passo e servem a todos, então a vazão total cresce com a concorrência. O que não se divide é o KV cache: cada usuário tem o seu, e ele é lido inteiro a cada token. O modelo de desempenho do artigo da NVIDIA traduz isso numa fórmula:

**tempo por passo ≈ (bytes do KV cache do lote + bytes do modelo) ÷ banda agregada**

Exemplo prático: um assistente interno com Llama 3.1 70B em FP8 numa H200, com 20 usuários simultâneos e 6 mil tokens de contexto cada. No 70B, o KV cache em BF16 ocupa cerca de 320 KiB por token, ou ~1,8 GiB por usuário nesse contexto ([o cálculo completo está em KV cache de LLM e memória da GPU](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/)).

- Bytes lidos por passo: ~70 GB de pesos + ~39 GB de KV cache ≈ 110 GB
- Tempo mínimo por passo: 110 GB ÷ 4,8 TB/s ≈ 23 ms
- Teto: ~44 tokens/s por usuário e ~870 tokens/s somando os 20

Repare que o KV cache já responde por mais de um terço do tráfego. Com contextos longos, ele pode passar dos pesos, e aí aumentar a banda (ou reduzir o KV cache com FP8 ou limites de contexto) rende mais do que qualquer ganho de cálculo.

## HBM ou GDDR7: qual escolher?

A HBM empilha a memória ao lado do chip da GPU, com barramento muito largo; a GDDR usa chips separados na placa. O resultado aparece na banda e no preço.

| Critério | GDDR6/GDDR7 (L40S, RTX PRO 6000) | HBM3e (H200, B200, B300) |
|---|---|---|
| Banda por GPU | 0,86 a 1,8 TB/s | 4,8 a 8 TB/s |
| Memória por GPU | 48 a 96 GB | 141 a 288 GB |
| Formato | PCIe, servidor comum ou workstation | Principalmente SXM em plataformas HGX/DGX de 8 GPUs (H200 também em PCIe NVL) |
| Melhor uso | Modelos até ~70B quantizados, poucos usuários, ambiente misto (IA + gráficos) | Modelos grandes, alta concorrência, meta de latência por usuário |

Quando a GDDR7 basta: chatbot departamental, copiloto para uma equipe pequena, RAG com modelos de 8B a 32B, ou quando a mesma máquina também roda renderização e VDI. A comparação entre as opções PCIe está em [L40S ou RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/).

Quando a HBM se paga: modelos de 70B ou maiores com dezenas de usuários, agentes que geram milhares de tokens por tarefa, ou quando a resposta precisa ser rápida mesmo no pico. A escolha dentro da família HBM está em [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).

Somar GPUs também soma banda: ao dividir um modelo entre duas ou quatro placas com paralelismo de tensor, cada uma lê só a sua parte dos pesos. O ganho, porém, depende da interconexão entre as GPUs, como explicado em [LLM em várias GPUs: tensor, pipeline e expert parallelism](https://blog.tyar.com.br/llm-em-varias-gpus-tensor-pipeline-expert-parallelism/).

## Como reduzir a dependência da banda?

- **Quantizar os pesos.** Em FP8, o modelo ocupa metade dos bytes do BF16; em INT4, cerca de um quarto. Menos bytes por token, teto proporcionalmente maior.
- **Quantizar o KV cache.** Pesos em FP8 não reduzem o KV cache; o motor de inferência precisa ter KV cache em FP8 habilitado.
- **Limitar o contexto ao necessário.** Reservar 128 mil tokens por usuário quando o uso real é de 6 mil desperdiça memória e banda.

## Erros comuns

- **Comparar GPUs pelos TFLOPS.** Para geração de texto, a tabela de banda de memória diz mais que a de cálculo.
- **Olhar só a capacidade.** Uma GPU com memória suficiente para o modelo pode ainda ser lenta demais para a meta de tokens por segundo.
- **Ignorar o KV cache no cálculo de tráfego.** Com muitos usuários e contexto longo, ele domina a leitura de memória.
- **Esperar ganho linear de várias placas sem interconexão rápida.** A comunicação entre GPUs consome parte do ganho de banda.
- **Dimensionar sem meta de latência.** Defina tokens por segundo por usuário e concorrência antes de escolher a GPU.

## Como dimensionar na prática

Some pesos e KV cache da concorrência esperada, confira se cabem na memória com folga e divida o total pela banda para obter o tempo mínimo por passo. Se o resultado não atinge a meta de tokens por segundo por usuário, as saídas são quantizar, dividir o modelo entre GPUs ou subir de GDDR7 para HBM3e. Para desenvolvimento e provas de conceito com modelos médios, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com RTX PRO 6000 Blackwell costuma atender; para produção com muitos usuários, a mesma conta indica quando migrar para servidor com HBM.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a workstations, servidores com GPU e clusters para IA, partindo das metas reais do projeto: modelo, contexto, usuários simultâneos e latência esperada. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 4.000 consultorias, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU para inferência](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Davies et al. (NVIDIA Research) – Efficient LLM Inference: Bandwidth, Compute, Synchronization, and Capacity are all you need](https://arxiv.org/html/2507.14397v1)
- [DEV Community – Why LLM decoding is memory-bound: prefill vs decode roofline](https://dev.to/ji_ai/why-llm-decoding-is-memory-bound-prefill-vs-decode-roofline-223f)
- [NVIDIA – H200](https://www.nvidia.com/en-us/data-center/h200/)
- [NVIDIA – DGX B200](https://www.nvidia.com/en-us/data-center/dgx-b200/)
- [Tom's Hardware – Nvidia announces Blackwell Ultra B300](https://www.tomshardware.com/pc-components/gpus/nvidia-announces-blackwell-ultra-b300-1-5x-faster-than-b200-with-288gb-hbm3e-and-15-pflops-dense-fp4)
- [NVIDIA – L40S](https://www.nvidia.com/en-us/data-center/l40s/)
- [NVIDIA – RTX PRO 6000 Blackwell Workstation Edition](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/)
- [NVIDIA – RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
