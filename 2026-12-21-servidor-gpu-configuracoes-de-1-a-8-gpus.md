---
title: "Servidor GPU: configurações de 1 a 8 GPUs e quando usar cada"
slug: "servidor-gpu-configuracoes-de-1-a-8-gpus"
description: "Servidor GPU com 1, 2, 4 ou 8 placas: formatos torre, rack 2U, 4U PCIe e HGX SXM, consumo em kW e qual configuração atende cada carga de trabalho."
date: "2026-12-21"
author: "Equipe Tyar"
category: "Servidores"
tags: ["servidor gpu", "servidor com gpu", "rtx pro 6000 server edition", "hgx b200", "l40s", "servidor 4u 8 gpus", "deep learning"]
focus_keyword: "servidor gpu"
link_terms: ["servidor GPU", "servidor com 8 GPUs", "servidor 4U com GPUs PCIe", "configurações de servidor GPU"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/servidores"
faq:
  - q: "Quantas GPUs cabem em um servidor GPU?"
    a: "Depende do chassi. Torres e workstations costumam aceitar até 4 GPUs (a RTX PRO 6000 Max-Q foi feita para até 4 por sistema), servidores 2U aceitam até 4 GPUs de dois slots e servidores 4U chegam a 8 GPUs PCIe de dois slots de até 600 W. Plataformas HGX/DGX usam 8 GPUs SXM interligadas por NVLink."
  - q: "Quanto consome um servidor com 8 GPUs?"
    a: "Só as GPUs de um 4U com 8 RTX PRO 6000 Server Edition podem somar 4,8 kW (8 × 600 W), sem contar CPUs, memória e ventiladores. Um NVIDIA DGX B200 com 8 GPUs Blackwell SXM tem consumo máximo de cerca de 14,3 kW em 10U."
  - q: "Quando preciso de GPUs SXM (HGX) em vez de PCIe?"
    a: "Quando o trabalho exige comunicação intensa entre GPUs, como treinar ou ajustar modelos grandes divididos entre as 8 placas. O DGX B200, por exemplo, tem 1.440 GB de HBM3e e 14,4 TB/s de banda NVLink agregada. Para inferência, renderização e data science, GPUs PCIe costumam bastar."
  - q: "Servidor GPU em torre serve para empresa?"
    a: "Serve para 1 a 4 GPUs em escritório sem rack, laboratório ou prova de conceito. Acima disso, ou quando a máquina precisa de redundância de fonte e gerenciamento remoto em data center, o formato rack é o mais indicado."
---

# Servidor GPU: configurações de 1 a 8 GPUs e quando usar cada

Um servidor GPU pode ter de 1 a 8 aceleradores, e a quantidade certa depende da carga de trabalho: 1 a 2 GPUs atendem inferência e desenvolvimento, 4 GPUs PCIe cobrem fine-tuning e vários usuários ao mesmo tempo, e 8 GPUs (PCIe em 4U ou SXM em plataformas HGX/DGX) são para treino de modelos grandes e inferência em escala. O formato (torre, 2U, 4U ou HGX) define quanto de energia, refrigeração e espaço em rack você vai precisar.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **1–2 GPUs:** inferência de modelos pequenos e médios, desenvolvimento, renderização e data science; cabe em torre ou rack 1U/2U.
- **4 GPUs:** o ponto de equilíbrio para empresas médias. Cabe em torre (até 4 RTX PRO 6000 Max-Q de 300 W) ou rack 2U (até 4 GPUs de dois slots).
- **8 GPUs PCIe (4U):** até 8 GPUs de 600 W, como a RTX PRO 6000 Server Edition (96 GB cada, 768 GB no total). Só as GPUs somam 4,8 kW.
- **8 GPUs SXM (HGX/DGX):** NVLink entre as placas, para treino e modelos que não cabem em uma GPU. O DGX B200 chega a ~14,3 kW em 10U.
- Antes de escolher, defina modelo, número de usuários simultâneos e se a sala aguenta a carga elétrica e térmica.

## O que é um servidor GPU?

É um servidor projetado para hospedar uma ou mais placas de vídeo de data center (GPUs) com alimentação, ventilação e slots PCIe dimensionados para elas. Diferente de um servidor comum, em que a CPU é o centro, aqui as GPUs fazem o trabalho pesado: inferência e treino de modelos de IA, deep learning, machine learning, renderização, simulação e análise de dados acelerada.

A busca por "servidor dedicado com placa de vídeo" costuma esbarrar em uma dúvida prática: dá para colocar várias GPUs em qualquer servidor? Não. Cada GPU de data center pode consumir de 75 W a 600 W (ou mais, no caso das SXM), ocupa um ou dois slots e precisa de fluxo de ar específico. O chassi precisa ser homologado para aquela GPU, na quantidade desejada.

## Quais são os formatos de servidor GPU?

| Formato | GPUs típicas | Exemplo de GPU | Memória de GPU total | Consumo só das GPUs | Uso principal |
|---|---|---|---|---|---|
| Torre / workstation | 1 a 4 | RTX PRO 6000 Max-Q (96 GB, 300 W) | até 384 GB | até 1,2 kW | P&D, prova de conceito, escritório sem rack |
| Rack 2U | até 4 de dois slots | L40S (48 GB, 350 W) | até 192 GB | até 1,4 kW | Inferência, VDI, renderização |
| Rack 4U PCIe | até 8 de dois slots | RTX PRO 6000 Server Edition (96 GB, até 600 W) | até 768 GB | até 4,8 kW | Inferência em escala, fine-tuning, multiusuário |
| HGX / DGX (SXM) | 8 com NVLink | DGX B200 (8 GPUs Blackwell) | 1.440 GB HBM3e | sistema ~14,3 kW | Treino, modelos muito grandes |

Os valores de memória e consumo das GPUs vêm das fichas técnicas da NVIDIA; a capacidade dos chassis, das fichas da Dell (PowerEdge R760xa em 2U e XE7745 em 4U). Para entender as diferenças físicas e de manutenção entre os formatos, veja também [servidor rack ou torre: qual escolher](https://blog.tyar.com.br/servidor-rack-ou-torre-qual-escolher/).

## Quando usar cada configuração?

### 1 GPU: começar sem desperdiçar

Uma GPU com bastante memória (48 GB a 96 GB) já roda boa parte dos modelos de linguagem quantizados usados em chatbots internos, assistentes de documentos e transcrição. É a escolha para validar um caso de uso antes de investir em escala. A RTX PRO 6000 Server Edition, por exemplo, aceita MIG com até quatro instâncias isoladas, o que permite dividir uma única placa entre equipes.

### 2 GPUs: redundância e separação de cargas

Duas GPUs permitem rodar dois serviços em paralelo (por exemplo, o LLM em uma placa e embeddings ou reconhecimento de voz em outra) ou um modelo maior dividido entre as duas. Também dão uma margem: se uma placa falhar, o serviço continua degradado em vez de parar.

### 4 GPUs: o ponto de equilíbrio

Com quatro placas de 96 GB, são 384 GB de memória de GPU. Isso abre espaço para modelos maiores, fine-tuning com LoRA e dezenas de usuários simultâneos. A NVIDIA projetou a RTX PRO 6000 Max-Q (300 W) justamente para até quatro GPUs em um único sistema, o que torna viável um servidor GPU em torre. Em rack, um 2U como o PowerEdge R760xa aceita quatro GPUs de dois slots.

### 8 GPUs PCIe: escala sem NVLink

Servidores 4U como o Dell PowerEdge XE7745 aceitam 8 GPUs PCIe Gen5 de dois slots com até 600 W cada, ao lado de dois processadores AMD EPYC 9005. É a configuração da categoria NVIDIA RTX PRO Server: ótima para inferência de muitos modelos ao mesmo tempo, renderização, simulação e IA física. O limite é a comunicação entre GPUs, que passa pelo PCIe, e não por NVLink. Explicamos o que essa categoria oferece em [NVIDIA RTX PRO Server: o que é e quando escolher](https://blog.tyar.com.br/nvidia-rtx-pro-server-o-que-e-quando-escolher/).

### 8 GPUs SXM (HGX/DGX): treino e modelos gigantes

Nas plataformas HGX, as 8 GPUs ficam em uma placa-base própria, interligadas por NVLink e NVSwitch. O DGX B200 soma 1.440 GB de HBM3e, 64 TB/s de banda de memória e 14,4 TB/s de banda NVLink agregada, com oito portas de rede de até 400 Gb/s. O preço é o consumo: cerca de 14,3 kW máximos, seis fontes de 3,3 kW e 142,4 kg em 10U. A comparação detalhada está em [GPU PCIe ou SXM no servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

## Exemplos práticos de dimensionamento

| Cenário | Configuração sugerida | Por quê |
|---|---|---|
| Escritório de engenharia testando um assistente interno para 20 pessoas | 1 GPU de 96 GB em torre | Valida o caso de uso com baixo consumo e sem rack |
| Empresa com RAG sobre documentos e transcrição de reuniões | 2 GPUs em rack 2U | Uma placa para o LLM, outra para embeddings e áudio |
| Equipe de dados com fine-tuning mensal e 100+ usuários de chat | 4 GPUs de 96 GB (384 GB) | Memória para modelo maior e lote de usuários |
| Estúdio de renderização + IA generativa | 8 GPUs PCIe em 4U | Muitas tarefas independentes em paralelo |
| Centro de pesquisa treinando modelos próprios | HGX/DGX com 8 GPUs SXM | Treino distribuído depende de NVLink |

Esses cenários são pontos de partida. O cálculo de memória por modelo, contexto e usuários está em [servidor para IA on-premise: como dimensionar a GPU](https://blog.tyar.com.br/servidor-para-ia-on-premise-como-dimensionar-gpu/). Se o projeto começar em uma estação de trabalho antes de ir para o data center, vale montar uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com espaço para crescer até 4 GPUs.

## Energia e refrigeração: o limite que mais aparece

O número de GPUs costuma ser limitado pela sala, não pelo orçamento. Um 4U com 8 GPUs de 600 W tem 4,8 kW só em placas; somando CPUs, memória, discos e ventiladores, o servidor passa disso. Dois desses no mesmo rack já superam o que muitas salas de servidores corporativas foram projetadas para alimentar e resfriar. Um DGX B200 gera cerca de 48.794 BTU/h, com fluxo de ar de 1.550 CFM e temperatura de operação de 10 °C a 35 °C.

Antes de fechar a configuração, confira circuitos (200–240 V), capacidade do nobreak e da climatização. Detalhamos as faixas por rack em [energia e refrigeração para servidor com GPU](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/).

## Erros comuns ao escolher um servidor GPU

- **Comprar pela quantidade de GPUs, não pela memória.** Quatro GPUs de 48 GB não equivalem a duas de 96 GB para um modelo que não cabe em 48 GB sem ser dividido.
- **Colocar GPU de workstation com ventoinha axial em chassi de servidor.** As versões Server Edition e as passivas (como a L40S) foram feitas para o fluxo de ar do rack.
- **Ignorar a rede.** Com várias GPUs servindo usuários ou lendo datasets, 10 GbE vira gargalo. Plataformas de 8 GPUs SXM vêm com NICs de 400 Gb/s por um motivo.
- **Esquecer CPU e RAM.** O processador e a memória do sistema alimentam as GPUs; 8 GPUs pedem plataforma com dois soquetes e muitos canais de memória.
- **Não prever crescimento.** Um chassi 2U com 2 GPUs e espaço para 4 sai mais barato do que trocar de servidor no ano seguinte.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores GPU de 1 a 8 placas com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 18.700 máquinas entregues. Veja as opções em [servidores](https://tyar.com.br/produtos/servidores) e, para projetos de IA, em [infraestrutura para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial).

---

**Fontes:**

- [NVIDIA RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
- [NVIDIA RTX PRO 6000 Blackwell Max-Q Workstation Edition](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000-max-q/)
- [NVIDIA L40S](https://www.nvidia.com/en-eu/data-center/l40s/)
- [NVIDIA DGX B200](https://www.nvidia.com/en-us/data-center/dgx-b200/)
- [NVIDIA DGX B200 User Guide: Introduction](https://docs.nvidia.com/dgx/dgxb200-user-guide/introduction-to-dgxb200.html)
- [Dell PowerEdge XE7745](https://www.dell.com/en-us/shop/ipovw/poweredge-xe7745)
- [StorageReview: Dell PowerEdge R760xa Released](https://www.storagereview.com/news/dell-poweredge-r760xa-released)
