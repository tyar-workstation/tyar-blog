---
title: "Rede para servidor de IA: quantas NICs e Gb/s por GPU"
slug: "rede-para-servidor-de-ia-nics-e-banda-por-gpu"
description: "Quantas NICs e quantos Gb/s por GPU um servidor de IA precisa? Veja as redes de computação, storage e gerência e a regra 2-8-5-200 e 2-8-9-400 da NVIDIA."
date: "2026-12-02"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["rede para servidor de IA", "rede east-west", "rail-optimized", "ConnectX-7", "BlueField-3", "Spectrum-X", "400GbE"]
focus_keyword: "rede para servidor de IA"
link_terms: ["rede para servidor de IA", "Gb/s por GPU", "rede rail-optimized", "rede east-west"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quantos Gb/s de rede cada GPU precisa em um cluster de IA?"
    a: "Nas arquiteturas de referência da NVIDIA, servidores PCIe com 8 GPUs (padrão 2-8-5-200) usam 200 Gb/s por GPU na rede de computação, e servidores HGX com 8 GPUs SXM (padrão 2-8-9-400) usam 400 Gb/s por GPU. No DGX SuperPOD B300, cada GPU tem 2 x 400 GbE."
  - q: "Um único servidor de IA precisa de rede de 400G?"
    a: "Normalmente não para a rede de computação: em um só servidor as GPUs conversam por NVLink ou PCIe. A rede de alta velocidade entre servidores só se torna essencial quando um job de treino ou um modelo é distribuído por mais de um nó. Ainda é preciso rede rápida para storage, usuários e gerência."
  - q: "O que significa 2-8-5-200 na arquitetura da NVIDIA?"
    a: "É a convenção CPU-GPU-NIC-Banda: 2 CPUs, até 8 GPUs, 5 placas de rede e 200 GbE por GPU na rede east-west. Nesse desenho, 4 NICs de 400 GbE atendem a computação e 1 DPU de 2 x 200 GbE atende o tráfego norte-sul."
  - q: "Quais redes um cluster de IA precisa ter?"
    a: "Em geral quatro: a rede de computação (east-west, entre GPUs de nós diferentes), a de storage, a rede in-band (serviços, usuários, agendadores) e a out-of-band, de 1 Gb/s, para BMCs, switches e PDUs."
---

# Rede para servidor de IA: quantas NICs e quantos Gb/s por GPU

A rede de um servidor de IA é dimensionada por GPU, não por servidor. Nas arquiteturas de referência da NVIDIA, servidores PCIe com 8 GPUs usam 200 Gb/s por GPU na rede de computação (4 placas de 400 GbE) e servidores HGX com 8 GPUs SXM usam 400 Gb/s por GPU (8 placas de 400 Gb/s). Se a empresa vai rodar só um servidor, essa rede entre nós pode nem ser necessária; storage, usuários e gerência, sim.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Padrão PCIe 2-8-5-200:** 2 CPUs, 8 GPUs, 5 NICs e 200 GbE por GPU na rede east-west (ex.: RTX PRO 6000 Blackwell Server Edition, H200 NVL).
- **Padrão HGX 2-8-9-400:** 2 CPUs, 8 GPUs SXM, 9 NICs e 400 GbE por GPU (ex.: HGX H100, H200, B200).
- **DGX B200:** 8 ConnectX-7 de até 400 Gb/s mais 2 BlueField-3 dual-port; no SuperPOD B300, cada GPU chega a 2 x 400 GbE.
- **Quatro redes:** computação, storage, in-band e out-of-band (1 Gb/s para BMCs).
- **Um servidor só** dispensa a rede de computação entre nós; o investimento vai para storage e acesso dos usuários.

## Por que a rede de IA é dimensionada por GPU?

Em treino distribuído e em inferência de modelos que não cabem em um só servidor, as GPUs de nós diferentes trocam gradientes e ativações o tempo todo (operações como *allreduce*, via NCCL). Se a rede for o gargalo, GPUs caras ficam ociosas esperando dados. Por isso a NVIDIA descreve seus servidores pela convenção **CPU-GPU-NIC-Banda**: o último número é a banda east-west reservada para cada GPU.

Dentro do mesmo servidor, a conversa entre GPUs passa por NVLink (nas placas SXM) ou PCIe. O DGX B200, por exemplo, tem 14,4 TB/s de banda NVLink agregada, uma ordem de grandeza acima de qualquer rede entre servidores. A diferença entre os dois formatos de GPU está detalhada em [GPU PCIe ou SXM para servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

## Quais são os padrões de referência da NVIDIA?

| Padrão | Tipo de nó | GPUs elegíveis (exemplos) | NICs por nó | Banda east-west por GPU | Escala de referência |
|---|---|---|---|---|---|
| 2-4-3-200 | PCIe, 2U | H100 NVL, L40S | 3 | 200 GbE | 8 a 32 nós |
| 2-8-5-200 | PCIe, 4U | RTX PRO 6000 Blackwell Server Edition, H200 NVL | 5 | 200 GbE | 4 a 32 nós |
| 2-8-9-400 | HGX (SXM) | H100, H200, B200 | 9 | 400 GbE | 4 a 32 nós |
| 2-2-3-400 | Grace (GH200 NVL2) | GH200 | 3 | 400 GbE | 4 a 32 nós |

Fonte: NVIDIA Enterprise Reference Architectures. A NVIDIA recomenda DPUs BlueField para todo o tráfego norte-sul nesses desenhos.

### Como fica o servidor 2-8-5-200 na prática

Na arquitetura de referência RTX PRO AI Factory, cada servidor com 8 RTX PRO 6000 Blackwell Server Edition recebe:

- **4 SuperNICs BlueField-3 B3140H** de 400 GbE (uma porta cada) para a rede de computação: 1,6 Tb/s por nó, ou 200 Gb/s por GPU.
- **1 DPU BlueField-3 B3220** com 2 portas de 200 GbE, ligadas a dois switches diferentes, para o tráfego norte-sul (storage, gerência in-band e usuários).
- **Portas de 1 Gb/s** para gerência out-of-band (BMC do servidor, das DPUs e das SuperNICs).

Os switches de referência são os Spectrum-X SN5610 de 400 GbE para computação e norte-sul, e os SN2201 (48 portas de 1 Gb mais 4 de 100 GbE) para a gerência.

### E o servidor HGX ou DGX?

O DGX B200 traz 4 portas OSFP que atendem 8 ConnectX-7 single-port de até 400 Gb/s (uma por GPU), 2 BlueField-3 dual-port QSFP112 de até 400 Gb/s, mais uma NIC onboard de 10 Gb/s, uma NIC de 100 Gb/s dual-port e o BMC. Na geração seguinte, o DGX SuperPOD B300 usa ConnectX-8 e dá a cada GPU **2 x 400 GbE**, em dois planos de rede independentes.

## Quais redes um cluster de IA precisa?

O DGX SuperPOD organiza a infraestrutura em quatro redes. Em clusters menores, algumas compartilham o mesmo hardware, separadas por VLAN ou VXLAN, mas as funções continuam as mesmas:

| Rede | Para que serve | Referência de banda |
|---|---|---|
| Computação (east-west) | Comunicação GPU-GPU entre nós (NCCL, RDMA) | 200 a 400 GbE por GPU (até 2 x 400 GbE no B300) |
| Storage | Leitura de datasets, checkpoints, modelos | SuperPOD: acima de 40 GB/s por nó; RTX PRO AI Factory: mínimo de 12,5 Gb/s por GPU |
| In-band | Usuários, Slurm/Kubernetes, NFS, saída para a rede corporativa | 2 x 200 GbE por nó no 2-8-5-200; mínimo de 25 Gb/s por GPU para o cliente |
| Out-of-band | BMC, IPMI, switches, PDUs | 1 Gb/s por porta |

O storage merece atenção própria: o volume de dados e o padrão de leitura do treino definem se basta NFS ou se é preciso um sistema paralelo. Veja como dimensionar em [storage para IA](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).

## O que é rede rail-optimized?

Em um servidor com 8 GPUs e 8 NICs, a NIC da GPU 0 de todos os servidores vai para o mesmo switch (o "trilho" 0), a da GPU 1 para o trilho 1, e assim por diante. Assim, o tráfego entre GPUs de mesma posição em nós diferentes fica a um salto de distância. No SuperPOD B300, a NVIDIA descreve que o tráfego de cada trilho fica sempre a um salto dos outros 64 nós da unidade; só o tráfego entre trilhos passa pela camada spine.

A topologia rail-optimized faz diferença a partir de algumas dezenas de nós. Na referência RTX PRO AI Factory, um cluster de 16 nós (128 GPUs) usa só 2 switches leaf, com a rede norte-sul consolidada na rede de computação.

Quanto à tecnologia, InfiniBand e Ethernet com RoCE entregam a mesma banda por porta; a escolha passa por latência, controle de congestionamento e operação, como explicamos em [InfiniBand ou Ethernet para cluster HPC e IA](https://blog.tyar.com.br/infiniband-ou-ethernet-para-cluster-hpc-e-ia/).

## Exemplos de dimensionamento

**1 servidor com 4 GPUs para inferência e RAG.** Cada modelo roda inteiro dentro do servidor, então não há rede de computação entre nós. Uma ou duas portas de 25 a 100 GbE para usuários e storage e a porta do BMC atendem. Esse é o perfil de um [chatbot interno com IA](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/) em empresa média.

**4 servidores 2-8-5-200 (32 GPUs) para fine-tuning e treino distribuído.** Conta da referência NVIDIA para essa unidade: 16 conexões de 400 GbE (6,4 Tb/s agregados) para computação, 8 conexões de 200 GbE (1,6 Tb/s) para norte-sul e 24 portas de 1 Gb/s para gerência.

**Servidores HGX 8 GPUs em cluster.** São 8 portas de 400 Gb/s por nó só na rede de computação. Com 4 nós, são 32 portas de 400 Gb/s, mais storage e gerência. Nesse porte, a rede passa a ser uma fatia relevante do projeto e do consumo elétrico; a parte de energia está em [energia e refrigeração para servidor com GPU](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/).

Na hora de definir a configuração de uma máquina de desenvolvimento que vai consumir esse cluster, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com 25 ou 100 GbE para o storage costuma ser o ponto de entrada da equipe.

## Erros comuns

1. **Comprar 400G para um servidor isolado.** Sem um segundo nó, a banda east-west não tem com quem conversar.
2. **Esquecer a rede de storage.** GPUs rápidas com NFS em 10 GbE passam o treino esperando dados.
3. **Misturar NICs por GPU de forma desigual.** No padrão 2-8-9-400, cada GPU tem a sua NIC; compartilhar uma NIC entre várias GPUs reduz a banda por GPU e muda o comportamento do NCCL.
4. **Ignorar a gerência out-of-band.** Sem BMC acessível, uma GPU travada vira visita presencial ao CPD.
5. **Não planejar a expansão.** Dimensione switches e portas já pensando no número de nós em 3 a 5 anos.

## Como escolher em 4 perguntas

1. **O modelo ou o job roda em mais de um servidor?** Não → foque em storage e acesso; sim → planeje rede de computação dedicada.
2. **As GPUs são PCIe ou SXM?** PCIe → referência de 200 GbE por GPU; SXM/HGX → 400 GbE por GPU.
3. **Quantos nós em 3 anos?** Até 4 nós, uma rede convergida resolve; acima disso, avalie rail-optimized e spine-leaf.
4. **A equipe já opera rede Ethernet sem perda?** Isso pesa na escolha entre RoCE e InfiniBand.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores com GPU e clusters para IA, incluindo a definição de placas de rede, switches e redes de storage e gerência conforme a carga real do cliente. São mais de 25 anos de experiência e mais de 3.600 projetos, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. Conheça os [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e as soluções de [cluster de GPU](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [NVIDIA Enterprise Reference Architectures: Key building blocks](https://docs.nvidia.com/enterprise-reference-architectures/white-paper/latest/key-building-blocks.html)
- [NVIDIA RTX PRO AI Factory: Networking Logical Architecture](https://docs.nvidia.com/enterprise-reference-architectures/rtx-pro-ai-factory/latest/network-logical-architecture.html)
- [NVIDIA DGX B200: especificações](https://www.nvidia.com/en-gb/data-center/dgx-b200/)
- [NVIDIA DGX SuperPOD B300: Network Fabrics](https://docs.nvidia.com/dgx-superpod/reference-architecture/scalable-infrastructure-b300/latest/network-fabrics.html)
