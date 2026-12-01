---
title: "H200, B200 ou B300: qual GPU NVIDIA escolher para IA"
slug: "h200-b200-ou-b300-qual-gpu-nvidia-escolher"
description: "H200, B200 ou B300? Compare memória HBM3e, FP4, FP8, FP64, consumo e refrigeração e veja qual GPU NVIDIA de data center atende o seu projeto de IA."
date: "2026-12-01"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["H200 vs B200", "B300 Blackwell Ultra", "HGX B300", "HGX B200", "NVFP4", "HBM3e", "GPU para data center"]
focus_keyword: "h200 b200 ou b300"
link_terms: ["B300 Blackwell Ultra", "HGX B200", "H200 ou B200"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual a diferença entre B200 e B300?"
    a: "As duas usam a mesma plataforma HGX de 8 GPUs com NVLink de 1,8 TB/s por GPU e o mesmo desempenho em FP8 e FP16. A B300 (Blackwell Ultra) traz cerca de 50% mais memória (2,1 TB contra 1,4 TB no sistema de 8 GPUs), 1,5 vez o desempenho FP4 denso e o dobro na camada de atenção, mas tem FP64 muito menor: 10 TFLOPS no sistema, contra 296 TFLOPS da B200."
  - q: "A B300 serve para simulação científica em FP64?"
    a: "Não é a melhor escolha. Segundo a NVIDIA, a HGX B300 entrega 10 TFLOPS em FP64 no sistema de 8 GPUs, contra 296 TFLOPS da HGX B200. Para HPC tradicional com dupla precisão, a B200 ou a geração Hopper fazem mais sentido."
  - q: "Ainda vale a pena comprar H200 em 2026?"
    a: "Vale em projetos de inferência e fine-tuning de modelos que cabem em 141 GB por GPU, com software já validado em Hopper e quando o data center tem limite de potência. A H200 SXM consome até 700 W por GPU, contra até 1.000 W da B200 e 1.100 W da B300."
  - q: "Quanto consome um servidor com 8 GPUs B200 ou B300?"
    a: "A NVIDIA informa cerca de 14,3 kW máximos para o DGX B200 e cerca de 14 kW para o DGX B300, ambos com 8 GPUs. Para comparação, um rack corporativo comum refrigerado a ar costuma ser projetado para bem menos que isso."
---

# H200, B200 ou B300: qual GPU NVIDIA escolher para IA

A H200 é a escolha para inferência e fine-tuning de modelos que cabem em 141 GB por GPU, com consumo de até 700 W e infraestrutura mais simples. A B200 é a opção equilibrada da geração Blackwell: 180 GB por GPU, FP8 cerca de duas vezes mais rápido que a H200 e FP64 ainda forte para HPC. A B300 (Blackwell Ultra) é a mais indicada para inferência de modelos de raciocínio e LLMs muito grandes, com cerca de 268 GB por GPU e 1,5 vez o FP4 da B200, mas abre mão do FP64 e exige projeto de energia e refrigeração de alta densidade.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Memória por GPU:** H200 141 GB; B200 180 GB; B300 cerca de 268 GB (2,1 TB em 8 GPUs, segundo a NVIDIA).
- **FP8 e FP16:** B200 e B300 empatam (72 PFLOPS FP8 com esparsidade no sistema de 8 GPUs); a diferença da B300 está no FP4 e na atenção.
- **FP64:** a B300 cai para 10 TFLOPS no sistema de 8 GPUs, contra 296 TFLOPS da B200. Para simulação científica, B300 não é a escolha.
- **Consumo:** até 700 W por GPU na H200 SXM, até 1.000 W na B200 e até 1.100 W na B300; o DGX B200 chega a cerca de 14,3 kW.
- **Regra prática:** modelo cabe em 141 GB e o rack é limitado → H200; treino e fine-tuning de modelos grandes com HPC junto → B200; inferência de modelos enormes em FP4 → B300.

## O que muda entre H200, B200 e B300?

As três são GPUs de data center no formato SXM, montadas em plataformas NVIDIA HGX de 8 GPUs. Se você ainda está decidindo entre placa PCIe e módulo SXM, veja antes [GPU PCIe ou SXM: qual formato escolher](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

- **H200 (Hopper):** mesma arquitetura da H100, com mais memória (141 GB HBM3e a 4,8 TB/s). NVLink de 900 GB/s por GPU.
- **B200 (Blackwell):** nova arquitetura, NVLink de quinta geração (1,8 TB/s por GPU) e suporte a FP4 nos Tensor Cores.
- **B300 (Blackwell Ultra):** mesma base da B200, com mais memória, mais desempenho em FP4 e em atenção, e rede de 800 Gb/s por GPU (ConnectX-8) no DGX B300.

### Comparação com dados oficiais

| Item | H200 SXM | B200 (HGX/DGX) | B300 (HGX/DGX) |
|---|---|---|---|
| Memória por GPU | 141 GB HBM3e | 180 GB HBM3e | ~268 GB HBM3e |
| Memória no sistema de 8 GPUs | 1.128 GB | 1,44 TB | 2,1 TB |
| Banda de memória por GPU | 4,8 TB/s | 8 TB/s | ~7,7 TB/s |
| NVLink por GPU | 900 GB/s | 1,8 TB/s | 1,8 TB/s |
| FP4 denso (8 GPUs) | não suportado | 72 PFLOPS | 108 PFLOPS |
| FP8 com esparsidade (8 GPUs) | ~31,7 PFLOPS | 72 PFLOPS | 72 PFLOPS |
| FP64 (8 GPUs) | — | 296 TFLOPS | 10 TFLOPS |
| Potência por GPU | até 700 W | até 1.000 W | até 1.100 W |
| Sistema DGX (8 GPUs) | — | ~14,3 kW máx. | ~14 kW |
| Rede do DGX | — | 8× ConnectX-7, 400 Gb/s | 8× ConnectX-8, 800 Gb/s |

Fontes: páginas da NVIDIA (H200, HGX, DGX B200, DGX B300) e comparativo técnico da Verda. O valor de FP8 da H200 é 8 × 3.958 TFLOPS. A memória e o FP4 da B300 variam um pouco entre fontes (de 262 a 288 GB nos anúncios); usamos os totais oficiais da NVIDIA.

Três pontos que a tabela deixa claros:

1. **B300 não é "uma B200 mais rápida em tudo".** Em FP8, FP16/BF16 e TF32 as duas têm o mesmo desempenho. O ganho está no FP4 denso (1,5 vez), na atenção (2 vezes, segundo a NVIDIA) e na memória.
2. **O FP64 da B300 caiu drasticamente.** Quem roda CFD, química computacional ou outros códigos em dupla precisão no mesmo servidor de IA deve olhar para a B200.
3. **A H200 não tem FP4 nativo.** Para modelos quantizados em FP4 (NVFP4), Blackwell tem vantagem direta. Para entender o efeito da precisão na memória, veja [quantização de LLM em FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

## Qual GPU para cada tipo de carga?

### Inferência de LLM na empresa

Para chatbots internos, RAG e copilotos com modelos de 8B a 70B, a H200 costuma bastar: um modelo de 70B em FP8 ocupa cerca de 84 GB com overhead (70 × 1 × 1,2) e cabe numa única GPU de 141 GB, sobrando espaço para o cache KV. Muitas vezes nem é preciso SXM; compare com as opções PCIe em [RTX PRO 6000 Blackwell ou H200](https://blog.tyar.com.br/rtx-pro-6000-blackwell-ou-h200-qual-gpu-para-ia/).

A B300 passa a fazer sentido em modelos de centenas de bilhões de parâmetros, contextos longos e modelos de raciocínio que geram muitos tokens por resposta. É aí que a memória extra e a aceleração da atenção pesam.

### Fine-tuning e treino

No treino completo com AdamW, a referência é de 16 a 18 bytes por parâmetro, sem contar ativações. Um modelo de 70B exige então de 1.120 a 1.260 GB:

| Cenário | 8× H200 (1.128 GB) | 8× B200 (1,44 TB) | 8× B300 (2,1 TB) |
|---|---|---|---|
| Inferência de 70B em FP16 (~168 GB) | Sobra | Sobra | Sobra |
| Inferência de 405B em FP8 (~486 GB) | Cabe | Cabe com folga | Cabe com muita folga |
| Inferência de 405B em FP16 (~972 GB) | No limite, pouco cache KV | Cabe | Cabe com folga |
| Treino completo de 70B (1.120–1.260 GB + ativações) | Não cabe em um nó | Cabe, folga curta | Cabe com folga |

Contas feitas com as regras de 2 bytes/parâmetro em FP16, 1 byte em FP8 (×1,2 de overhead) e 16 a 18 bytes/parâmetro no treino. Para técnicas como LoRA e QLoRA, que reduzem bastante essa conta, veja [servidor para fine-tuning de LLM](https://blog.tyar.com.br/servidor-para-fine-tuning-de-llm-gpu-vram-e-ram/).

### HPC e IA no mesmo servidor

Se a máquina também vai rodar simulação em dupla precisão, a B200 é a escolha clara entre as Blackwell: 296 TFLOPS de FP64 no sistema, contra 10 TFLOPS da B300.

## Energia e refrigeração: o custo que não aparece na GPU

Um DGX B200 chega a cerca de 14,3 kW e um DGX B300 a cerca de 14 kW, num chassi de 10U no caso do B300. Dois sistemas desses num rack passam de 28 kW, muito acima do que a maioria das salas corporativas refrigeradas a ar suporta. Para a B300, fornecedores de nuvem recomendam refrigeração líquida. Antes de fechar a compra, faça a conta de [energia e refrigeração em kW por rack](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/).

A rede também muda: o DGX B300 vem com placas ConnectX-8 de 800 Gb/s por GPU, o dobro do DGX B200. Em clusters de vários nós, isso exige switches compatíveis; veja [InfiniBand ou Ethernet para cluster de IA](https://blog.tyar.com.br/infiniband-ou-ethernet-para-cluster-hpc-e-ia/).

## Erros comuns na escolha

1. **Comprar B300 para inferência de modelo que cabe numa H200.** A memória extra fica ociosa e o projeto elétrico fica mais caro.
2. **Escolher B300 para HPC.** O FP64 é cerca de 30 vezes menor que o da B200.
3. **Comparar só TFLOPS de FP4.** Se o seu modelo roda em FP8 ou BF16, B200 e B300 entregam o mesmo poder de cálculo.
4. **Ignorar o software.** FP4 depende de suporte no framework de inferência e de modelos quantizados nesse formato. Teste antes de dimensionar pela métrica de FP4.
5. **Esquecer o data center.** Um sistema de 8 GPUs Blackwell a ~14 kW pode exigir obra de energia e refrigeração.

## Como escolher em 4 perguntas

1. **Qual o maior modelo e em qual precisão?** Faça a conta de memória e divida por 141, 180 ou ~268 GB.
2. **A carga é inferência, fine-tuning ou treino completo?** Treino de modelos grandes empurra para B200/B300.
3. **Há FP64 no mesmo servidor?** Se sim, descarte a B300.
4. **Quantos kW por rack o ambiente suporta?** Se o limite é baixo, H200 ou GPUs PCIe.

Para desenvolver e validar modelos antes do servidor de produção, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU PCIe costuma ser o primeiro passo. E se a dúvida for comprar ou alugar, veja [GPU na nuvem ou servidor próprio para IA](https://blog.tyar.com.br/gpu-na-nuvem-ou-servidor-proprio-para-ia-tco/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores de IA com GPUs NVIDIA, com marcas homologadas e consultoria desde o primeiro contato. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues. Fazemos com você a conta de memória, energia e refrigeração para escolher entre H200, B200 e B300. Conheça as soluções de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [cluster de GPU](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [NVIDIA H200 Tensor Core GPU: especificações](https://www.nvidia.com/en-us/data-center/h200/)
- [NVIDIA HGX Platform: HGX B300 e HGX B200](https://www.nvidia.com/en-us/data-center/hgx/)
- [NVIDIA DGX B300](https://www.nvidia.com/en-us/data-center/dgx-b300/)
- [NVIDIA DGX B200](https://www.nvidia.com/en-us/data-center/dgx-b200/)
- [Verda: NVIDIA B300 vs B200, comparação completa](https://verda.com/blog/nvidia-b300-vs-b200-complete-gpu-comparison-to-date)
- [Tom's Hardware: anúncio da Blackwell Ultra B300](https://www.tomshardware.com/pc-components/gpus/nvidia-announces-blackwell-ultra-b300-1-5x-faster-than-b200-with-288gb-hbm3e-and-15-pflops-dense-fp4)
- [EleutherAI: Transformer Math 101](https://blog.eleuther.ai/transformer-math/)
