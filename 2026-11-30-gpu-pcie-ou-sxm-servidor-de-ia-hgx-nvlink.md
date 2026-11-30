---
title: "GPU PCIe ou SXM: qual formato escolher para servidor de IA"
slug: "gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink"
description: "GPU PCIe ou SXM (HGX)? Compare NVLink, banda entre GPUs, consumo, refrigeração e casos de uso para escolher o formato certo do seu servidor de IA."
date: "2026-11-30"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["GPU PCIe ou SXM", "NVIDIA HGX", "NVLink", "H200 NVL", "HGX B300", "RTX PRO 6000 Blackwell Server Edition", "tensor parallelism"]
focus_keyword: "gpu pcie ou sxm"
link_terms: ["GPU SXM", "plataforma HGX", "H200 NVL", "NVLink bridge"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual a diferença entre GPU PCIe e SXM?"
    a: "A GPU PCIe é uma placa que encaixa em slot PCI Express padrão e conversa com as outras GPUs pelo barramento PCIe (128 GB/s no Gen5) ou, em alguns modelos, por ponte NVLink. A GPU SXM é um módulo soldado numa placa-base HGX, com todas as GPUs ligadas por switches NVLink: 900 GB/s por GPU no H200 e 1,8 TB/s no B200 e B300."
  - q: "Preciso de GPU SXM para rodar LLM na empresa?"
    a: "Na maioria dos casos de inferência, não. Se o modelo cabe na memória de uma GPU ou de duas a quatro GPUs PCIe, um servidor PCIe atende. O SXM se justifica em treino distribuído, fine-tuning de modelos grandes e inferência de modelos que precisam de 8 GPUs trabalhando juntas com tensor parallelism."
  - q: "A RTX PRO 6000 Blackwell Server Edition tem NVLink?"
    a: "O datasheet da NVIDIA para a versão Server Edition não lista NVLink. A comunicação entre placas é feita por PCIe 5.0 x16. A placa tem 96 GB de GDDR7, até 600 W configuráveis e suporta até 4 instâncias MIG de 24 GB."
  - q: "O H200 NVL é PCIe ou SXM?"
    a: "É PCIe: placa de dois slots, refrigerada a ar, até 600 W configuráveis. Ele aceita ponte NVLink de 2 ou 4 vias com 900 GB/s por GPU, a mesma banda NVLink do H200 SXM, mas dentro de grupos de até quatro placas."
---

# GPU PCIe ou SXM: qual formato escolher para servidor de IA

GPU PCIe é a escolha certa quando o modelo cabe em uma a quatro GPUs e o foco é inferência, RAG ou desenvolvimento, porque usa servidores padrão, refrigeração a ar e menos energia por GPU. GPU SXM, montada em plataforma NVIDIA HGX com 4 ou 8 GPUs ligadas por NVLink, é a escolha quando o trabalho exige que muitas GPUs funcionem como uma só: treino distribuído, fine-tuning de modelos grandes e inferência de modelos que não cabem em poucas placas.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/), que reúne todos os subtemas.

## Resumo rápido

- **PCIe**: placa em slot padrão; GPUs conversam pelo PCIe Gen5 (128 GB/s) ou, em alguns modelos, por ponte NVLink de 2 ou 4 vias.
- **SXM (HGX)**: módulos em placa-base com switches NVLink; 900 GB/s por GPU no H200 e 1,8 TB/s no B200/B300, com todas as 8 GPUs ligadas entre si.
- **Consumo**: H200 SXM chega a 700 W por GPU; H200 NVL (PCIe) a 600 W, configurável.
- **Regra prática**: se o modelo cabe em uma GPU ou em um grupo pequeno, PCIe. Se precisa de 8 GPUs coladas em tensor parallelism ou de treino distribuído, SXM.

## O que muda entre GPU PCIe e SXM?

A diferença principal não é a GPU em si, mas **como as GPUs se conectam entre si**. Em inferência e treino com vários aceleradores, o modelo é dividido entre as placas e elas trocam dados o tempo todo. Quanto mais rápida essa conexão, menos tempo a GPU passa esperando.

