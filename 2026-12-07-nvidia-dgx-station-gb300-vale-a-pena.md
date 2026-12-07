---
title: "NVIDIA DGX Station GB300: vale a pena? Specs e quando usar"
slug: "nvidia-dgx-station-gb300-vale-a-pena"
description: "DGX Station GB300: 252 GB de HBM3e, 748 GB de memória coerente e 1.600 W. Veja quando ela compensa frente a DGX Spark, workstation RTX PRO ou servidor."
date: "2026-12-07"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["DGX Station", "GB300", "Blackwell Ultra", "HBM3e", "IA local", "ConnectX-8", "RTX PRO 6000"]
focus_keyword: "DGX Station GB300"
link_terms: ["DGX Station", "GB300 Grace Blackwell Ultra", "memória coerente"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanta memória tem a NVIDIA DGX Station GB300?"
    a: "São até 252 GB de HBM3e na GPU, com 7,1 TB/s, e 496 GB de LPDDR5X na CPU, com 396 GB/s. Somadas pelo NVLink-C2C, formam até 748 GB de memória coerente."
  - q: "Qual o tamanho de modelo que a DGX Station roda?"
    a: "A NVIDIA indica inferência de modelos de até 1 trilhão de parâmetros e fine-tuning completo local. A velocidade é maior quando o modelo e o cache KV cabem nos 252 GB de HBM3e."
  - q: "A DGX Station liga em tomada comum?"
    a: "A NVIDIA informa consumo total de 1.600 W e pede circuito de 20 A. É preciso planejar um circuito dedicado e nobreak compatível antes da instalação."
  - q: "Qual a diferença entre DGX Station e DGX Spark?"
    a: "O DGX Spark tem 128 GB unificados a 273 GB/s e fonte de 240 W, para prototipagem. A DGX Station tem 252 GB de HBM3e a 7,1 TB/s, rede de até 800 Gb/s e atende cargas bem maiores."
  - q: "A DGX Station roda Windows?"
    a: "A versão padrão usa Ubuntu com as ferramentas de IA da NVIDIA. A NVIDIA também anuncia uma configuração com suporte a Microsoft Windows e WSL."
---

# NVIDIA DGX Station GB300: vale a pena? Specs e quando usar

A NVIDIA DGX Station GB300 vale a pena quando a equipe precisa rodar, ajustar e testar **modelos muito grandes (centenas de bilhões de parâmetros) em uma máquina de mesa**, com memória de GPU de datacenter (252 GB de HBM3e a 7,1 TB/s) e sem depender de nuvem. Ela não substitui um servidor de produção com redundância, e exige planejamento elétrico: são 1.600 W por sistema. Para modelos que cabem em 96 GB, uma workstation com RTX PRO 6000 costuma resolver com menos investimento.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Usa o superchip **GB300 Grace Blackwell Ultra Desktop**: GPU Blackwell Ultra com **252 GB de HBM3e (7,1 TB/s)** e CPU Grace de 72 núcleos com **496 GB de LPDDR5X (396 GB/s)**.
- CPU e GPU se comunicam por NVLink-C2C (900 GB/s bidirecional), somando **até 748 GB de memória coerente**.
- A NVIDIA indica inferência de modelos de **até 1 trilhão de parâmetros** e fine-tuning completo local.
- Rede **ConnectX-8 de até 800 Gb/s** (2× QSFP112 de 400 Gb/s), MIG em até 7 instâncias e **1.600 W** de consumo total.
- É vendida por parceiros OEM (ASUS, Dell, Gigabyte, HP, MSI e Supermicro); a NVIDIA não publica preço.

## O que é a DGX Station GB300

É uma workstation de IA projetada pela NVIDIA e fabricada por OEMs. Em vez de uma placa de vídeo PCIe, ela usa um superchip que coloca CPU Arm e GPU de classe datacenter na mesma placa, ligadas por NVLink-C2C. A proposta é dar ao time de IA, numa mesa, o mesmo tipo de memória (HBM3e) e a mesma pilha de software usados nos sistemas DGX de datacenter.

### Especificações principais

| Item | DGX Station (GB300) |
|---|---|
| GPU | 1× NVIDIA Blackwell Ultra |
| Memória da GPU | Até 252 GB HBM3e, 7,1 TB/s |
| CPU | Grace, 72 núcleos Neoverse V2 (Arm) |
| Memória da CPU | Até 496 GB LPDDR5X, 396 GB/s |
| Memória coerente total | Até 748 GB |
| Interconexão CPU-GPU | NVLink-C2C, 900 GB/s (bidirecional) |
| IA (FP4) | Até 20 PFLOPS com esparsidade |
| FP8 / BF16 | 10 PFLOPS / 5 PFLOPS (com esparsidade) |
| Rede | ConnectX-8 SuperNIC, até 800 Gb/s (2× QSFP112 de 400 Gb/s), 10 GbE e 1 GbE (BMC) |
| Expansão | 1× PCIe Gen5 x16 e 2× PCIe Gen5 x16 (x8 elétrico); 4 slots M.2 Gen5 |
| GPU adicional | Até uma RTX PRO Blackwell (ex.: RTX PRO 6000) |
| MIG | Até 7 instâncias |
| Sistema | Ubuntu (base 24.04) com ferramentas de IA da NVIDIA; opção com Windows |
| Energia | 1.600 W totais, circuito de 20 A |

Vem com CUDA, cuDNN, TensorRT, PyTorch, Jupyter e servidores de inferência como vLLM, SGLang e Ollama, segundo o guia de desenvolvimento da NVIDIA.

## Os 748 GB são todos "memória de GPU"?

Não, e esse é o ponto mais importante na hora de dimensionar. Os 748 GB somam duas memórias com velocidades bem diferentes:

| Memória | Capacidade | Banda |
|---|---|---|
| HBM3e (GPU) | 252 GB | 7,1 TB/s |
| LPDDR5X (CPU) | 496 GB | 396 GB/s |

Na geração de texto, cada token exige ler os pesos do modelo, então a banda manda no desempenho. Um modelo cujos pesos e [cache KV](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/) cabem nos 252 GB de HBM3e roda na faixa de 7,1 TB/s. O que transborda para a LPDDR5X fica sujeito a uma banda cerca de 18 vezes menor. A conta de capacidade é simples: um modelo de 1 trilhão de parâmetros em FP4 (0,5 byte por parâmetro) ocupa cerca de 500 GB só de pesos, ou seja, cabe na memória coerente, mas não na HBM3e. Roda, mas não com a velocidade de um modelo que cabe inteiro na GPU.

Regra prática: dimensione pelo que precisa ficar na HBM3e e trate a LPDDR5X como espaço extra para modelos maiores, offload e dados.

## DGX Station, DGX Spark, workstation ou servidor?

| Equipamento | Memória para IA | Banda | Energia | Perfil |
|---|---|---|---|---|
| [DGX Spark](https://blog.tyar.com.br/nvidia-dgx-spark-vale-a-pena-para-empresas/) | 128 GB unificados | 273 GB/s | Fonte de 240 W | Prototipagem individual |
| Workstation com RTX PRO 6000 Blackwell | 96 GB GDDR7 por placa | 1.792 GB/s | 600 W por placa | Modelos até ~96 GB, CUDA x86, render e simulação |
| DGX Station GB300 | 252 GB HBM3e + 496 GB LPDDR5X | 7,1 TB/s (HBM3e) | 1.600 W | Modelos de centenas de bilhões de parâmetros, fine-tuning completo |
| Servidor multi-GPU | Soma das GPUs (ex.: 8 placas) | Por GPU | Vários kW por rack | Produção, muitos usuários, alta disponibilidade |

Algumas leituras da tabela:

- **Frente ao DGX Spark**, a Station tem cerca de 26 vezes mais banda na memória da GPU. O Spark serve para testar; a Station aguenta trabalho pesado contínuo de uma equipe.
- **Frente a uma RTX PRO 6000**, a Station oferece 2,6 vezes mais memória de GPU e cerca de 4 vezes mais banda. Se o seu maior modelo cabe em 96 GB, a workstation x86 é mais flexível (Windows, softwares de engenharia, várias placas). Veja as diferenças entre as versões dessa placa em [RTX PRO 6000 Workstation, Max-Q ou Server Edition](https://blog.tyar.com.br/rtx-pro-6000-workstation-max-q-ou-server-edition/).
- **Frente a um servidor**, a Station não tem fontes redundantes declaradas nem é pensada para rack. Para chatbot ou RAG atendendo dezenas de usuários com SLA, um [servidor de IA dimensionado pelo número de usuários](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/) continua sendo o caminho.

## Para quem a DGX Station faz sentido

- **Equipes de P&D e laboratórios de IA** que trabalham com modelos de 100B a 400B parâmetros e precisam iterar rápido sem fila de cluster. Veja também [como montar um laboratório de IA](https://blog.tyar.com.br/laboratorio-de-ia-como-montar-universidade-empresa/).
- **Fine-tuning completo com dados sensíveis**, quando a política da empresa impede enviar dados para nuvem.
- **Compartilhamento entre várias pessoas**: com MIG, a GPU pode ser dividida em até 7 instâncias isoladas, útil para um pequeno time de cientistas de dados.
- **Validação antes do datacenter**: a pilha de software é a mesma dos sistemas DGX, o que facilita levar o projeto depois para servidores.

## Quando não é a melhor escolha

- **Produção com muitos usuários e SLA**: falta redundância de servidor de rack.
- **Softwares só x86/Windows nativos**: a CPU é Arm. Confirme se suas ferramentas têm build Arm64 ou se a versão com Windows atende.
- **Modelos pequenos (até 70B quantizados)**: uma ou duas RTX PRO 6000 numa workstation x86 resolvem com mais flexibilidade.
- **Escritório sem infraestrutura elétrica**: 1.600 W em circuito de 20 A pedem circuito dedicado, nobreak dimensionado e boa ventilação na sala.

## Como dimensionar antes de comprar

1. **Liste o maior modelo e a precisão** (BF16, FP8, FP4). Calcule pesos + cache KV e compare com os 252 GB de HBM3e.
2. **Defina quantos usuários simultâneos.** Se forem poucos (time de P&D), a Station atende; se forem dezenas, pense em servidor.
3. **Verifique compatibilidade Arm64** das bibliotecas, contêineres e ferramentas internas.
4. **Planeje energia e refrigeração**: circuito, nobreak e calor dissipado no ambiente.
5. **Planeje dados**: são 4 slots M.2 Gen5 internos; para datasets grandes, use as portas de 400 Gb/s para um storage em rede.

Se o seu caso cabe em GPUs PCIe, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com RTX PRO pode entregar o que você precisa com mais opções de configuração. Para cientistas de dados, veja também [como configurar uma workstation para ciência de dados](https://blog.tyar.com.br/workstation-para-ciencia-de-dados-como-configurar/).

## Erros comuns

- **Ler 748 GB como memória de GPU.** Só 252 GB são HBM3e; o resto é LPDDR5X, bem mais lenta.
- **Comparar só os 20 PFLOPS.** O número é em FP4 com esparsidade. Para LLMs, olhe banda de memória e capacidade de HBM primeiro.
- **Ignorar a parte elétrica.** 1.600 W numa tomada de escritório comum é risco de desarme e de dano.
- **Usar como servidor de produção.** Para atendimento contínuo a muitos usuários, prefira servidor de rack com redundância e monitoramento.
- **Esquecer a arquitetura Arm.** Teste o software da equipe antes da compra.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA há mais de 25 anos, com mais de 3.600 projetos e 18.700 máquinas entregues. Nossa consultoria compara, para o seu caso, uma estação de IA de mesa, uma workstation com RTX PRO ou um servidor multi-GPU, a partir do tamanho do modelo, da precisão e do número de usuários, e cuida do suporte pós-venda.

👉 Conheça nossas soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e as [Workstations](https://tyar.com.br/produtos/workstations) para IA.

---

**Fontes:**

- [NVIDIA DGX Station – página do produto e especificações](https://www.nvidia.com/en-us/products/workstations/dgx-station/)
- [NVIDIA DGX Station Development Guide – System Overview](https://docs.nvidia.com/dgx/dgx-station-development-guide/latest/overview.html)
- [NVIDIA DGX Station Development Guide – Introduction](https://docs.nvidia.com/dgx/dgx-station-development-guide/Intro.html)
- [NVIDIA DGX Station for Windows](https://www.nvidia.com/en-us/products/workstations/dgx-station-for-windows/)
- [Tom's Hardware – Nvidia launches DGX Station with GB300](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-launches-dgx-station-with-its-bleeding-edge-gb300-grace-blackwell-superchip-now-available-to-order-and-will-begin-shipping-in-the-coming-months)
- [NVIDIA DGX Spark – Hardware Overview](https://docs.nvidia.com/dgx/dgx-spark/hardware.html)
- [NVIDIA RTX PRO 6000 Blackwell Workstation Edition](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/)
