---
title: "AMD Instinct ou NVIDIA para IA: vale a pena a MI355X?"
slug: "amd-instinct-ou-nvidia-para-ia-mi355x"
description: "AMD Instinct MI355X ou NVIDIA B200 para IA? Compare memória, FP8, FP64, consumo, ROCm × CUDA e suporte no vLLM e veja quando a GPU AMD compensa."
date: "2026-12-03"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["AMD Instinct MI355X", "MI350X", "ROCm", "AMD vs NVIDIA", "vLLM ROCm", "MI455X", "HBM3E"]
focus_keyword: "amd instinct para ia"
link_terms: ["AMD Instinct MI355X", "ROCm", "GPU AMD para IA"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "A AMD Instinct MI355X roda vLLM?"
    a: "Sim. Desde janeiro de 2026 a AMD trata o ROCm como plataforma de primeira linha no vLLM, com imagens Docker oficiais a partir da versão 0.14.0 e validação nas GPUs MI300 e MI350. Segundo a AMD, 93% dos grupos de teste do vLLM passavam no CI da AMD em meados de janeiro de 2026."
  - q: "Quanta memória tem a MI355X comparada à B200?"
    a: "A MI355X tem 288 GB de HBM3E a 8 TB/s por GPU, segundo a AMD. A NVIDIA B200 tem 180 GB por GPU, também a 8 TB/s. Numa plataforma de 8 GPUs são 2,3 TB na AMD contra 1,44 TB na HGX B200."
  - q: "Qual a diferença entre MI350X e MI355X?"
    a: "As duas têm 288 GB de HBM3E e 8 TB/s. A MI355X tem clock maior (2.400 MHz contra 2.200 MHz), cerca de 9% mais desempenho e consome até 1.400 W, contra 1.000 W da MI350X, que é a versão para servidores refrigerados a ar."
  - q: "Já dá para comprar a AMD MI455X?"
    a: "A MI455X foi lançada em 23 de julho de 2026 para o rack Helios de 72 GPUs, mas, segundo levantamento de outubro de 2026, ainda não estava disponível de forma geral. A AMD prevê implantações em volume a partir do segundo semestre de 2026."
---

# AMD Instinct ou NVIDIA para IA: vale a pena a MI355X?

Vale a pena considerar a AMD Instinct MI355X quando o gargalo do seu projeto de IA é memória: são 288 GB de HBM3E por GPU, 60% a mais que a NVIDIA B200, o que permite rodar modelos grandes com menos GPUs. A NVIDIA continua mais segura quando a empresa depende de ferramentas exclusivas do ecossistema CUDA ou quer o caminho com menos validação. Para inferência com vLLM, a diferença de software diminuiu bastante em 2026.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Memória:** MI355X e MI350X têm 288 GB HBM3E a 8 TB/s por GPU; a B200 tem 180 GB e a H200, 141 GB.
- **FP8:** a MI355X entrega 5 PFLOPS densos por GPU (10,1 com esparsidade), na mesma faixa da B200.
- **FP64:** a MI355X tem 78,6 TFLOPS por GPU, bem acima da B200 e muito acima da B300. Bom para quem mistura IA e simulação.
- **Consumo:** até 1.400 W por GPU na MI355X; a MI350X fica em 1.000 W e foi pensada para servidores a ar.
- **Software:** o ROCm virou plataforma de primeira linha no vLLM em 2026, mas TensorRT-LLM e outras ferramentas da NVIDIA não rodam em AMD.

## O que é a linha AMD Instinct MI350?

A série MI350 (arquitetura CDNA 4) foi lançada em junho de 2025 e é a geração da AMD que concorre com a NVIDIA Blackwell. São dois modelos, ambos em módulo OAM, montados em plataformas de 8 GPUs, no mesmo conceito das placas SXM da NVIDIA (veja [GPU PCIe ou SXM: qual formato escolher](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/)):

- **MI355X:** clock de até 2.400 MHz e até 1.400 W por GPU. Versão de máxima densidade, normalmente com refrigeração líquida direta.
- **MI350X:** mesma memória, clock de até 2.200 MHz e 1.000 W. Feita para servidores refrigerados a ar.

A próxima geração, MI455X (432 GB de HBM4), foi lançada em julho de 2026 para o rack Helios de 72 GPUs, mas segundo levantamento de outubro ainda não estava disponível de forma geral. Para compras de 2026 e início de 2027, a comparação prática é MI350/MI355X contra H200, B200 e B300.

## AMD MI355X × NVIDIA: comparação de especificações

| Item (por GPU) | AMD MI355X | AMD MI350X | NVIDIA B200 | NVIDIA H200 SXM |
|---|---|---|---|---|
| Memória | 288 GB HBM3E | 288 GB HBM3E | 180 GB HBM3e | 141 GB HBM3e |
| Banda de memória | 8 TB/s | 8 TB/s | 8 TB/s | 4,8 TB/s |
| FP8 com esparsidade | 10,1 PFLOPS | 9,2 PFLOPS | 9 PFLOPS | ~4 PFLOPS |
| FP4 | 10,1 PFLOPS (MXFP4) | 9,2 PFLOPS | 9 PFLOPS denso | não suportado |
| FP64 | 78,6 TFLOPS | 72,1 TFLOPS | ~37 TFLOPS | — |
| Potência | até 1.400 W | até 1.000 W | até 1.000 W | até 700 W |
| Plataforma de 8 GPUs | 2,3 TB de memória | 2,3 TB | 1,44 TB | 1.128 GB |

Fontes: páginas oficiais da AMD (MI355X, MI350X e série MI350) e da NVIDIA (H200 e HGX). Os valores por GPU da B200 são os totais oficiais da HGX B200 (72 PFLOPS FP8 com esparsidade, 72 PFLOPS FP4 denso e 296 TFLOPS FP64 em 8 GPUs) divididos por oito. FP4 da AMD (MXFP4) e da NVIDIA (NVFP4) são formatos diferentes, então compare com cautela.

O que a tabela mostra:

1. **Em poder de cálculo para IA, MI355X e B200 estão no mesmo patamar.** A diferença real está na memória.
2. **A AMD tem mais memória por GPU que qualquer opção NVIDIA desta geração.** Até a B300 (cerca de 268 GB) fica abaixo. Veja a comparação completa entre as NVIDIA em [H200, B200 ou B300](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).
3. **O FP64 da AMD é cerca do dobro da B200.** Para laboratórios que rodam CFD ou química computacional na mesma máquina, isso pesa.

## Por que memória extra muda o dimensionamento?

A regra prática é: em FP16, cada bilhão de parâmetros ocupa 2 GB; em FP8, 1 GB; somam-se cerca de 20% de overhead e o cache KV. Com isso:

| Cenário | Memória aproximada | GPUs MI355X (288 GB) | GPUs B200 (180 GB) |
|---|---|---|---|
| Modelo de 70B em FP16 | ~168 GB + cache KV | 1, com folga para cache | 1 no limite ou 2 |
| Modelo de 70B em FP8 | ~84 GB + cache KV | 1, com muita folga | 1, com folga |
| Modelo de 405B em FP8 | ~486 GB + cache KV | 2 | 4 |
| Modelo de 405B em FP16 | ~972 GB + cache KV | 4 | 8 |

Na prática, tensor parallelism costuma usar 1, 2, 4 ou 8 GPUs, por isso os arredondamentos. Menos GPUs por modelo significa mais réplicas no mesmo servidor e mais usuários atendidos. Se o modelo couber com folga em FP8 ou INT4, a vantagem diminui; entenda o efeito da precisão em [quantização de LLM em FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

## E o software? ROCm × CUDA em 2026

Esse era o principal argumento contra a AMD, e mudou bastante:

- **vLLM:** em janeiro de 2026 a AMD anunciou o ROCm como plataforma de primeira linha no vLLM. Há imagens Docker oficiais (vllm/vllm-openai-rocm) desde a versão 0.14.0 e as GPUs MI300 e MI350 são as validadas. A taxa de grupos de teste do vLLM aprovados no CI da AMD subiu de 37% em novembro de 2025 para 93% em janeiro de 2026.
- **Desempenho de atenção:** em fevereiro de 2026 o vLLM passou a ter 7 backends de atenção no ROCm. Nos testes da própria AMD, o backend AITER chegou a 2,7 a 4,4 vezes mais tokens por segundo que o backend anterior em modelos MHA.
- **Modelos novos:** a AMD tem publicado suporte "day 0" para lançamentos como Qwen e MiniMax.

O que continua exclusivo da NVIDIA: TensorRT-LLM, NIM, Triton com backends TensorRT, o particionamento MIG (veja [MIG da NVIDIA](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/)) e boa parte das bibliotecas de visão computacional, robótica e simulação. Ollama e llama.cpp também rodam em ROCm, mas o ajuste fino de desempenho costuma chegar primeiro em CUDA. Se você ainda está escolhendo o servidor de inferência, veja [vLLM ou Ollama para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

## Quando a AMD Instinct compensa?

| Situação | Melhor caminho |
|---|---|
| Inferência de LLMs grandes (200B+) com vLLM ou SGLang | AMD MI355X/MI350X é forte candidata |
| Muitos modelos ou réplicas no mesmo servidor | AMD, pela memória por GPU |
| IA + simulação em FP64 na mesma máquina | AMD MI355X ou NVIDIA B200 |
| Pipeline já em TensorRT-LLM, NIM ou CUDA customizado | NVIDIA |
| Visão computacional, robótica, Omniverse | NVIDIA |
| Dividir a GPU entre vários usuários com MIG | NVIDIA |
| Rack limitado a ar e potência moderada | MI350X (1.000 W) ou NVIDIA PCIe |

## Erros comuns ao avaliar GPU AMD para IA

1. **Comparar só TFLOPS.** A vantagem da AMD é memória; se o modelo cabe folgado numa H200, o ganho some.
2. **Não testar o modelo real.** Valide o seu modelo, na sua precisão, no vLLM com ROCm antes de dimensionar. Números de fabricante são de cargas otimizadas.
3. **Esquecer código CUDA próprio.** Kernels customizados precisam ser portados (HIP), e isso tem custo de engenharia.
4. **Subestimar a energia.** Oito MI355X a 1.400 W somam 11,2 kW só em GPUs, sem CPU, rede e ventilação. Faça a conta de [energia e refrigeração em kW por rack](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/) antes de escolher entre MI355X e MI350X.
5. **Planejar com a MI455X.** Sem disponibilidade geral confirmada e pensada para racks de 72 GPUs, não é opção para a maioria das empresas no curto prazo.

## Como começar a avaliação

O caminho mais seguro é separar desenvolvimento de produção. Desenvolva e valide prompts, RAG e quantização numa [workstation para IA sob medida](https://workstations.tyar.com.br/) e só então decida a plataforma do servidor, já com números do seu modelo: tamanho, precisão, contexto e usuários simultâneos.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores de alta performance para IA, com marcas homologadas e consultoria desde o primeiro contato. Com mais de 25 anos de experiência e mais de 3.600 projetos, ajudamos a comparar plataformas pela conta de memória, energia e software do seu caso, não pela ficha técnica. Conheça as soluções de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [cluster de GPU](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [AMD Instinct MI355X: especificações](https://www.amd.com/en/products/accelerators/instinct/mi350/mi355x.html)
- [AMD Instinct MI350X: especificações](https://www.amd.com/en/products/accelerators/instinct/mi350/mi350x.html)
- [AMD Instinct MI350 Series e plataformas de 8 GPUs](https://www.amd.com/en/products/accelerators/instinct/mi350.html)
- [AMD ROCm Blogs: ROCm becomes a first-class platform in the vLLM ecosystem](https://rocm.blogs.amd.com/software-tools-optimization/vllm-omni/README.html)
- [vLLM Blog: How vLLM orchestrates high-performance inference on AMD ROCm](https://vllm.ai/blog/2026-02-27-rocm-attention-backend)
- [Aquanode: AMD MI400, MI450 and Helios, status and specs](https://www.aquanode.io/blog/amd-mi400-mi450-guide)
- [NVIDIA HGX Platform: HGX B200 e B300](https://www.nvidia.com/en-us/data-center/hgx/)
- [NVIDIA H200 Tensor Core GPU](https://www.nvidia.com/en-us/data-center/h200/)
