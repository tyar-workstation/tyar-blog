---
title: "GPU para VDI: NVIDIA A16, L4 ou RTX PRO, qual escolher?"
slug: "gpu-para-vdi-nvidia-a16-l4-ou-rtx-pro"
description: "A16, L4 ou RTX PRO 6000 Blackwell para VDI: usuários por placa, perfis de vGPU, licenças vPC, vApps e RTX vWS e hipervisores suportados pela NVIDIA."
date: "2026-12-04"
author: "Equipe Tyar"
category: "Servidores"
tags: ["GPU para VDI", "NVIDIA vGPU", "NVIDIA A16", "NVIDIA L4", "RTX PRO 6000 Blackwell Server Edition", "RTX Virtual Workstation", "desktop virtual"]
focus_keyword: "gpu para vdi"
link_terms: ["GPU para VDI", "NVIDIA vGPU", "NVIDIA A16", "estação de trabalho virtual"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/servidores"
faq:
  - q: "Qual a melhor GPU para VDI de usuários de escritório?"
    a: "Para desktops virtuais de Office, navegador e videoconferência, a NVIDIA A16 é a placa pensada para densidade: tem 4 GPUs de 16 GB em uma só placa e atende até 64 usuários simultâneos com a licença NVIDIA Virtual PC."
  - q: "Quantos usuários cabem em uma NVIDIA A16?"
    a: "Até 64 usuários simultâneos por placa, segundo a NVIDIA, usando perfis de vGPU de 1 GB (4 GPUs de 16 GB). Com perfis de 2 GB, a conta cai para 32 usuários por placa."
  - q: "Preciso de licença para usar vGPU em VDI?"
    a: "Sim. Além da GPU, cada usuário simultâneo precisa de uma licença NVIDIA vApps, vPC ou RTX Virtual Workstation, vendidas por usuário concorrente (CCU) em assinatura anual ou perpétua com suporte (SUMS) de cinco anos."
  - q: "Qual GPU usar para VDI com AutoCAD, Revit ou SolidWorks?"
    a: "Para estações virtuais de CAD e 3D, a licença é a RTX Virtual Workstation. A NVIDIA recomenda a RTX PRO 4500 Blackwell Server Edition para vWS de entrada com foco em densidade e a RTX PRO 6000 Blackwell Server Edition para vWS de alto desempenho."
  - q: "O Proxmox VE suporta NVIDIA vGPU?"
    a: "Sim. Desde a versão 18 do software NVIDIA vGPU, o Proxmox VE é um hipervisor suportado, ao lado de VMware vSphere, Nutanix AHV, XenServer, Red Hat e Ubuntu com KVM e Microsoft Azure Local."
---

# GPU para VDI: NVIDIA A16, L4 ou RTX PRO, qual escolher?

A GPU para VDI certa depende de quem vai usar o desktop virtual. Para muitos usuários de escritório, a NVIDIA A16 entrega a maior densidade (até 64 usuários por placa). Para cargas mistas em servidores compactos, a L4 de 72 W é a opção eficiente. Para estações de trabalho virtuais de CAD, 3D e IA, a linha RTX PRO Blackwell Server Edition é a indicada pela própria NVIDIA.

## Resumo rápido

- **A16 (4 × 16 GB, 250 W):** feita para densidade de desktops virtuais; até 64 usuários simultâneos por placa com NVIDIA Virtual PC.
- **L4 (24 GB, 72 W):** placa de slot único e perfil baixo, boa para servidores 1U/2U que misturam VDI, vídeo e inferência leve.
- **RTX PRO 6000 Blackwell Server Edition (96 GB):** recomendada pela NVIDIA para RTX Virtual Workstation de alto desempenho; aceita MIG com até 4 instâncias.
- **Licença à parte:** vApps, vPC ou RTX vWS, por usuário simultâneo (CCU). Sem ela, a vGPU não funciona em produção.
- **Hipervisor:** VMware vSphere, Nutanix AHV, XenServer, KVM (Red Hat/Ubuntu), Azure Local e, desde a vGPU 18, Proxmox VE.

## Por que colocar GPU em um ambiente de VDI?

Sem GPU, todo o trabalho gráfico de um desktop virtual (navegador, vídeo, videoconferência, Office com aceleração) recai sobre a CPU do servidor. Isso derruba a densidade de usuários por host e deixa a experiência lenta. Com NVIDIA vGPU, uma GPU física é dividida em várias GPUs virtuais, cada uma entregue a uma VM com uma fatia fixa de memória de vídeo (o "perfil").

A escolha da placa não é só uma questão de desempenho. Ela define quantos usuários cabem em cada servidor, qual licença NVIDIA você precisa e até o formato do servidor, já que uma placa de 250 W FHFL e outra de 72 W de perfil baixo exigem chassis diferentes. Se você ainda está dimensionando CPU, RAM e storage do host, vale começar pelo guia de [servidor para virtualização com Proxmox](https://blog.tyar.com.br/servidor-para-virtualizacao-proxmox-como-dimensionar/), que vale para qualquer hipervisor no raciocínio de consolidação.

## A16, L4 e RTX PRO 6000: comparação técnica

| Especificação | NVIDIA A16 | NVIDIA L4 | RTX PRO 6000 Blackwell Server Edition |
|---|---|---|---|
| GPUs por placa | 4 | 1 | 1 |
| Memória | 4 × 16 GB GDDR6 (64 GB) | 24 GB | 96 GB GDDR7 |
| Banda de memória | 4 × 200 GB/s | 300 GB/s | 1.597 GB/s |
| Consumo máximo | 250 W | 72 W | até 600 W (configurável) |
| Formato | FHFL, dois slots, passiva | perfil baixo, um slot | FHFL dois slots (ar) |
| PCIe | Gen4 x16 | Gen4 x16 | Gen5 |
| Encoders / decoders | 4 NVENC / 8 NVDEC | 2 NVENC / 4 NVDEC | 4 NVENC / 4 NVDEC |
| Menor perfil de vGPU (vPC) | 1 GB | 1 GB | 2 GB |
| Posicionamento NVIDIA para vWS | entrada | entrada a intermediário | alto desempenho |
| MIG | não | não | sim, até 4 instâncias |

Fontes: páginas de produto da NVIDIA e guia de licenciamento do vGPU (links ao final).

### NVIDIA A16: densidade para desktops de escritório

A A16 junta quatro GPUs em uma só placa justamente para VDI. Cada GPU tem seus próprios motores de vídeo, o que ajuda em videoconferência e streaming de vídeo dentro das sessões. Com perfis de 1 GB, a NVIDIA declara até **64 usuários simultâneos por placa**. Com perfis de 2 GB, mais confortáveis para quem usa vários monitores, a conta cai para 32.

É a escolha natural para call center, backoffice, bancos, escolas e órgãos públicos com centenas de desktops padronizados. Não é a melhor placa para CAD pesado ou IA: cada GPU tem só 16 GB e a geração é Ampere.

### NVIDIA L4: eficiência em servidores compactos

A L4 cabe em um slot de perfil baixo e consome 72 W, o que permite colocar várias placas em servidores 1U e 2U sem reforçar a refrigeração. A NVIDIA a posiciona para RTX vWS de entrada a intermediário e para vPC. Na prática, faz sentido quando o mesmo cluster vai rodar VDI e também transcodificação de vídeo ou [inferência de IA em GPU PCIe](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/).

Pela divisão da memória, uma L4 comporta até 24 vGPUs de 1 GB ou 12 de 2 GB. Para usuários de CAD, porém, a própria NVIDIA mostra que a RTX PRO 4500 Blackwell Server Edition entrega 90% mais desempenho que a L4 no SPECviewperf 15.

### RTX PRO Blackwell Server Edition: estações de trabalho virtuais

Para engenharia, arquitetura, mídia e desenvolvimento de IA, o guia de dimensionamento de vWS da NVIDIA recomenda a **RTX PRO 6000 Blackwell Server Edition** para implantações de alto desempenho e a **RTX PRO 4500 Blackwell Server Edition** (32 GB) para vWS de entrada, quando custo e densidade pesam mais.

A RTX PRO 6000 tem 96 GB e suporta MIG com até 4 instâncias isoladas. No teste da NVIDIA, a vGPU baseada em MIG com perfil de 48 GB teve desempenho 20% maior que a vGPU por time-slicing. É também a única dessas GPUs que permite vGPU baseada em MIG para Windows, detalhe explicado no artigo sobre [como dividir uma GPU com MIG](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/).

## Qual licença NVIDIA vGPU você precisa?

A GPU sozinha não basta: o software vGPU é licenciado por **usuário simultâneo (CCU)**. A edição define o que cada VM pode fazer.

| Edição | Para quem | Monitores e resolução máximos | Preço sugerido NVIDIA (assinatura anual por CCU) |
|---|---|---|---|
| NVIDIA Virtual Applications (vApps) | Aplicativos publicados e sessões RDSH/Citrix Virtual Apps | 1 monitor, 1280 × 1024 | US$ 10 |
| NVIDIA Virtual PC (vPC) | Desktop virtual de escritório | 4 monitores, até 5K | US$ 50 |
| NVIDIA RTX Virtual Workstation (vWS) | CAD, 3D, Omniverse, desenvolvimento de IA | 4 monitores, até 8K | US$ 250 |

Há também licença perpétua, que exige a compra conjunta de cinco anos de suporte (SUMS): US$ 20 + US$ 5/ano no vApps, US$ 100 + US$ 25/ano no vPC e US$ 450 + US$ 100/ano no vWS, segundo a tabela sugerida da NVIDIA. Na assinatura, o suporte já está incluído. Os valores são sugeridos em dólar; o preço final depende do canal e do câmbio.

Em ambientes Windows com RDS, lembre que o licenciamento da Microsoft é separado. O artigo sobre [licenciamento do Windows Server 2025](https://blog.tyar.com.br/licenciamento-windows-server-2025-como-calcular/) ajuda a fechar essa conta.

## Quais hipervisores suportam NVIDIA vGPU?

A documentação atual do vGPU (versões 19 LTS e 20) traz páginas de suporte para VMware vSphere ESXi, XenServer (Citrix Hypervisor), Linux com KVM, Red Hat Enterprise Linux com KVM, Ubuntu, Nutanix AHV, Microsoft Azure Local e Microsoft Windows Server. O Proxmox VE passou a ser hipervisor suportado a partir do vGPU 18, segundo a própria Proxmox, o que interessa a quem está planejando [sair do VMware para o Proxmox](https://blog.tyar.com.br/migrar-vmware-para-proxmox-planejamento-e-hardware/).

Antes de fechar o projeto, confira a matriz de suporte da versão exata do hipervisor e da GPU escolhida: nem toda combinação é validada.

## Exemplos práticos de dimensionamento

**1. 200 desktops de escritório (vPC, perfil de 1 GB).** Com até 64 usuários por A16, são necessárias 4 placas (256 vGPUs) para ter folga. Distribuídas em dois servidores com duas A16 cada, a queda de um host deixa 128 vGPUs disponíveis, o que não cobre todos os usuários. Para alta disponibilidade real, o desenho seria três hosts com duas placas cada.

**2. 30 usuários de AutoCAD e Revit (vWS).** Uma opção é usar RTX PRO 6000 Blackwell Server Edition com MIG em 4 instâncias de 24 GB: oito placas atendem 32 usuários com memória isolada. Se o perfil de uso é 2D e modelos médios, RTX PRO 4500 com perfis menores tende a oferecer mais densidade por servidor. Para comparar com estações físicas, veja os requisitos no artigo de [workstation para Revit e AutoCAD](https://blog.tyar.com.br/workstation-para-revit-e-autocad-como-escolher/).

**3. Cluster misto: VDI de dia, IA à noite.** Servidores com várias L4 permitem atender desktops virtuais em horário comercial e reaproveitar as GPUs para inferência ou transcodificação fora dele, sem trocar de chassi.

Se a equipe de projeto é pequena e trabalha no escritório, às vezes não compensa virtualizar: uma [workstation sob medida para CAD e 3D](https://workstations.tyar.com.br/) por usuário sai mais simples de operar e dispensa licenças vGPU. Na outra ponta, quando a CPU do host vira gargalo, a escolha entre [Xeon 6 e AMD EPYC](https://blog.tyar.com.br/xeon-6-ou-amd-epyc-qual-processador-para-servidor/) pesa tanto quanto a GPU.

## Erros comuns ao escolher GPU para VDI

1. **Esquecer a licença vGPU no orçamento.** O custo por usuário se repete todo ano na assinatura e pode superar o valor da placa ao longo do contrato.
2. **Escolher a placa sem conferir a edição suportada.** O guia de licenciamento da NVIDIA lista, para cada GPU, as edições aceitas (vPC, vWS de entrada ou de alto desempenho). Uma GPU pensada só para treinamento de IA pode não ser a opção certa para desktops virtuais.
3. **Dimensionar só pela memória.** Perfis pequenos maximizam usuários, mas vários monitores em alta resolução e aplicações gráficas pedem perfis maiores.
4. **Ignorar o chassi.** A16 e RTX PRO 6000 são FHFL de dois slots com refrigeração passiva: exigem servidor certificado para o fluxo de ar e a potência dessas placas.
5. **Não prever a falha de um host.** Em VDI, o cluster precisa absorver os usuários de um servidor parado; isso muda o número de placas.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores com GPU para VDI e estações de trabalho virtuais, com marcas homologadas e dimensionamento a partir do número de usuários, do tipo de aplicação e do hipervisor. São mais de 25 anos de experiência, mais de 3.600 projetos e consultoria desde o primeiro contato, com suporte pós-venda. Conheça nossos [servidores](https://tyar.com.br/produtos/servidores) e, para ambientes com vários hosts e alta disponibilidade, as soluções de [cluster](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [NVIDIA A16 GPU](https://www.nvidia.com/en-eu/data-center/products/a16-gpu/)
- [NVIDIA L4 Tensor Core GPU](https://www.nvidia.com/en-us/data-center/l4/)
- [NVIDIA RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
- [NVIDIA Virtual GPU Software Packaging, Pricing, and Licensing Guide](https://docs.nvidia.com/vgpu/packaging-pricing-licensing-guide/latest)
- [NVIDIA vGPU Sizing: Selecting the Right NVIDIA GPU for Virtualization](https://docs.nvidia.com/vgpu/sizing/virtual-workstation/latest/right-gpu.html)
- [NVIDIA vGPU Product Support Matrix](https://docs.nvidia.com/vgpu/latest/product-support-matrix/index.html)
- [Proxmox: Proxmox VE is an NVIDIA vGPU supported hypervisor](https://proxmox.com/en/about/company-details/press-releases/proxmox-ve-is-an-nvidia-vgpu-supported-hypervisor)
- [Proxmox VE Wiki: NVIDIA vGPU on Proxmox VE](https://pve.proxmox.com/wiki/NVIDIA_vGPU_on_Proxmox_VE)
