---
title: "GPUDirect Storage e RDMA: o que é e quando vale a pena"
slug: "gpudirect-storage-e-rdma-o-que-e-quando-usar"
description: "GPUDirect Storage e GPUDirect RDMA levam dados direto à memória da GPU, sem passar pela CPU. Veja requisitos, GPUs, file systems e quando vale a pena."
date: "2026-12-31"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["GPUDirect Storage", "GPUDirect RDMA", "cuFile", "nvidia-peermem", "topologia PCIe", "NVMe P2PDMA", "storage para IA"]
focus_keyword: "GPUDirect Storage"
link_terms: ["GPUDirect Storage", "GPUDirect RDMA", "bounce buffer", "nvidia-peermem"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é GPUDirect Storage?"
    a: "É uma tecnologia da NVIDIA que cria um caminho de DMA direto entre o storage (NVMe local ou remoto via RDMA) e a memória da GPU, sem a cópia intermediária na memória da CPU, chamada bounce buffer. O acesso é feito pela API cuFile."
  - q: "Qual a diferença entre GPUDirect Storage e GPUDirect RDMA?"
    a: "O GPUDirect RDMA permite que um dispositivo PCIe de terceiros, normalmente uma placa de rede InfiniBand ou Ethernet com RDMA, leia e grave diretamente na memória da GPU. O GPUDirect Storage usa esse tipo de caminho direto para ler e gravar arquivos, seja em NVMe local, seja em storage de rede."
  - q: "Placas GeForce suportam GPUDirect Storage?"
    a: "As notas de versão do GDS dizem que placas Data Center e Quadro (linha profissional) são suportadas no modo GDS e que todas as outras funcionam apenas em modo de compatibilidade, que passa pela memória da CPU. As GeForce não aparecem na lista de suportadas."
  - q: "Preciso de GPUDirect Storage para rodar IA?"
    a: "Não. Ele só faz diferença quando a leitura de dados ou a gravação de checkpoints limita o uso das GPUs, como em treino com datasets grandes ou em carregamento frequente de modelos. Em inferência com modelo já carregado na VRAM, o ganho costuma ser pequeno."
  - q: "O GPUDirect Storage funciona com qualquer sistema de arquivos?"
    a: "Não. Funciona com ext4 e XFS em NVMe local e com sistemas distribuídos homologados pela NVIDIA, como DDN EXAScaler, IBM Spectrum Scale, WekaFS, VAST e outros. Sistemas que não suportam RDMA no lado do servidor não suportam GDS."
---

# GPUDirect Storage e RDMA: o que é e quando vale a pena

**GPUDirect Storage (GDS)** é a tecnologia da NVIDIA que leva dados do storage direto para a memória da GPU por DMA, sem passar por um buffer na memória da CPU. O **GPUDirect RDMA** faz o mesmo entre a GPU e uma placa de rede. Os dois valem a pena quando a leitura de dados ou a gravação de checkpoints deixa GPUs ociosas, e só funcionam se GPU, placa de rede, NVMe e sistema de arquivos forem escolhidos juntos.

## Resumo rápido

- Sem GDS, o dado vai do storage para a RAM da CPU (o *bounce buffer*) e só depois para a GPU. Com GDS, vai direto, com uma cópia a menos.
- A NVIDIA afirma que, em alguns sistemas, o caminho direto oferece **pelo menos o dobro da banda de pico** em relação ao caminho pela CPU.
- O ganho depende da **topologia PCIe**: GPU e placa de rede (ou NVMe) devem estar sob o mesmo switch PCIe ou, no mínimo, no mesmo root complex.
- GPUs **Data Center e da linha profissional** são suportadas no modo GDS; as demais funcionam só em modo de compatibilidade.
- Nem todo sistema de arquivos suporta GDS: ext4/XFS em NVMe e uma lista de file systems distribuídos homologados.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## O que é GPUDirect Storage?

A documentação da NVIDIA define o GDS como um caminho direto para transferências de DMA entre a memória da GPU e o storage, que "evita um bounce buffer pela CPU". Na prática, o mecanismo de DMA que fica perto do storage (o controlador NVMe ou a placa de rede com RDMA) grava diretamente na memória da GPU.

A aplicação usa o GDS pela **API cuFile** (biblioteca `libcufile.so`). As chamadas `cuFileRead` e `cuFileWrite` imitam o `pread` e o `pwrite` do POSIX, e há versões assíncronas e em lote. Bibliotecas e frameworks precisam ter suporte a cuFile para aproveitar o recurso; não basta instalar o driver.

Já explicamos o papel do GDS no cálculo de throughput em [storage para IA: como dimensionar para treino e checkpoint](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/). Aqui o foco é outro: o que o servidor precisa ter para o GDS funcionar de verdade.

## E o que é GPUDirect RDMA?

O GPUDirect RDMA existe desde as GPUs Kepler e o CUDA 5.0. Segundo a NVIDIA, ele cria um caminho direto de troca de dados entre a GPU e um dispositivo PCIe de terceiros, como placas de rede, placas de captura de vídeo e adaptadores de storage. É o que permite que uma placa InfiniBand ou Ethernet com RDMA leia e grave na VRAM sem cópia na RAM do servidor.

Ele tem dois usos principais em IA:

| Uso | O que trafega | Onde aparece |
|---|---|---|
| Comunicação entre GPUs de servidores diferentes | Gradientes, ativações, KV cache | Treino distribuído e inferência em vários nós (NCCL) |
| Acesso a storage de rede | Datasets, checkpoints, pesos do modelo | GDS sobre sistemas de arquivos distribuídos |

O módulo de kernel que habilita o RDMA com placas NVIDIA/Mellanox é o **nvidia-peermem**, introduzido no CUDA 11.4. O antigo `nv_peer_mem` está descontinuado. A partir do CUDA 13.0, a memória alocada com `cuMemAlloc` também pode ser exportada como **dma-buf**, o mecanismo padrão do kernel Linux para compartilhar buffers entre dispositivos.

Para entender quanta banda de rede cada GPU precisa, veja [rede para servidor de IA: NICs e banda por GPU](https://blog.tyar.com.br/rede-para-servidor-de-ia-nics-e-banda-por-gpu/).

## Quando o GPUDirect Storage vale a pena?

O GDS ataca um gargalo específico: o I/O entre storage e GPU. Ele ajuda quando:

1. **O treino espera dados.** Datasets grandes de imagem, vídeo ou sensores que não cabem em cache e são lidos a cada época.
2. **Checkpoints travam o cluster.** Checkpoints são gravados de forma síncrona; cada segundo de gravação é tempo de GPU parada.
3. **Modelos são carregados com frequência.** Plataformas que trocam de modelo ou escalam réplicas de inferência sob demanda.
4. **A CPU está ocupada.** Com o bounce buffer, a CPU e a RAM participam de cada transferência. Tirar essa cópia libera recursos para pré-processamento.

E quando **não** faz diferença: inferência com o modelo já carregado na VRAM, cargas em que o dataset cabe na RAM do servidor, e ambientes com uma única GPU lendo de um NAS comum. Nesses casos, investir em mais VRAM ou em NVMe local costuma render mais.

Segundo a documentação, o ganho de latência do caminho direto é mais perceptível em transferências pequenas. Para banda, a NVIDIA observa que são necessárias transferências concorrentes em cada NVMe PCIe x4 para extrair a banda completa de um link x16.

## Quais GPUs e sistemas suportam GDS?

### GPUs

As notas de versão do GDS (v1.19.1) dizem que placas **Data Center e Quadro (linha profissional de desktop)** são suportadas no modo GDS e que "todas as outras placas são suportadas apenas em modo de compatibilidade". As GeForce não aparecem na lista. Arquiteturas Pascal e Volta deixaram de ser suportadas na versão 1.15. Há ainda limitações pontuais: no DGX Spark, o GDS funciona apenas em modo de compatibilidade.

O guia do GPUDirect RDMA também cita apenas as linhas Tesla (data center) e Quadro (profissional). É mais um motivo para não montar cluster de treino com placas de consumo, como discutimos em [RTX 5090 para IA na empresa: vale a pena?](https://blog.tyar.com.br/rtx-5090-para-ia-na-empresa-vale-a-pena/).

### Sistemas de arquivos

| Cenário | Suporte a GDS |
|---|---|
| NVMe local com ext4 ou XFS | Sim. Desde o CUDA 12.8, não precisa do módulo nvidia-fs para NVMe local |
| NVMe local via P2PDMA do kernel | Sim, com kernel 6.2+ (Ubuntu) ou 5.14 (RHEL 9.4); sem suporte a RAID 0 nem NVMe multipath |
| File systems distribuídos homologados | DDN EXAScaler, IBM Spectrum Scale, WekaFS, VAST, NetApp ONTAP, Dell PowerScale, Pure FlashBlade, HPE, Hammerspace, VDURA PanFS, entre outros |
| BeeGFS | Classificado pela NVIDIA como apto a produção |
| ZFS, Btrfs, OverlayFS | Classificados apenas como "developer-friendly" |
| TMPFS | Não suporta O_DIRECT |

Regra geral: sistemas de arquivos que não suportam RDMA no lado do servidor não suportam GDS. Se a escolha ainda está aberta, compare as opções em [Lustre ou BeeGFS: sistema de arquivos paralelo](https://blog.tyar.com.br/lustre-ou-beegfs-sistema-de-arquivos-paralelo/).

## Requisitos de hardware e software

**Topologia PCIe.** É o ponto que mais derruba projetos. O guia do GPUDirect RDMA exige que os dois dispositivos compartilhem o mesmo root complex PCIe e classifica as topologias assim:

| Caminho entre GPU e NIC/NVMe | Resultado segundo a NVIDIA |
|---|---|
| Apenas switches PCIe | Ótimo, melhor desempenho |
| Passando por uma única CPU | Funciona, com desempenho pior |
| Atravessando o link entre CPUs (QPI/UPI) | Pode ser muito limitado ou nem funcionar de forma confiável |

Por isso servidores de IA bem projetados colocam GPU e placa de rede em pares sob o mesmo switch PCIe. O comando `lspci -t` mostra a árvore e permite conferir. A diferença entre plataformas PCIe e SXM nesse aspecto está em [GPU PCIe ou SXM: servidor de IA HGX e NVLink](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

**IOMMU e ACS.** Para o GPUDirect RDMA, a NVIDIA pede que o IOMMU esteja desligado ou em modo pass-through. As notas do GDS alertam que, em x86-64, o funcionamento com IOMMU ligado ou ACS habilitado não é garantido, nem funcional nem em desempenho. Esse ajuste de BIOS e kernel precisa estar no checklist de entrega.

**Software.** O MLNX_OFED ou DOCA deve ser instalado antes do GDS, e a versão do DOCA depende do kernel (por exemplo, kernel 6.17 ou mais novo pede DOCA 3.3.0 ou superior). O arquivo deve ser aberto em O_DIRECT, ou com buffers alinhados à página. Checksums no cliente precisam estar desligados, e qualquer processamento de dados pela CPU (compressão, deduplicação, erasure coding no cliente) pode forçar o modo de compatibilidade.

**Validação.** O utilitário `gdscheck -p` mostra quais modos estão ativos (P2PDMA, nvidia-fs ou compatibilidade). Se aparecer só "compat", o GDS está instalado mas os dados continuam passando pela CPU.

## Exemplo prático de dimensionamento

Uma empresa vai montar dois servidores de 8 GPUs para fine-tuning e treino de visão computacional, lendo de um storage all-flash compartilhado.

| Item | Decisão |
|---|---|
| GPUs | Linha data center ou profissional (requisito para modo GDS) |
| Topologia | Uma NIC com RDMA para cada par de GPUs, sob o mesmo switch PCIe |
| Rede de storage | InfiniBand ou Ethernet com RoCE, separada da rede de gestão |
| File system | Um dos homologados pela NVIDIA, com RDMA no servidor |
| NVMe local | Ext4 ou XFS para staging e cache de dataset, com GDS |
| BIOS e SO | IOMMU em pass-through ou desligado, ACS desabilitado, DOCA compatível com o kernel |
| Aceite | `gdscheck -p` sem modo "compat" e teste de leitura e escrita sustentada |

Se o projeto começa menor, com uma única máquina e dataset que cabe no NVMe local, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU profissional e NVMe bem distribuído no PCIe já permite usar GDS em ext4 ou XFS, sem storage de rede.

## Erros comuns

- **Comprar GPU de consumo e esperar GDS.** Fora das linhas data center e profissional, o resultado é o modo de compatibilidade.
- **Ignorar a topologia PCIe.** NIC em um soquete e GPU no outro anula boa parte do ganho.
- **Escolher o storage pelo preço do TB.** Se o file system não tiver RDMA no lado do servidor, não há GDS.
- **Usar RAID 0 de NVMe com P2PDMA.** A NVIDIA não suporta essa combinação; RAID 1/10 só a partir do kernel 7.2.
- **Não verificar o modo ativo.** Instalar pacotes não garante o caminho direto; `gdscheck` confirma.
- **Esperar ganho em toda carga.** Inferência com modelo residente na VRAM raramente é limitada por I/O.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores de GPU, storage e clusters para IA, com marcas homologadas e consultoria desde o primeiro contato. Com mais de 25 anos de experiência e mais de 18.700 máquinas entregues, definimos a topologia PCIe, as placas de rede, o sistema de arquivos e os ajustes de BIOS e software para que GPUDirect Storage e RDMA funcionem no modo direto, e validamos isso na entrega.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e de [Storage](https://tyar.com.br/produtos/storage).

---

**Fontes:**

- [NVIDIA – GPUDirect Storage Overview Guide](https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html)
- [NVIDIA – GPUDirect Storage Release Notes](https://docs.nvidia.com/gpudirect-storage/release-notes/index.html)
- [NVIDIA – GPUDirect Storage O_DIRECT Requirements Guide](https://docs.nvidia.com/gpudirect-storage/o-direct-guide/gpudirect-storage-requirements.html)
- [NVIDIA – Developing a Linux Kernel Module using GPUDirect RDMA](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html)
- [NVIDIA – GPUDirect RDMA User Manual: System Requirements](https://networking-docs.nvidia.com/gpudirectrdma/system-requirements-and-recommendations)
