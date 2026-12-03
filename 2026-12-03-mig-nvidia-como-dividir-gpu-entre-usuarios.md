---
title: "MIG NVIDIA: como dividir uma GPU entre usuários e cargas de IA"
slug: "mig-nvidia-como-dividir-gpu-entre-usuarios"
description: "MIG, time-slicing, MPS ou vGPU: como dividir uma GPU NVIDIA entre equipes e modelos de IA, quais GPUs suportam MIG e perfis da H200, B200 e RTX PRO 6000."
date: "2026-12-03"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["MIG", "Multi-Instance GPU", "time-slicing", "vGPU", "GPU compartilhada", "H200", "RTX PRO 6000 Blackwell"]
focus_keyword: "MIG NVIDIA"
link_terms: ["MIG", "Multi-Instance GPU", "time-slicing de GPU", "compartilhar GPU entre usuários"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é MIG na NVIDIA?"
    a: "MIG (Multi-Instance GPU) é um recurso que particiona uma GPU NVIDIA em até 7 instâncias independentes, cada uma com memória, cache e núcleos de computação próprios, com isolamento de memória e de falhas no hardware."
  - q: "Quais GPUs suportam MIG?"
    a: "GPUs a partir da geração Ampere com compute capability 8.0 ou superior: A30, A100, H100, H200, H20, B200, B300, GB200, GB300 e a linha RTX PRO Blackwell (6000, 5000 e 4500). A L40S e a L4 não constam na lista de GPUs com MIG."
  - q: "Qual a diferença entre MIG e time-slicing?"
    a: "No MIG cada instância tem memória e computação dedicadas e isoladas. No time-slicing os processos se revezam na GPU inteira, sem isolamento de memória nem de falhas; em troca, mais usuários podem compartilhar a mesma placa."
  - q: "Em quantas partes dá para dividir uma RTX PRO 6000 Blackwell?"
    a: "Em até 4 instâncias MIG de 24 GB (perfil 1g.24gb), 2 de 48 GB (2g.48gb) ou 1 de 96 GB. Com vGPU, cada fatia pode ainda ser dividida por time-slicing, chegando a até 12 VMs por GPU segundo a NVIDIA."
  - q: "Precisa de licença para usar MIG?"
    a: "O MIG em bare metal ou em containers usa o driver NVIDIA para Linux. Já entregar fatias de GPU a máquinas virtuais com vGPU exige licença NVIDIA AI Enterprise, controlada pelo NVIDIA License System."
---

# MIG NVIDIA: como dividir uma GPU entre usuários e cargas de IA

O MIG (Multi-Instance GPU) da NVIDIA divide uma única GPU em até 7 instâncias isoladas, cada uma com sua própria fatia de memória e de núcleos de computação. É a forma mais segura de colocar vários usuários, equipes ou modelos de IA na mesma placa sem que um derrube ou desacelere o outro. Quando o isolamento importa menos que o número de usuários, as alternativas são time-slicing, MPS e vGPU.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **MIG** particiona a GPU no hardware: memória e falhas isoladas, desempenho previsível. Suportado em A30, A100, H100, H200, B200, B300 e na linha RTX PRO Blackwell.
- **Time-slicing** faz os processos se revezarem na GPU inteira: atende mais usuários, mas sem isolamento de memória nem de falhas.
- **MPS** permite que vários processos CUDA rodem ao mesmo tempo na GPU, com particionamento de memória e SMs, e pode rodar dentro de uma instância MIG.
- **vGPU** entrega fatias de GPU para máquinas virtuais e exige licença NVIDIA AI Enterprise.
- A **L40S não suporta MIG**; se o plano é dividir a placa com isolamento, isso muda a escolha da GPU.

## Por que dividir uma GPU de IA?

Uma GPU de data center raramente é usada por inteiro o tempo todo. Um modelo de embeddings para RAG, um reranker, um LLM pequeno de 8 bilhões de parâmetros ou o notebook de um cientista de dados ocupam uma fração da memória de uma H200 de 141 GB ou de uma RTX PRO 6000 de 96 GB. Sem divisão, essa capacidade ociosa fica presa a um único processo.

Os cenários mais comuns em empresas são:

- **Vários modelos pequenos em produção** (embeddings, classificação, OCR, LLM leve) no mesmo servidor.
- **Equipes que compartilham um servidor**, como em um [laboratório de IA em universidade ou empresa](https://blog.tyar.com.br/laboratorio-de-ia-como-montar-universidade-empresa/), em que cada aluno ou projeto precisa de uma GPU "própria".
- **Separar produção de desenvolvimento**, para que um teste mal configurado não derrube o chatbot interno.

## MIG, time-slicing, MPS ou vGPU: qual a diferença?

| Método | Como divide | Isolamento de memória e falhas | Onde usar | Licença extra |
|---|---|---|---|---|
| MIG | Partições fixas no hardware (até 7) | Sim, no hardware | Produção multiusuário, QoS previsível | Não (bare metal/containers) |
| Time-slicing | Revezamento de tempo na GPU inteira | Não | Desenvolvimento, notebooks, cargas leves | Não |
| MPS | Processos CUDA simultâneos | Parcial (particiona memória e SMs) | Vários processos do mesmo time | Não |
| vGPU | GPU virtual entregue a VMs | Sim, quando baseada em MIG | Ambientes virtualizados (VMs) | Sim, NVIDIA AI Enterprise |

A documentação do GPU Operator resume o dilema: o time-slicing troca o isolamento de memória e de falhas do MIG pela possibilidade de compartilhar a GPU com um número maior de usuários. Os dois podem ser combinados: dá para aplicar time-slicing dentro de uma instância MIG.

## Quais GPUs suportam MIG?

O MIG existe a partir da geração Ampere (compute capability 8.0 ou superior). Segundo o guia oficial da NVIDIA:

| GPU | Memória | Máx. de instâncias MIG |
|---|---|---|
| A30 | 24 GB | 4 |
| A100 | 40 ou 80 GB | 7 |
| H100 (SXM5/PCIe) | 80 ou 94 GB | 7 |
| H200 (SXM5/NVL) | 141 GB | 7 |
| B200 | 180 GB | 7 |
| B300 | 288 GB | 7 |
| RTX PRO 6000 Blackwell (Server, Workstation, Max-Q) | 96 GB | 4 |
| RTX PRO 5000 Blackwell | 48 GB | 2 |
| RTX PRO 4500 Blackwell | 32 GB | 2 |

A **L40S e a L4 não aparecem na lista**. Em servidores com essas placas, a divisão só é possível por time-slicing ou MPS. Se o compartilhamento com isolamento é requisito, vale reler a comparação entre [L40S e RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/) com esse critério em mente, assim como a escolha entre [H200, B200 ou B300](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).

## Perfis MIG: quanto de memória cada fatia recebe?

O nome do perfil indica as fatias de computação e a memória: `3g.71gb` significa 3 fatias de computação e 71 GB.

| GPU | Perfis principais (memória × instâncias possíveis) |
|---|---|
| H200 141 GB | 1g.18gb × 7 · 1g.35gb × 4 · 2g.35gb × 3 · 3g.71gb × 2 · 4g.71gb × 1 · 7g.141gb × 1 |
| B200 180 GB | 1g.23gb × 7 · 1g.45gb × 4 · 2g.45gb × 3 · 3g.90gb × 2 · 4g.90gb × 1 · 7g.180gb × 1 |
| RTX PRO 6000 Blackwell 96 GB | 1g.24gb × 4 · 2g.48gb × 2 · 4g.96gb × 1 |

Na RTX PRO 6000 Blackwell existem variações `+gfx`, que habilitam APIs gráficas na instância (novidade da geração Blackwell), e `-me`, que remove os motores de mídia para cargas só de computação. Nas demais GPUs, o MIG não suporta APIs gráficas como OpenGL e Vulkan.

## Exemplos práticos de dimensionamento

Os números abaixo usam a regra simples de memória dos pesos (parâmetros × bytes por parâmetro). Para incluir KV cache e contexto, veja o artigo sobre [quantização FP8 e INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

**1. Quatro modelos de 8B em uma RTX PRO 6000 Blackwell.** Um modelo de 8 bilhões de parâmetros em FP16 ocupa cerca de 16 GB só de pesos. Com 4 instâncias `1g.24gb`, cada modelo fica com 24 GB isolados: sobram cerca de 8 GB por instância para KV cache. Em FP8, os pesos caem para cerca de 8 GB e sobra mais espaço para contexto e usuários simultâneos.

**2. LLM principal + serviços de RAG em uma H200.** Duas instâncias `3g.71gb` permitem separar produção e homologação do mesmo LLM, cada uma com 71 GB. Outra opção é usar perfis menores (`1g.18gb`) para embeddings e reranker, que costumam caber com folga nessa memória.

**3. Laboratório com 7 alunos por GPU.** Uma H200 ou B200 em perfis `1g` entrega 7 GPUs isoladas de 18 GB ou 23 GB. Se cada aluno usa a GPU só em parte do tempo, aplicar time-slicing dentro das instâncias multiplica o número de usuários.

**4. VMs com GPU.** Com vGPU baseada em MIG, a NVIDIA documenta até 4 fatias MIG por RTX PRO 6000 Blackwell Server Edition, com 1 a 3 vGPUs de 8 GB por fatia: até 12 VMs por GPU. Para o número de usuários de chat por placa, veja quantos [usuários de chatbot interno cabem por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).

Se a carga cabe em uma única placa e o objetivo é atender poucos usuários ou um time de ciência de dados, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com RTX PRO 6000 Blackwell já permite usar MIG, já que a versão Workstation também consta na lista de GPUs suportadas.

## Limitações do MIG que pesam na decisão

- **Sem NCCL e sem comunicação entre GPUs**: o NCCL não é suportado com MIG e, no driver R570, a comunicação P2P só funciona entre instâncias da mesma GPU. Treinamento distribuído em várias GPUs deve rodar com a GPU inteira.
- **Somente Linux**: o MIG é suportado nas distribuições Linux suportadas pelo CUDA.
- **Ativação exige privilégio de administrador**: alterar o modo MIG requer CAP_SYS_ADMIN, e serviços que seguram o driver (como DCGM) precisam ser parados antes. Em A100 e A30, também é preciso reiniciar a GPU.
- **Partições têm tamanhos fixos**: não dá para criar uma fatia de 40 GB se o perfil não existir. O desenho dos perfis precisa partir dos modelos que vão rodar.
- **Monitoramento**: o profiling de recursos compartilhados não é suportado e, com time-slicing, o DCGM-Exporter não associa métricas a containers. Planeje a observabilidade junto, como no artigo sobre [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).
- **vGPU para Windows é restrito**: a NVIDIA não suporta vGPU baseada em MIG para Windows em A100, H100, H200, B200 e B300; na RTX PRO 6000 Blackwell Server Edition, sim.

## Como escolher

1. **Produção com SLA e vários modelos**: MIG, para que cada serviço tenha memória garantida.
2. **Desenvolvimento, notebooks e cargas intermitentes**: time-slicing, de preferência dentro de uma instância MIG para conter o impacto.
3. **Infraestrutura virtualizada (VMware, Proxmox, Hyper-V)**: vGPU baseada em MIG, prevendo o custo da licença NVIDIA AI Enterprise por VM.
4. **Treinamento e fine-tuning em várias GPUs**: GPU inteira, sem MIG, com orquestração por [Slurm ou Kubernetes](https://blog.tyar.com.br/slurm-ou-kubernetes-cluster-gpu/).

Um erro comum é comprar a GPU pelo preço por GB e só depois descobrir que ela não suporta MIG, ou que o perfil disponível não comporta o modelo. Outro é ativar o time-slicing em produção e ver um processo com vazamento de memória derrubar todos os outros.

## Como a Tyar pode ajudar

A Tyar dimensiona servidores e workstations de IA a partir dos modelos e do número de usuários que vão rodar neles, incluindo a escolha da GPU com suporte a MIG, o desenho dos perfis e a configuração de drivers, containers e monitoramento. São mais de 25 anos de experiência e mais de 18.700 máquinas entregues, com suporte pós-venda. Conheça as soluções de [servidores para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA MIG User Guide: Supported GPUs](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/supported-gpus.html)
- [NVIDIA MIG User Guide: Supported MIG Profiles](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/supported-mig-profiles.html)
- [NVIDIA MIG User Guide: Deployment Considerations](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/deployment-considerations.html)
- [NVIDIA GPU Operator: Time-Slicing GPUs in Kubernetes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html)
- [NVIDIA AI Enterprise: MIG-Backed vGPU](https://docs.nvidia.com/ai-enterprise/release-9/latest/infra-software/vgpu/features/mig-backed-vgpu.html)
- [NVIDIA AI Enterprise: Licensing vGPU](https://docs.nvidia.com/ai-enterprise/release-9/latest/infra-software/vgpu/licensing.html)
- [NVIDIA Multi-Process Service (MPS)](https://docs.nvidia.com/deploy/mps/index.html)
