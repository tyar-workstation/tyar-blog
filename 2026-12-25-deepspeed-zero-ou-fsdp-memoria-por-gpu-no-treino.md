---
title: "DeepSpeed ZeRO ou FSDP: quanta memória por GPU no treino de IA"
slug: "deepspeed-zero-ou-fsdp-memoria-por-gpu-no-treino"
description: "Como ZeRO-1, 2, 3 e FSDP dividem pesos, gradientes e otimizador entre GPUs, quanta VRAM e RAM cada um exige e qual servidor escolher para treinar."
date: "2026-12-25"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["DeepSpeed", "ZeRO-3", "FSDP", "treinamento distribuído", "fine-tuning completo", "NVLink", "ZeRO-Offload"]
focus_keyword: "deepspeed zero ou fsdp"
link_terms: ["DeepSpeed ZeRO", "FSDP", "ZeRO-Offload", "treinamento distribuído"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/servidores"
faq:
  - q: "Qual a diferença entre ZeRO-1, ZeRO-2 e ZeRO-3?"
    a: "O ZeRO-1 divide entre as GPUs só os estados do otimizador; o ZeRO-2 divide também os gradientes; o ZeRO-3 divide ainda os pesos do modelo, que são reunidos camada a camada durante o forward e o backward."
  - q: "FSDP e DeepSpeed ZeRO-3 fazem a mesma coisa?"
    a: "Na essência, sim: o fully_shard do PyTorch fragmenta parâmetros, gradientes e estados do otimizador entre as GPUs, como o ZeRO-3. A escolha costuma depender do framework que a equipe já usa e dos recursos de offload necessários."
  - q: "Quanta memória por GPU o ZeRO-3 precisa?"
    a: "Pela fórmula da documentação do DeepSpeed, cerca de 18 bytes por parâmetro divididos pelo total de GPUs, mais a maior camada do modelo, sem contar ativações. Um modelo de 70 bilhões de parâmetros em 8 GPUs pede uns 157 GB por GPU só para os estados do modelo."
  - q: "Offload para CPU dispensa GPUs com mais memória?"
    a: "Reduz muito a VRAM necessária, mas transfere a carga para a RAM do servidor e para o barramento PCIe, o que deixa o treino mais lento. No exemplo oficial do DeepSpeed com um modelo de 2,85 bilhões de parâmetros, o offload pede cerca de 127 GB de RAM."
---

# DeepSpeed ZeRO ou FSDP: quanta memória por GPU no treino de IA

DeepSpeed ZeRO e PyTorch FSDP resolvem o mesmo problema: dividir pesos, gradientes e estados do otimizador entre várias GPUs para que um modelo que não cabe em uma placa possa ser treinado. O ZeRO-3 e o FSDP fragmentam tudo e exigem cerca de 18 bytes por parâmetro divididos pelo número de GPUs, mais ativações. A escolha entre eles é mais de framework do que de hardware, mas o estágio de fragmentação e o uso de offload mudam bastante quanta VRAM, RAM e interconexão o servidor precisa ter.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **ZeRO-1** divide só o otimizador, **ZeRO-2** divide otimizador e gradientes, **ZeRO-3/FSDP** divide também os pesos.
- Pela documentação do DeepSpeed, o ZeRO-3 sem offload pede cerca de **18 × parâmetros ÷ nº de GPUs** por GPU, mais a maior camada e as ativações.
- Um modelo de **70B** em treino completo não cabe em 8 GPUs de 141 GB com ZeRO-3 puro: são ~157 GB por GPU só de estados do modelo.
- **Offload para CPU/NVMe** troca VRAM por RAM, SSD e tempo de treino.
- ZeRO-3 e FSDP fazem all-gather dos pesos a cada passo: **NVLink** entre as GPUs faz diferença real.

## Por que o treino gasta tanta memória?

Na inferência, a GPU guarda basicamente os pesos e o KV cache. No treino completo com o otimizador Adam, cada parâmetro carrega muito mais. A página de requisitos de memória do DeepSpeed faz a conta assim:

| Componente por parâmetro | Bytes |
|---|---|
| Pesos em FP32 | 4 |
| Gradientes em FP32 | 4 |
| Momento do Adam | 4 |
| Variância do Adam | 4 |
| Cópia dos pesos em FP16/BF16 (precisão mista) | 2 |
| **Total** | **18** |

Ou seja, um modelo de 8 bilhões de parâmetros precisa de cerca de 144 GB só para os estados do modelo, antes de qualquer ativação. Nenhuma GPU sozinha comporta isso; daí a necessidade de dividir. Se a meta é ajustar um modelo pronto, e não treinar todos os pesos, vale ler antes o artigo sobre [servidor para fine-tuning de LLM](https://blog.tyar.com.br/servidor-para-fine-tuning-de-llm-gpu-vram-e-ram/), porque LoRA e QLoRA reduzem essa conta drasticamente.

## O que cada estágio do ZeRO divide?

Segundo o tutorial oficial do DeepSpeed:

| Estágio | O que é dividido entre as GPUs | Memória por GPU (sem offload) | Comunicação |
|---|---|---|---|
| ZeRO-1 | Estados do otimizador (pesos FP32, momento e variância) | Maior | Menor |
| ZeRO-2 | Otimizador + gradientes | 4 × P + 16 × P ÷ N | Moderada |
| ZeRO-3 | Otimizador + gradientes + pesos | maior camada + 18 × P ÷ N | Maior |

*P = número de parâmetros; N = total de GPUs em todos os nós. Fórmulas da documentação do DeepSpeed, apenas para estados do modelo.*

O próprio tutorial dá a escala do ganho: em um GPT-2 de 1,5 bilhão de parâmetros, os estados do Adam ocupam 18 GB; com ZeRO-1 em 8 GPUs, caem para 2,25 GB por GPU.

A documentação da Hugging Face resume a regra prática: cada estágio e cada nível de offload reduz o pico de memória, ao custo de mais comunicação entre GPUs. Por isso a recomendação é usar o ZeRO-2 e só passar para o ZeRO-3 quando o modelo não couber.

## E o FSDP do PyTorch?

O `fully_shard` (FSDP2) fragmenta parâmetros, gradientes e estados do otimizador entre os processos de dados paralelos, o mesmo princípio do ZeRO-3. Três opções afetam o hardware:

- **`reshard_after_forward`**: com `True`, os pesos são liberados depois do forward e reunidos de novo no backward (menos memória, mais tráfego). Com `False`, ficam inteiros na memória após o forward (mais memória, menos tráfego), um comportamento próximo do ZeRO-2.
- **HSDP (malha 2D)**: os pesos são fragmentados em uma dimensão e replicados na outra. Na prática, fragmenta-se dentro do servidor e replica-se entre servidores, o que tende a poupar a rede entre nós.
- **`CPUOffloadPolicy`**: leva parâmetros, gradientes e estados do otimizador para a RAM, e o passo do otimizador roda na CPU.

| Critério | DeepSpeed ZeRO | PyTorch FSDP2 |
|---|---|---|
| Fragmentação total | ZeRO-3 | `fully_shard` |
| Offload para CPU | Sim (ZeRO-Offload) | Sim (`CPUOffloadPolicy`) |
| Offload para NVMe | Sim (ZeRO-Infinity) | Não previsto na API |
| Estimador de memória pronto | Sim (`estimate_zero3_...`) | Não |
| Integração | Hugging Face, Accelerate | Nativa no PyTorch |

Se o servidor tem pouca VRAM e muito NVMe, o ZeRO-Infinity é o diferencial. Fora isso, a decisão costuma seguir o código que a equipe já mantém.

## Exemplos práticos de dimensionamento

Usando as fórmulas acima (estados do modelo apenas; ativações, buffers de comunicação e fragmentação de memória vêm por cima, então deixe folga de 20% a 30%):

| Modelo (treino completo) | Estratégia | GPUs | Memória por GPU estimada | Cabe em 141 GB (H200)? | Cabe em 96 GB (RTX PRO 6000)? |
|---|---|---|---|---|---|
| 8B | ZeRO-2 | 8 | 32 + 16 = 48 GB | Sim | Sim |
| 8B | ZeRO-3 | 8 | ~18 GB + maior camada | Sim | Sim |
| 70B | ZeRO-2 | 8 | 280 + 140 = 420 GB | Não | Não |
| 70B | ZeRO-3 | 8 | ~157,5 GB | Não | Não |
| 70B | ZeRO-3 | 16 (2 nós) | ~78,8 GB | Sim, com folga para ativações | Apertado |

Duas conclusões aparecem na tabela. Primeiro, o ZeRO-2 tem um piso de 4 bytes por parâmetro em cada GPU, então não escala para modelos grandes. Segundo, treinar 70B por completo é um projeto de dois ou mais servidores de 8 GPUs, com rede entre nós dimensionada para isso. Para a conta de quantas GPU-horas um treino consome, veja [treinar LLM do zero: quantas GPUs e GPU-horas](https://blog.tyar.com.br/treinar-llm-do-zero-quantas-gpus-e-gpu-horas/).

### O custo do offload

O exemplo oficial do DeepSpeed com o T5-3B (2,85 bilhões de parâmetros, 8 GPUs) mostra a troca:

| Configuração ZeRO-3 | RAM por nó | VRAM por GPU |
|---|---|---|
| Sem offload | 127,48 GB (1,47 GB com `zero_init`) | 6,10 GB |
| Otimizador na CPU | 127,48 GB (63,74 GB com `zero_init`) | 0,79 GB |
| Otimizador e pesos na CPU | 127,48 GB (71,71 GB com `zero_init`) | 0,12 GB |

A VRAM cai quase a zero, mas o servidor precisa de RAM proporcional ao modelo, e a Hugging Face lembra que a memória fixada (pinned) fica indisponível para outros processos. Para dimensionar processador e memória nesse cenário, consulte [CPU e memória RAM para servidor de IA](https://blog.tyar.com.br/cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar/).

## Como a interconexão entra na conta?

No ZeRO-3 e no FSDP, os pesos de cada camada são reunidos (all-gather) no forward e no backward, e os gradientes são reduzidos a cada passo. Essa troca passa pela ligação entre GPUs. Na página da NVIDIA, a H200 SXM tem NVLink de 900 GB/s contra 128 GB/s do PCIe Gen5; a H200 NVL alcança 900 GB/s por GPU com pontes NVLink de 2 ou 4 vias. A RTX PRO 6000 Blackwell Server Edition, com 96 GB GDDR7, não lista NVLink nas especificações, então a comunicação vai pelo PCIe.

Na prática:

- **Treino completo com ZeRO-3/FSDP em modelos grandes**: servidores HGX com NVLink. A diferença está detalhada em [GPU PCIe ou SXM para servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).
- **Fine-tuning com LoRA ou ZeRO-2 em modelos até a faixa de 8B a 14B**: GPUs PCIe atendem bem.
- **Mais de um nó**: a rede vira gargalo; veja [rede para servidor de IA: NICs e banda por GPU](https://blog.tyar.com.br/rede-para-servidor-de-ia-nics-e-banda-por-gpu/).

ZeRO e FSDP dividem dados e estados do modelo; tensor e pipeline parallelism dividem as camadas e as operações. Em treinos grandes eles se combinam, assunto de [LLM em várias GPUs: tensor, pipeline e expert parallelism](https://blog.tyar.com.br/llm-em-varias-gpus-tensor-pipeline-expert-parallelism/).

## Erros comuns

1. **Dimensionar só pelos pesos.** Treinar com Adam pede cerca de 18 bytes por parâmetro, não 2.
2. **Esquecer as ativações.** As fórmulas do DeepSpeed cobrem só os estados do modelo; a própria documentação deixa a parte de ativações em aberto. Use activation checkpointing e meça.
3. **Usar ZeRO-3 sem necessidade.** Se o modelo cabe com ZeRO-2, ele é mais rápido.
4. **Contar com offload sem RAM.** Offload pede centenas de GB de memória no servidor em modelos de poucos bilhões de parâmetros.
5. **Montar treino multi-GPU sem NVLink.** Funciona, mas o tempo de cada passo cresce com o tráfego de all-gather.
6. **Comprar antes de testar.** Rode `estimate_zero3_model_states_mem_needs_all_cold` com o tamanho do seu modelo e faça uma prova de conceito curta.

Se o treino é de modelos menores ou de prototipagem, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com 2 a 4 GPUs e bastante RAM resolve sem ir para o data center.

## Como a Tyar pode ajudar

A Tyar dimensiona e entrega servidores com GPU para treino e fine-tuning a partir do seu modelo, do tamanho do dataset e do framework (DeepSpeed ou FSDP), com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. Veja as opções em [Servidores](https://tyar.com.br/produtos/servidores) e em [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial).

---

**Fontes:**

- [DeepSpeed: Zero Redundancy Optimizer (tutorial)](https://www.deepspeed.ai/tutorials/zero/)
- [DeepSpeed: Memory Requirements](https://deepspeed.readthedocs.io/en/stable/memory.html)
- [Hugging Face Transformers: DeepSpeed](https://huggingface.co/docs/transformers/main/deepspeed)
- [PyTorch: torch.distributed.fsdp.fully_shard](https://docs.pytorch.org/docs/stable/distributed.fsdp.fully_shard.md)
- [NVIDIA H200](https://www.nvidia.com/en-us/data-center/h200/)
- [NVIDIA RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
