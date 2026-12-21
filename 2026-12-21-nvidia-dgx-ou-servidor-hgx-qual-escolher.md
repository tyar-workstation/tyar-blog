---
title: "NVIDIA DGX ou servidor HGX: qual escolher para IA na empresa?"
slug: "nvidia-dgx-ou-servidor-hgx-qual-escolher"
description: "DGX B300 ou servidor HGX B300 de outro fabricante? Compare GPU, CPU, rede, energia, software e suporte para escolher o servidor de IA certo na empresa."
date: "2026-12-21"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["NVIDIA DGX", "HGX B300", "DGX B300", "DGX B200", "servidor de IA", "NVIDIA-Certified Systems", "Mission Control"]
focus_keyword: "NVIDIA DGX ou HGX"
link_terms: ["DGX ou HGX", "DGX B300", "servidor HGX B300"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual a diferença entre NVIDIA DGX e HGX?"
    a: "HGX é a placa base da NVIDIA com 8 GPUs SXM interligadas por NVLink, usada por vários fabricantes de servidores. DGX é o servidor completo da própria NVIDIA, construído sobre essa mesma base, com CPU, rede, armazenamento, sistema operacional DGX OS e suporte NVIDIA."
  - q: "O DGX B300 é mais rápido que um servidor HGX B300?"
    a: "Não em GPU. Os dois usam 8 GPUs Blackwell Ultra com 288 GB de HBM3e cada e 14,4 TB/s de NVLink total, com os mesmos 144 PFLOPS FP4 esparsos. As diferenças ficam em CPU, memória, formato, energia, software e suporte."
  - q: "Quanta energia consome um servidor DGX B300 ou HGX B300?"
    a: "O guia do DGX B300 indica 14,5 kW de consumo e 15 kW de máximo. A Supermicro informa 15 kW por nó HGX B300 refrigerado a ar e 60 kW por rack com 4 nós."
  - q: "Servidor HGX de outro fabricante roda NVIDIA AI Enterprise?"
    a: "Sim, desde que seja um NVIDIA-Certified System. Segundo a NVIDIA, o AI Enterprise é suportado em sistemas certificados em bare metal, virtualizados e na nuvem."
---

# NVIDIA DGX ou servidor HGX: qual escolher para IA na empresa?

Para a maioria das empresas que vão comprar de um a quatro servidores de 8 GPUs, um servidor HGX certificado entrega o mesmo desempenho de GPU que um DGX, com mais liberdade de configuração de CPU, memória, rede e suporte local. O DGX faz mais sentido quando a empresa quer a pilha completa da NVIDIA (DGX OS, Mission Control, arquitetura de referência SuperPOD) e suporte direto do fabricante das GPUs, principalmente em clusters grandes.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **HGX** é a placa base com 8 GPUs SXM e NVLink; **DGX** é o servidor pronto da NVIDIA construído sobre ela.
- Na geração Blackwell Ultra, DGX B300 e HGX B300 têm as **mesmas GPUs**: 8 × 288 GB de HBM3e e 14,4 TB/s de NVLink total.
- O DGX tem configuração fixa (2× Xeon 6776P, 10U, ~14,5 kW). Num servidor HGX dá para escolher o processador, a quantidade de RAM, as NICs e o formato (por exemplo, 8U ou 9U a ar).
- Ambos exigem planejamento de energia na faixa de **15 kW por servidor** e refrigeração dimensionada para isso.
- O critério real de decisão é **software, suporte e escala**, não velocidade de GPU.

## O que é HGX e o que é DGX?

A NVIDIA descreve o HGX como uma plataforma "disponível em uma única placa base com oito GPUs NVIDIA Rubin, Blackwell ou Blackwell Ultra SXM". Essa placa é integrada por fabricantes de servidores em chassis próprios, como Supermicro e ASUS, entre outros. Se o formato SXM ainda não estiver claro, veja a comparação [GPU PCIe ou SXM em servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

O DGX é o servidor da própria NVIDIA. Ele usa a mesma base HGX e vem com processadores, memória, rede, armazenamento, sistema operacional (DGX OS) e software de gestão definidos pela NVIDIA, além de suporte do próprio fabricante.

Na prática: **todo DGX é um HGX por dentro, mas nem todo servidor HGX é um DGX.**

## DGX B300 × HGX B300: comparação lado a lado

| Item | NVIDIA DGX B300 | Servidor HGX B300 (ex.: Supermicro SYS-822GS-NB3RT) |
|---|---|---|
| GPUs | 8× B300 Blackwell Ultra, 288 GB cada | 8× B300 Blackwell Ultra, 288 GB cada (1.100 W TDP) |
| Memória de GPU total | 2,3 TB HBM3e | até 2,3 TB HBM3e |
| FP4 (esparso / denso) | 144 / 108 PFLOPS | igual (mesma base HGX B300) |
| NVLink total | 14,4 TB/s | 14,4 TB/s |
| CPU | 2× Intel Xeon 6776P | 2× Intel Xeon 6767P, 64 núcleos (configuração de referência) |
| RAM do sistema | 2 TB (até 4 TB) | 24× 64 GB DDR5-6400 (1,5 TB) na configuração de referência |
| Rede de cluster | 8× ConnectX-8, até 800 Gb/s | 8× ConnectX-8 SuperNIC, até 800 Gb/s |
| Rede de storage/gestão | 2× BlueField-3 dual-port, 400 Gb/s | 1× BlueField-3 (B3240) |
| Armazenamento local | 8× 3,84 TB NVMe E1.S + 2× 1,92 TB M.2 | 8 baias E1.S NVMe + 2 slots M.2 |
| Formato | 10U | 8U (refrigerado a ar) |
| Energia | 14,5 kW (máx. 15 kW), 12 fontes de 3,2 kW N+N | 15 kW por nó; 60 kW por rack com 4 nós |
| Software | DGX OS 7 (Ubuntu 24.04), Mission Control com Run:ai, NVIDIA AI Enterprise | Sistema operacional à escolha; AI Enterprise suportado em sistemas certificados |
| Suporte | 3 anos business-standard de hardware e software (NVIDIA) | Do fabricante/integrador, nos termos contratados |

A página de produto da NVIDIA arredonda a memória do DGX B300 para 2,1 TB. O guia do usuário detalha 8 × 288 GB, o que dá cerca de 2,3 TB. Os números de GPU coincidem porque a placa é a mesma. Para comparar B300 com B200 e H200, leia [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).

### E na geração anterior (B200)?

O DGX B200 segue a mesma lógica: 8 GPUs Blackwell com 1.440 GB totais e 64 TB/s de banda HBM3e, 2× Xeon Platinum 8570 (112 núcleos), 2 TB de RAM configuráveis até 4 TB, 8× ConnectX-7 a 400 Gb/s, 10U e cerca de 14,3 kW. No HGX B200, a banda de rede da plataforma é de 0,8 TB/s, contra 1,6 TB/s no HGX B300.

## Quando o DGX faz mais sentido?

- **Cluster grande ou arquitetura SuperPOD.** Quem vai montar dezenas de nós ganha com a arquitetura de referência fechada, o Mission Control (orquestração e operação com Run:ai) e um único fornecedor responsável pela pilha inteira.
- **Equipe pequena de infraestrutura.** O DGX OS e a pilha de software validada reduzem a quantidade de decisões de driver, firmware e orquestração.
- **Exigência de suporte direto da NVIDIA** em contratos, editais ou políticas internas.
- **Datacenter com barramento de 54 VDC.** O DGX B300 tem versão com busbar (123 kg, contra 168 kg na versão com fontes), mas as power shelves não vêm incluídas e precisam ser previstas no projeto.

## Quando um servidor HGX certificado faz mais sentido?

- **De 1 a 4 servidores**, que é o caso da maioria das empresas brasileiras que levam IA para dentro de casa.
- **Configuração sob medida.** Dá para escolher CPU, quantidade de RAM (que pesa em RAG, pré-processamento e offload de KV cache), NICs e storage local de acordo com a carga.
- **Padronização com o parque existente.** Mesma ferramenta de gestão (BMC), mesmo contrato de garantia e mesmo fornecedor dos demais servidores.
- **Suporte local e prazo de atendimento.** O contrato com o integrador define SLA de peça e técnico no Brasil.

Para continuar no ecossistema de software NVIDIA, procure servidores da lista de **NVIDIA-Certified Systems**. Segundo a NVIDIA, o AI Enterprise é suportado nesses sistemas em bare metal, virtualizados e na nuvem. A certificação valida a plataforma, as GPUs e as placas de rede em configurações de referência como "2-8-9-800": 2 CPUs, 8 GPUs, 9 NICs e 800 Gb/s. Quando o AI Enterprise é necessário e como ele é licenciado está explicado em [NVIDIA AI Enterprise: licença e quando precisa](https://blog.tyar.com.br/nvidia-ai-enterprise-licenca-preco-quando-precisa/).

## Energia e refrigeração: o ponto que costuma travar o projeto

Tanto o DGX quanto o HGX B300 pedem 15 kW por servidor. O DGX B300 dissipa até cerca de 49.500 BTU/h, com fluxo de ar de 1.500 CFM na versão com fontes, e opera com ar de entrada entre 10 °C e 35 °C. A Supermicro calcula 60 kW por rack com 4 nós a ar.

Na prática, isso significa:

- Um rack corporativo típico, projetado para cargas bem menores, dificilmente comporta mais de um ou dois desses servidores sem reforço elétrico e de climatização.
- As 12 fontes do DGX B300 trabalham em redundância N+N com entrada de 200–240 V. O sistema só inicializa com pelo menos três fontes ativas.
- No-break, PDU e circuito precisam ser dimensionados antes da compra, não depois da entrega.

Detalhes de cálculo estão em [servidor com GPU: energia e refrigeração por rack](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/).

## Exemplos práticos de dimensionamento

| Cenário | Recomendação | Por quê |
|---|---|---|
| Empresa média, 1 servidor para LLM interno + RAG | HGX B300 ou B200 certificado, com RAM reforçada | Mesmo desempenho de GPU, configuração ajustada e suporte local |
| Centro de pesquisa, 2–4 nós para fine-tuning | HGX certificado + Slurm ou Kubernetes | Flexibilidade de CPU, rede e storage; integração com cluster existente |
| Fábrica de IA com dezenas de nós | DGX em arquitetura SuperPOD | Arquitetura de referência e operação centralizada com Mission Control |
| Inferência com modelos que cabem em 96 GB | Nem DGX nem HGX: servidor PCIe com RTX PRO 6000 | Custo e energia bem menores para o mesmo serviço |

O último caso é frequente. Antes de partir para 8 GPUs SXM, confirme se o modelo e a concorrência exigem NVLink de 1,8 TB/s por GPU. Para dimensionar a partir do modelo e do número de usuários, comece pelo [servidor para IA on-premise: como dimensionar a GPU](https://blog.tyar.com.br/servidor-para-ia-on-premise-como-dimensionar-gpu/). Se a carga for de desenvolvimento ou prototipagem, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) pode resolver antes do servidor.

## Erros comuns

1. **Achar que o DGX é "mais rápido".** Com a mesma placa HGX, o desempenho de GPU é o mesmo. A diferença está no restante do sistema e no software.
2. **Comprar um servidor HGX não certificado** e descobrir depois que o suporte do AI Enterprise ou da pilha NVIDIA não cobre a configuração.
3. **Subdimensionar a RAM do host.** O DGX B300 vem com 2 TB. Uma configuração HGX econômica com pouca memória pode limitar o pré-processamento e o offload.
4. **Ignorar a rede de cluster.** Oito portas de 800 Gb/s só rendem com switches compatíveis. Em servidor único, essas portas podem ficar ociosas.
5. **Não planejar o rack.** 10U, 168 kg e 15 kW por servidor exigem piso, trilho, energia e ar adequados.
6. **Não prever teste de aceitação.** Exija um burn-in das 8 GPUs na entrega, seja DGX ou HGX.

Para transformar esses critérios em especificação de compra, use o roteiro de [termo de referência para servidor de IA](https://blog.tyar.com.br/termo-de-referencia-servidor-de-ia-como-especificar/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores de IA com GPUs NVIDIA para empresas de todos os portes. São mais de 25 anos de experiência, mais de 3.600 projetos e marcas homologadas. Avaliamos com você se o caso pede DGX, servidor HGX certificado ou uma configuração PCIe mais enxuta, e dimensionamos energia, rede e storage junto com o servidor. Veja as soluções de [infraestrutura para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA DGX B300 (página do produto)](https://www.nvidia.com/en-eu/data-center/dgx-b300/)
- [NVIDIA DGX B300 User Guide: Introduction](https://docs.nvidia.com/dgx/dgxb300-user-guide/introduction-to-dgxb300.html)
- [NVIDIA DGX B200 (página do produto)](https://www.nvidia.com/en-us/data-center/dgx-b200/)
- [NVIDIA HGX Platform](https://www.nvidia.com/en-us/data-center/hgx/)
- [Supermicro: NVIDIA AI Factories HGX B300 (datasheet)](https://www.supermicro.com/datasheet/Datasheet_Supermicro_NVIDIA_AI_Factories_HGX_B300.pdf)
- [ASUS: What is NVIDIA HGX B300?](https://servers.asus.com/glossary/52)
- [NVIDIA-Certified Systems](https://docs.nvidia.com/certification-technology/certified-systems/nvidia-certified-systems)