- **PCIe**: a placa entra num slot PCI Express x16. Sem ponte, a comunicação entre GPUs passa pelo barramento PCIe, que no Gen5 oferece 128 GB/s. Alguns modelos, como o H200 NVL, aceitam ponte NVLink que liga grupos de 2 ou 4 placas.
- **SXM**: a GPU é um módulo encaixado numa placa-base NVIDIA HGX, com 4 ou 8 GPUs. Na geração Blackwell, todas ficam ligadas por switches NVLink de quinta geração, com 1,8 TB/s entre GPUs e 14,4 TB/s de banda NVLink total na placa de 8 GPUs.

### Comparação com dados oficiais

| Item | H200 NVL (PCIe) | H200 SXM | RTX PRO 6000 Server (PCIe) | HGX B300 (8x SXM) |
|---|---|---|---|---|
| Memória por GPU | 141 GB HBM3e | 141 GB HBM3e | 96 GB GDDR7 | 2,1 TB no total |
| Banda de memória | 4,8 TB/s | 4,8 TB/s | 1,6 TB/s | — |
| Ligação entre GPUs | Ponte NVLink 2 ou 4 vias, 900 GB/s por GPU | NVLink 900 GB/s | PCIe 5.0 x16 | NVLink 5, 1,8 TB/s por GPU |
| Potência máxima | até 600 W (configurável) | até 700 W (configurável) | até 600 W (configurável) | — |
| FP8 (com esparsidade) | 3.341 TFLOPS | 3.958 TFLOPS | — | 72 PFLOPS no total |
| MIG | até 7 × 16,5 GB | até 7 × 18 GB | até 4 × 24 GB | — |
| Servidores | MGX, até 8 GPUs | HGX com 4 ou 8 GPUs | Servidores PCIe padrão | HGX 8 GPUs |

Fontes: páginas oficiais da NVIDIA do H200 e da plataforma HGX e datasheet da RTX PRO 6000 Blackwell Server Edition.

