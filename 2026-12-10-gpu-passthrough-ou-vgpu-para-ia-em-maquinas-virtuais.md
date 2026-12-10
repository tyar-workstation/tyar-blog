---
title: "GPU passthrough ou vGPU para IA: como usar GPU em VMs"
slug: "gpu-passthrough-ou-vgpu-para-ia-em-maquinas-virtuais"
description: "GPU passthrough ou vGPU para IA em Proxmox e VMware: desempenho, licenças, perfis de vGPU, MIG e quando usar cada modo para rodar LLMs em VMs."
date: "2026-12-10"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["GPU passthrough", "vGPU para IA", "NVIDIA vGPU for Compute", "Proxmox VE", "VMware vSphere", "SR-IOV", "IOMMU"]
focus_keyword: "GPU passthrough para IA"
link_terms: ["GPU passthrough", "vGPU para IA", "GPU em máquina virtual", "vGPU for Compute"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "GPU em máquina virtual perde desempenho para IA?"
    a: "Pouco. Em testes MLPerf publicados pela VMware, o treino com 4 vGPUs A100 levou de 6% a 8% mais tempo que o bare metal, e a inferência com vGPU em H100 e A100 ficou entre 94% e 105% do bare metal em consultas por segundo."
  - q: "Qual a diferença entre GPU passthrough e vGPU?"
    a: "No passthrough a GPU inteira é entregue a uma única VM e o host deixa de usá-la. Na vGPU, o driver NVIDIA no hipervisor divide a GPU em perfis com memória dedicada, e várias VMs compartilham a mesma placa por fatias de tempo ou por instâncias MIG."
  - q: "Preciso de licença para usar vGPU em IA?"
    a: "Sim. Os perfis de vGPU para computação (série C) exigem licença NVIDIA AI Enterprise, com o servidor de licenças acessível pelas VMs. O passthrough da GPU inteira não depende de licença de vGPU."
  - q: "O Proxmox VE suporta NVIDIA vGPU?"
    a: "Sim. Desde o NVIDIA vGPU Software 18, de março de 2025, o Proxmox VE é hipervisor oficialmente suportado, com testes inclusive na RTX PRO 6000 Blackwell Server Edition. A documentação do Proxmox informa, porém, que o NVIDIA AI Enterprise ainda não é oficialmente suportado na plataforma."
  - q: "Posso fazer vMotion de uma VM com GPU passthrough?"
    a: "Não. Segundo a Broadcom, VMs com GPU passthrough não suportam vMotion, reinício por vSphere HA nem balanceamento automático do DRS. Para manutenção do host, é preciso desligar a VM."
---

# GPU passthrough ou vGPU para IA: como usar GPU em VMs

Para rodar IA em máquinas virtuais, use GPU passthrough quando uma VM precisa da placa inteira (treino, LLM grande em produção) e vGPU quando várias VMs devem dividir a mesma GPU com memória isolada (laboratório, desenvolvimento, inferência de modelos pequenos). Nos dois casos a perda de desempenho é pequena: nos testes MLPerf da VMware, a vGPU ficou entre 94% e 105% do bare metal em inferência. O que muda de verdade é licenciamento, flexibilidade operacional e a escolha do hipervisor.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Passthrough:** a VM recebe a GPU física inteira; não há licença de vGPU, mas a placa fica presa a uma VM e não há vMotion.
- **vGPU for Compute:** o host divide a GPU em perfis (ex.: 8, 24 ou 96 GB na RTX PRO 6000 Server Edition); exige licença NVIDIA AI Enterprise.
- **Desempenho:** treino MLPerf com 4 vGPUs A100 levou 6% a 8% mais tempo que bare metal; inferência ficou entre 94% e 105%.
- **Proxmox VE** é hipervisor suportado pelo NVIDIA vGPU desde a versão 18 do software (2025); o VMware vSphere tem suporte há mais tempo e integra a vGPU ao Private AI Foundation.
- Requisitos de hardware: IOMMU (VT-d/AMD-Vi), SR-IOV, Above 4G Decoding e ARI habilitados na BIOS, além de GPU de linha data center.

## Por que rodar IA em máquinas virtuais?

Muitas empresas já operam um cluster VMware ou Proxmox e preferem colocar a GPU dentro dessa estrutura a manter um servidor de IA isolado. As vantagens são concretas: o mesmo time de infraestrutura administra tudo, cada projeto ou cliente interno ganha uma VM isolada, backups e templates seguem o padrão da casa e uma GPU cara pode ser compartilhada por várias equipes.

A alternativa, quando o ambiente é só de IA, é rodar contêineres direto no sistema operacional, com Kubernetes e GPU Operator. Esse caminho está em [Kubernetes com GPU para IA](https://blog.tyar.com.br/kubernetes-com-gpu-para-ia-gpu-operator-e-dra/). Este artigo trata do cenário em que a camada de virtualização já existe ou é exigida.

## GPU passthrough: como funciona

No passthrough (PCIe passthrough no Proxmox, DirectPath I/O no VMware), o hipervisor entrega o dispositivo PCIe da GPU diretamente à VM. O sistema convidado instala o driver NVIDIA normal e enxerga a placa como se estivesse em um servidor físico.

Requisitos e limitações, segundo a documentação do Proxmox VE:

- O hardware (CPU e placa-mãe) precisa suportar **IOMMU com interrupt remapping** (Intel VT-d ou AMD-Vi), habilitado na BIOS.
- A GPU deve ficar em um **grupo IOMMU próprio**. Contornos como `allow_unsafe_interrupts` existem, mas o próprio Proxmox avisa que podem deixar o sistema instável.
- A VM usa o tipo de máquina q35; com firmware UEFI (OVMF), a placa precisa de ROM compatível com UEFI.
- Depois de passada a uma VM, **a GPU não pode ser usada pelo host nem por outra VM**.

No VMware, a Broadcom é explícita: VMs com GPU passthrough **não suportam vMotion, reinício por vSphere HA nem balanceamento automático do DRS**. Para manutenção no host, a VM precisa ser desligada.

## vGPU for Compute: como funciona

Na vGPU, o NVIDIA vGPU Manager roda no hipervisor e cria GPUs virtuais com memória dedicada. Cada VM enxerga "sua" GPU, mas a placa física é compartilhada. Para IA, a NVIDIA usa os perfis de computação (sufixo C), licenciados pelo **NVIDIA AI Enterprise**. Há três modos:

| Modo | Como divide a GPU | Isolamento | Onde está disponível |
|---|---|---|---|
| Time-sliced | Fatias de tempo de toda a GPU, memória dedicada por VM | Memória isolada; computação compartilhada | Todas as GPUs suportadas pelo AI Enterprise |
| MIG-backed | Cada vGPU recebe uma instância MIG | Espacial (memória, cache e núcleos dedicados) | GPUs com MIG (H100, H200, B200, RTX PRO 6000 SE etc.) |
| Time-sliced + MIG-backed | Fatias de tempo dentro de uma instância MIG | Misto | Introduzido com a RTX PRO 6000 Blackwell Server Edition |

A diferença entre fatias de tempo e MIG é a mesma explicada em [MIG NVIDIA: como dividir a GPU entre usuários](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/): com MIG, uma VM barulhenta não afeta a latência das outras.

A vGPU for Compute também traz recursos que o passthrough não tem, como migração de VM com poucos segundos de pausa em hipervisores suportados, várias vGPUs por VM com comunicação peer-to-peer e GPUDirect RDMA/Storage.

### Exemplos de perfis

Na tabela de referência da NVIDIA para Blackwell:

| GPU | Perfil | Memória por vGPU | vGPUs por GPU |
|---|---|---|---|
| RTX PRO 6000 Server Edition (96 GB) | DC-96C (time-sliced) | 96 GB | 1 |
| RTX PRO 6000 Server Edition (96 GB) | DC-8C (time-sliced) | 8 GB | até 12 |
| RTX PRO 6000 Server Edition (96 GB) | DC-1-24C (MIG 1g.24gb) | 24 GB | 1 por instância |
| HGX B200 (180 GB) | B200X-180C (time-sliced) | 180 GB | 1 |
| HGX B200 (180 GB) | B200X-1-23C (MIG) | 22,5 GB | até 7 |

A NVIDIA indica que perfis com mais de 40 GB são voltados a treino e os de 40 GB a inferência. Note que só a versão **Server Edition** da RTX PRO 6000 aparece nessas tabelas; as diferenças entre as versões estão em [RTX PRO 6000 Workstation, Max-Q ou Server Edition](https://blog.tyar.com.br/rtx-pro-6000-workstation-max-q-ou-server-edition/).

## Quanto desempenho se perde na VM?

Pouco, quando o ambiente está bem configurado. Nos testes publicados pela VMware no vSphere 8 (resultados não verificados pela MLCommons):

| Teste | Configuração | Resultado frente ao bare metal |
|---|---|---|
| MLPerf Training v3.0, BERT-large | 4 vGPUs A100-80c | 35,28 min contra 32,79 min (+8%) |
| MLPerf Training v3.0, RNN-T | 4 vGPUs A100-80c | 58,45 min contra 55,09 min (+6%) |
| MLPerf Inference v3.0 | vGPU em H100 e A100 | 94% a 105% das consultas por segundo |

Na prática, o gargalo costuma estar em outro lugar: poucos vCPUs, memória da VM sem afinidade NUMA ou storage virtual lento para carregar pesos de modelos. Vale aplicar à VM as mesmas regras de [CPU e memória RAM para servidor de IA](https://blog.tyar.com.br/cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar/).

## Proxmox VE ou VMware vSphere para IA?

| Ponto | Proxmox VE | VMware vSphere |
|---|---|---|
| Passthrough | Sim (PCIe passthrough) | Sim (DirectPath I/O) |
| NVIDIA vGPU | Suportado oficialmente desde o vGPU Software 18 (mar/2025) | Suportado há várias gerações |
| NVIDIA AI Enterprise | Não oficialmente suportado, segundo a wiki do Proxmox | Suportado; base do Private AI Foundation |
| GPUs testadas pelo fornecedor | RTX A5000 e RTX PRO 6000 Blackwell Server Edition | Lista de hardware certificado NVIDIA |
| Suporte formal vGPU | Assinatura Proxmox Basic ou superior + entitlement NVIDIA | Contrato VMware + licença NVIDIA |

Quem está saindo do VMware por custo de licença deve levar isso em conta no plano de [migração do VMware para o Proxmox](https://blog.tyar.com.br/migrar-vmware-para-proxmox-planejamento-e-hardware/): passthrough funciona bem nos dois, mas a pilha completa de vGPU para computação com suporte do AI Enterprise ainda tem maturidade diferente entre as plataformas. Os custos e o que a licença inclui estão em [NVIDIA AI Enterprise: licença e quando precisa](https://blog.tyar.com.br/nvidia-ai-enterprise-licenca-preco-quando-precisa/).

## Como escolher: passthrough ou vGPU?

| Cenário | Recomendação |
|---|---|
| LLM grande em produção ocupando a GPU inteira | Passthrough (ou bare metal) |
| Treino ou fine-tuning com várias GPUs e NVLink | Passthrough de todas as GPUs para uma VM, ou bare metal |
| Laboratório com vários cientistas de dados | vGPU MIG-backed, uma fatia por usuário |
| Vários modelos pequenos de inferência (embeddings, OCR, visão) | vGPU com perfis de 8 a 24 GB |
| Ambiente que exige vMotion/HA | vGPU em hipervisor suportado |
| Orçamento sem licença de vGPU | Passthrough |

### Exemplo de dimensionamento

Uma empresa com cluster de virtualização quer atender três frentes: um chatbot interno com modelo de ~30B em FP8, um ambiente de desenvolvimento para quatro cientistas de dados e um serviço de embeddings. Uma configuração possível é um host com duas RTX PRO 6000 Server Edition: a primeira em passthrough (96 GB inteiros) para o LLM; a segunda em vGPU MIG-backed, com quatro perfis de 24 GB, sendo três para desenvolvimento e um para embeddings. Se o modelo crescer, a segunda placa pode voltar a ser uma GPU inteira. Antes de fechar, confirme se a placa, o servidor e o hipervisor constam nas listas de compatibilidade da NVIDIA. Para quem prefere estações locais em vez de VMs, a Tyar também monta [workstation para IA sob medida](https://workstations.tyar.com.br/).

## Erros comuns

- **Comprar GPU de workstation para vGPU.** Placas com saídas de vídeo podem exigir troca de modo (Display Mode Selector) ou nem constar nas tabelas de vGPU; prefira versões Server Edition e GPUs de data center.
- **Esquecer a BIOS.** Sem VT-d/AMD-Vi, SR-IOV, Above 4G Decoding e ARI, a vGPU em GPUs Ampere ou mais novas não inicializa.
- **Ignorar o licenciamento.** Sem licença válida e servidor de licenças acessível (com relógio da VM sincronizado por NTP), a vGPU funciona com restrições.
- **Contar com vMotion em passthrough.** Não existe; planeje janelas de manutenção.
- **Monitorar a GPU só pelo host.** Com o vGPU Manager instalado, o DCGM não é suportado no hipervisor; o monitoramento precisa ser feito dentro das VMs. Veja [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU para IA, inclusive integrados a ambientes de virtualização: escolha da GPU com suporte a vGPU, configuração de BIOS e IOMMU, definição de perfis por equipe e testes antes da entrega. São mais de 25 anos de experiência e mais de 3.600 projetos, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Proxmox VE Wiki – NVIDIA vGPU on Proxmox VE](https://pve.proxmox.com/wiki/NVIDIA_vGPU_on_Proxmox_VE)
- [Proxmox – Proxmox VE is an NVIDIA vGPU supported hypervisor](https://proxmox.com/en/about/company-details/press-releases/proxmox-ve-is-an-nvidia-vgpu-supported-hypervisor)
- [Proxmox VE Wiki – PCI(e) Passthrough](https://pve.proxmox.com/wiki/PCI(e)_Passthrough)
- [NVIDIA AI Enterprise – NVIDIA vGPU for Compute Overview](https://docs.nvidia.com/ai-enterprise/release-7/latest/infra-software/vgpu/overview.html)
- [NVIDIA AI Enterprise – Blackwell Architecture vGPU Types](https://docs.nvidia.com/ai-enterprise/release-8/latest/infra-software/vgpu/reference/blackwell.html)
- [VMware – vSphere 8 performance for AI/ML (MLPerf)](https://blogs.vmware.com/performance/2023/07/vsphere8-performance-ai-ml.html)
- [Broadcom KB 426543 – vMotion e GPU passthrough no Private AI Foundation](https://knowledge.broadcom.com/external/article/426543/vmotion-capabilites-not-allowed-when-is.html)
