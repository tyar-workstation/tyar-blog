---
title: "IA para simulação de engenharia: hardware para surrogate"
slug: "ia-para-simulacao-de-engenharia-hardware-modelo-substituto"
description: "Hardware para IA em simulação CAE: GPU, VRAM, storage e CPU para treinar modelos substitutos (surrogate) com PhysicsNeMo, DoMINO e Ansys SimAI."
date: "2026-12-24"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["IA para simulação de engenharia", "modelo substituto", "surrogate model", "NVIDIA PhysicsNeMo", "DoMINO", "Ansys SimAI", "CFD com IA"]
focus_keyword: "IA para simulação de engenharia"
link_terms: ["modelo substituto de CFD", "surrogate model", "PhysicsNeMo", "IA para CAE"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é um modelo substituto (surrogate) em simulação de engenharia?"
    a: "É um modelo de IA treinado com resultados de simulações já feitas (CFD, estrutural) que prevê o resultado de uma geometria nova em segundos ou minutos, sem rodar o solver completo. Ele complementa o solver: a simulação tradicional continua sendo usada para gerar dados e validar os casos finais."
  - q: "Quantas simulações são necessárias para treinar um modelo substituto?"
    a: "Depende do problema. A Ansys informa que o SimAI normalmente precisa de 30 a 100 resultados de simulação para um modelo com precisão suficiente. Datasets de pesquisa como o DrivAerML usam 500 variações de geometria."
  - q: "Qual GPU usar para inferência de um modelo como o DoMINO?"
    a: "A NIM DoMINO-Automotive-Aero da NVIDIA lista como configurações otimizadas H100 80 GB, A100 40/80 GB, L40S 48 GB e RTX PRO 6000 Blackwell 96 GB, com mínimo de 40 GB de memória de GPU e 64 GB de disco. GPUs menores exigem reduzir o tamanho da nuvem de pontos."
  - q: "Treinar um modelo substituto de CFD exige cluster de GPUs?"
    a: "Não necessariamente. A NVIDIA relata que o treino do DoMINO no DrivAerML levava alguns dias em um nó com GPUs H100 e caiu para pouco mais de 4 horas com oito H100. Problemas menores, com malhas e datasets menores, cabem em uma workstation com GPU de 48 a 96 GB."
---

# IA para simulação de engenharia: hardware para modelos substitutos

IA para simulação de engenharia significa treinar um modelo substituto (surrogate) com resultados de CFD ou de análise estrutural já calculados, para prever novas geometrias em segundos ou minutos. O hardware se divide em três partes: CPUs para gerar e pré-processar as simulações, GPUs com bastante memória (40 GB ou mais) para treinar e rodar o modelo, e storage com capacidade na casa de dezenas de TB para os resultados.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O modelo substituto não elimina o solver: as simulações tradicionais geram os dados de treino e validam os casos finais.
- A Ansys indica de 30 a 100 simulações para treinar um modelo no SimAI; o dataset de pesquisa DrivAerML tem 500 casos e 31,2 TB.
- Para inferência, a NIM DoMINO da NVIDIA pede no mínimo 40 GB de memória de GPU; H100, A100, L40S e RTX PRO 6000 Blackwell são as configurações otimizadas.
- O treino do DoMINO no DrivAerML caiu de cerca de 5 dias para pouco mais de 4 horas com oito H100.
- O gargalo costuma ser a memória da GPU (pontos da malha amostrados) e o storage, não o poder de cálculo bruto.

## O que é um modelo substituto em CAE?

Um modelo substituto aprende a relação entre geometria e condições de contorno e o campo de resultado (pressão, velocidade, tensão). Em vez de rodar horas de CFD para cada variação de projeto, o engenheiro envia a geometria (por exemplo, um STL) e recebe uma previsão em segundos ou minutos. A NVIDIA descreve esses modelos como complemento aos solvers, não como substitutos completos: eles aceleram a exploração de projeto, e o solver continua validando os candidatos finais.

As duas plataformas mais citadas hoje são:

| Plataforma | O que é | Implantação |
|---|---|---|
| NVIDIA PhysicsNeMo | Framework open source (Apache 2.0, sobre PyTorch) para treinar modelos de física: PINNs, neural operators, GNNs e modelos de difusão | Roda onde houver GPU NVIDIA: workstation, servidor ou cluster |
| DoMINO-Automotive-Aero NIM | Modelo pré-treinado de aerodinâmica externa automotiva servido como microsserviço NIM | Contêiner on-premise em GPU com 40 GB ou mais |
| Ansys SimAI | Plataforma que treina o modelo a partir de resultados de simulação Ansys ou de terceiros | Desktop (SimAI Pro, em GPUs de workstation), SaaS ou hospedado pelo cliente (SimAI Premium, em Kubernetes) |

Se a empresa vai servir modelos prontos como contêiner, vale entender antes [o que é NVIDIA NIM on-premise e seus requisitos](https://blog.tyar.com.br/nvidia-nim-on-premise-o-que-e-requisitos/).

## Quanta GPU é preciso para treinar?

A referência pública mais detalhada é o exemplo DoMINO no PhysicsNeMo, treinado no dataset DrivAerML (500 variações do carro DrivAer, malhas de cerca de 160 milhões de células por caso). A documentação da NVIDIA informa:

- Treino de "alguns dias" em um nó com GPUs H100 na configuração original.
- Após otimizações de várias versões, o tempo total caiu de cerca de 5 dias para pouco mais de 4 horas com oito H100.
- Se o treino estourar a memória da GPU, a orientação é reduzir o número de pontos amostrados no volume e na superfície.
- Para malhas muito grandes, o PhysicsNeMo oferece paralelismo de domínio (ShardTensor sobre DTensor/FSDP do PyTorch), que divide os pontos ou a grade latente entre GPUs.

Ou seja: a memória da GPU define quantos pontos da malha cabem em cada passo de treino, e mais GPUs encurtam o tempo de cada rodada de treino. É a mesma lógica explicada em [como escolher GPU para treinar IA pela VRAM](https://blog.tyar.com.br/melhor-gpu-para-treinar-ia-como-escolher-pela-vram/), aplicada a nuvens de pontos em vez de tokens.

## E para inferência?

A NIM DoMINO-Automotive-Aero 2.1.0 publica a matriz de suporte:

| GPU | Memória | Status na NVIDIA |
|---|---|---|
| H100 | 80 GB | Otimizada |
| A100 | 40 e 80 GB | Otimizada |
| L40S | 48 GB | Otimizada |
| RTX PRO 6000 Blackwell | 96 GB | Otimizada |
| Outras com compute capability 7.5+ | mínimo 40 GB | Não otimizada; GPUs menores exigem reduzir a nuvem de pontos |

Os demais pré-requisitos são 64 GB de disco para contêiner e modelo, driver NVIDIA 560 ou superior (ou branches de data center suportadas), Docker 23.0.1+ e NVIDIA Container Toolkit 1.13.5+, apenas em x86. Na prática, uma única GPU de 48 a 96 GB atende a inferência de um modelo desse porte para uma equipe de engenharia.

## Storage: o custo escondido

Os dados de treino de um modelo substituto são os resultados completos das simulações, e eles são grandes. O DrivAerML ocupa 31,2 TB na versão publicada no Hugging Face. A Ansys cita, no SimAI 2026 R1, treinos com datasets acima de 15 TB.

Além da capacidade, há o throughput: a documentação do DoMINO observa que, por padrão, o modelo lê cerca de 100 vezes mais dados do que precisa para a amostragem, e por isso usa pré-processamento (conversão de VTK/STL para Zarr ou NumPy) e embaralhamento prévio. O pré-processamento é paralelizado em CPU e leva algumas horas no DrivAerML. Para dimensionar esse volume, use os critérios de [storage para IA: throughput, checkpoints e NVMe local](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).

## Quem gera os dados de treino?

O solver tradicional. No DrivAerML, cada simulação levou cerca de 40 horas em 1.536 núcleos (CPUs AMD Milan) usando OpenFOAM com abordagem híbrida RANS-LES. Mesmo com 30 a 100 casos, como sugere a Ansys, a geração do dataset é a etapa mais cara do projeto, e é feita no cluster de CPU ou de GPU que a empresa já usa para CFD.

Os solvers em GPU também mudaram essa conta. A Ansys relata que a Volvo Cars reduziu o tempo total de uma análise de CFD de 24 horas em 2.016 núcleos de CPU para 6,5 horas (5,5 h de solução em 8 GPUs NVIDIA Blackwell mais 1 h de malha em CPU). Se o cluster de simulação ainda é só CPU, o artigo sobre [cluster HPC para CFD com Ansys Fluent](https://blog.tyar.com.br/cluster-hpc-para-cfd-como-dimensionar-ansys-fluent/) ajuda a planejar a ampliação.

## Exemplos de dimensionamento

| Cenário | Treino | Inferência | Storage |
|---|---|---|---|
| Componente (válvula, trocador, suporte), 30 a 100 casos com malhas pequenas | Workstation com 1 GPU de 48 a 96 GB | Mesma workstation | 2 a 10 TB NVMe + NAS para os resultados brutos |
| Aerodinâmica de produto, centenas de casos com malhas de 100M+ células | Servidor com 4 a 8 GPUs de 80 GB+ e NVLink | 1 GPU de 48 a 96 GB por equipe | Dezenas de TB em storage compartilhado de alto throughput |
| Várias equipes treinando e servindo modelos | Cluster de GPU com agendador (Slurm ou Kubernetes) | GPUs dedicadas para NIM/serviços | Storage paralelo ou all-flash com camada de capacidade |

Os números de memória e de casos vêm das referências acima; a quantidade exata de GPUs depende do tamanho da malha amostrada e do prazo desejado para cada rodada de treino. Para começar em escala de componente, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 96 GB e NVMe local costuma ser o ponto de entrada mais econômico.

## Erros comuns

- **Comprar GPU sem olhar a memória.** Abaixo de 40 GB, a NIM DoMINO deixa de ser suportada sem ajustes, e o treino exige amostrar menos pontos, o que pode reduzir a precisão.
- **Esquecer o storage.** Dezenas de TB de resultados brutos não cabem no SSD da workstation; planeje NAS ou storage compartilhado desde o início.
- **Tratar o modelo substituto como solver.** Ele só é confiável dentro da faixa de geometrias e condições do treino; a NVIDIA, por exemplo, indica velocidades de entrada entre 20 e 60 m/s para a precisão ideal da NIM.
- **Ignorar a geração de dados.** Sem capacidade de simulação para produzir os 30 a 100+ casos, o projeto de IA não sai do papel.
- **Usar ARM sem checar.** A NIM DoMINO 2.1.0 ainda não suporta ARM.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega workstations, servidores com GPU, storage e clusters para engenharia e IA, com consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos. Veja as soluções de [infraestrutura para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [cluster para simulação e IA](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [NVIDIA PhysicsNeMo](https://developer.nvidia.com/physicsnemo)
- [DoMINO – PhysicsNeMo 26.05 (NVIDIA Docs)](https://docs.nvidia.com/physicsnemo/26.05/physicsnemo/examples/cfd/external_aerodynamics/domino/README.html)
- [DoMINO-Automotive-Aero NIM 2.1.0 – Overview](https://docs.nvidia.com/nim/physicsnemo/domino-automotive-aero/2.1.0/overview.html)
- [DoMINO-Automotive-Aero NIM 2.1.0 – Support Matrix](https://docs.nvidia.com/nim/physicsnemo/domino-automotive-aero/2.1.0/support-matrix.html)
- [DoMINO-Automotive-Aero NIM 2.1.0 – Prerequisites](https://docs.nvidia.com/nim/physicsnemo/domino-automotive-aero/2.1.0/prerequisites.html)
- [How to Run AI-Powered CAE Simulations (NVIDIA Technical Blog)](https://developer.nvidia.com/blog/how-to-run-ai-powered-cae-simulations/)
- [Ansys SimAI](https://www.ansys.com/products/ai/simai)
- [Ansys enters European fast lane with NVIDIA Industrial AI Cloud](https://www.ansys.com/blog/ansys-enters-european-fast-lane-nvidia-industrial-ai-cloud)
- [DrivAerML no Hugging Face](https://huggingface.co/datasets/neashton/drivaerml)
- [DrivAerML: High-Fidelity CFD Dataset for Road-Car External Aerodynamics (arXiv)](https://arxiv.org/abs/2408.11969)