Dois pontos chamam atenção. Primeiro, o H200 NVL e o H200 SXM têm a **mesma memória e a mesma banda de memória**; o SXM ganha em potência (700 W contra 600 W) e em desempenho FP8 (cerca de 18% a mais). Segundo, a RTX PRO 6000 Server Edition não lista NVLink no datasheet: entre placas, tudo passa por PCIe. Para comparar as duas GPUs mais comuns em projetos on-premise, veja [RTX PRO 6000 Blackwell ou H200: qual GPU escolher](https://blog.tyar.com.br/rtx-pro-6000-blackwell-ou-h200-qual-gpu-para-ia/).

## Quando GPU PCIe é suficiente?

PCIe atende bem a maioria dos projetos de IA corporativos que rodam um modelo pronto:

- **O modelo cabe em uma GPU.** Um LLM de 70 bilhões de parâmetros em FP8 ocupa cerca de 70 GB de pesos, o que cabe numa placa de 96 GB ou 141 GB. Sem divisão entre GPUs, a ligação entre elas quase não importa. Com [quantização FP8 ou INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/), modelos maiores também cabem.
- **Várias réplicas em vez de um modelo dividido.** Um servidor com 4 GPUs pode rodar 4 cópias do mesmo modelo, cada uma atendendo uma parte dos usuários. Escala bem e não depende de NVLink.
- **Grupos pequenos com ponte.** O H200 NVL liga até 4 GPUs por ponte NVLink a 900 GB/s por GPU, a mesma banda do H200 SXM, o que resolve modelos que precisam de 2 a 4 placas.
- **Ambiente misto.** Servidores PCIe padrão também recebem GPUs para renderização, VDI e visão computacional, e cabem em racks corporativos refrigerados a ar.

Quando as GPUs não têm NVLink, a documentação do vLLM recomenda considerar **pipeline parallelism** (dividir o modelo por camadas) em vez de tensor parallelism, porque ele troca menos dados entre as placas. O artigo [vLLM ou Ollama: qual usar para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/) explica como configurar o servidor de inferência.

## Quando vale a pena ir para SXM (HGX)?

O SXM se paga quando a comunicação entre GPUs vira o gargalo:

- **Treino e fine-tuning completo de modelos grandes.** Gradientes e parâmetros são sincronizados entre todas as GPUs a cada passo. Com NVLink a 1,8 TB/s por GPU contra 128 GB/s do PCIe Gen5, a diferença de banda passa de 10 vezes.
- **Inferência de modelos que exigem 8 GPUs.** Um modelo com centenas de bilhões de parâmetros em FP8 não cabe em 4 placas de 141 GB. Na HGX B300, as 8 GPUs somam 2,1 TB de memória e operam como um só domínio NVLink.
- **Cluster multinó.** A HGX B300 traz 1,6 TB/s de banda de rede por sistema (0,8 TB/s na B200), pensada para clusters com InfiniBand ou Ethernet de alta velocidade. Veja [InfiniBand ou Ethernet para cluster de IA](https://blog.tyar.com.br/infiniband-ou-ethernet-para-cluster-hpc-e-ia/).
- **Densidade.** Oito GPUs num único chassi ocupam menos espaço e simplificam a gestão do que vários servidores PCIe menores.

O custo vem na infraestrutura: GPUs de 700 W ou mais, chassis de 8 GPUs e, nas gerações mais novas, frequentemente refrigeração líquida. Antes de fechar um projeto HGX, confira a [energia e refrigeração por rack](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/) do seu data center.

## Exemplos práticos de dimensionamento

| Caso | Formato indicado | Por quê |
|---|---|---|
| Chatbot interno com modelo de 8B a 32B, até centenas de usuários | 1 a 2 GPUs PCIe (RTX PRO 6000 ou L40S) | Modelo cabe numa GPU; escala com réplicas |
| RAG com modelo de 70B em FP8 | 2 a 4 GPUs PCIe, de preferência com 141 GB ou 96 GB | Pesos cabem em uma GPU; as demais dão cache KV e réplicas |
| Modelo de 70B em FP16 com contexto longo | 4x H200 NVL com ponte NVLink de 4 vias | Precisa dividir o modelo; ponte dá 900 GB/s entre as 4 |
| Fine-tuning completo de modelo de 70B | HGX 8 GPUs (H200 ou B200/B300) | Treino exige sincronização intensa entre todas as GPUs |
| Modelo de centenas de bilhões de parâmetros em produção | HGX B300 | 2,1 TB de memória num único domínio NVLink |

Para desenvolvimento e prototipagem antes do servidor, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma ou duas GPUs PCIe costuma ser o primeiro passo mais econômico.

## Erros comuns na escolha

1. **Comprar SXM para inferência de modelo que cabe numa GPU.** Paga-se por NVLink que não será usado.
2. **Usar tensor parallelism em GPUs sem NVLink sem testar.** Em placas ligadas só por PCIe, a troca de dados pode limitar o ganho. Teste também pipeline parallelism e réplicas.
3. **Olhar só para TFLOPS.** H200 NVL e SXM têm a mesma memória; para LLM, memória e banda de memória pesam tanto quanto o poder de cálculo.
4. **Ignorar energia.** Oito GPUs de 700 W são 5,6 kW só em GPU, antes de CPU, rede e refrigeração.
5. **Esquecer o crescimento.** Se o plano é fazer fine-tuning de modelos grandes em 12 a 18 meses, um servidor PCIe sem ponte pode virar gargalo cedo.

## Como escolher entre PCIe e SXM

Responda a três perguntas: (1) o maior modelo que você vai rodar cabe em quantas GPUs, na precisão escolhida? (2) a carga é inferência, fine-tuning leve ou treino distribuído? (3) quantos kW por rack seu ambiente suporta, e com qual refrigeração? Se a resposta for "até 4 GPUs, inferência, rack refrigerado a ar", PCIe resolve. Se for "8 GPUs ou mais, treino, rack de alta densidade", HGX com SXM é o caminho.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores de IA com GPUs PCIe e SXM, com marcas homologadas e consultoria desde o primeiro contato. São mais de 25 anos de experiência e mais de 3.600 projetos. Conheça as soluções de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores de alta performance](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA H200 Tensor Core GPU: especificações](https://www.nvidia.com/en-us/data-center/h200/)
- [NVIDIA HGX Platform: especificações HGX B300 e B200](https://www.nvidia.com/en-us/data-center/hgx/)
- [NVIDIA RTX PRO 6000 Blackwell Server Edition: datasheet](https://www.akamai.com/site/en/documents/corporate/nvidia-rtx-pro-6000-blackwell-server-edition-datasheet.pdf)
- [AMAX: NVIDIA H200 NVL vs NVIDIA HGX H200](https://www.amax.com/nvidia-h200-nvl-vs-nvidia-hgx-h200/)
- [vLLM: Parallelism and Scaling](https://docs.vllm.ai/en/latest/serving/parallelism_scaling/)
