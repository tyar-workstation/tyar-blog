---
title: "Kubernetes com GPU para IA: GPU Operator e DRA na prática"
slug: "kubernetes-com-gpu-para-ia-gpu-operator-e-dra"
description: "Como preparar Kubernetes com GPU para IA: o que o NVIDIA GPU Operator instala, device plugin x DRA, time-slicing, MIG e como dimensionar os nós de GPU."
date: "2026-12-04"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["kubernetes com gpu", "nvidia gpu operator", "dynamic resource allocation", "dra", "device plugin", "time-slicing", "inferência de llm"]
focus_keyword: "kubernetes com gpu"
link_terms: ["NVIDIA GPU Operator", "Dynamic Resource Allocation", "Kubernetes com GPU", "DRA no Kubernetes"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que o NVIDIA GPU Operator faz no Kubernetes?"
    a: "Ele automatiza a instalação e o ciclo de vida dos componentes de software que um nó precisa para expor GPUs NVIDIA ao cluster: driver, NVIDIA Container Toolkit, device plugin, rotulagem de nós com GPU Feature Discovery, monitoramento com DCGM Exporter e, quando usado, o MIG Manager."
  - q: "Qual a diferença entre device plugin e DRA para GPUs?"
    a: "O device plugin expõe GPUs como um contador (nvidia.com/gpu) e o pod pede uma quantidade. O DRA (Dynamic Resource Allocation) permite pedir GPUs por atributos e capacidade, compartilhar uma mesma alocação entre pods e reconfigurar dispositivos. No driver DRA da NVIDIA, a alocação de GPUs substitui o método tradicional do device plugin."
  - q: "Qual versão do Kubernetes é necessária para usar o DRA com GPUs NVIDIA?"
    a: "As APIs do DRA chegaram a GA no Kubernetes v1.34. A documentação do NVIDIA DRA Driver for GPUs (v0.4.1) com o GPU Operator exige Kubernetes v1.34.2 ou superior e driver NVIDIA 580 ou mais recente."
  - q: "Time-slicing de GPU no Kubernetes isola a memória entre pods?"
    a: "Não. Segundo a NVIDIA, no time-slicing não há isolamento de memória nem de falhas entre réplicas. Para isolamento no hardware, use MIG em GPUs compatíveis."
---

# Kubernetes com GPU para IA: GPU Operator e DRA na prática

Para rodar IA em Kubernetes com GPU, cada nó precisa de driver NVIDIA, container toolkit e um mecanismo que anuncie as GPUs ao agendador; o NVIDIA GPU Operator instala e mantém tudo isso automaticamente. A alocação pode ser feita pelo device plugin tradicional (`nvidia.com/gpu`) ou pelo Dynamic Resource Allocation (DRA), cujas APIs chegaram a GA no Kubernetes v1.34 e permitem pedir GPUs por atributo, compartilhá-las e reconfigurá-las. O hardware certo continua sendo definido pela carga: modelo, precisão, contexto e usuários simultâneos.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O **NVIDIA GPU Operator** automatiza driver, NVIDIA Container Toolkit, device plugin, GPU Feature Discovery, DCGM Exporter e MIG Manager nos nós com GPU.
- O **device plugin** trata GPU como contador inteiro; o **DRA** permite selecionar GPU por atributos (modelo, memória), compartilhar uma alocação e usar MIG por DeviceClass.
- O driver DRA da NVIDIA exige **Kubernetes v1.34.2+** e **driver 580+**, segundo a documentação do GPU Operator 26.3.
- **Time-slicing** aumenta o número de pods por GPU, mas sem isolamento de memória nem de falhas; para isolamento, use **MIG**.
- Kubernetes é a base natural para **inferência e APIs de modelos**; para treino distribuído em lote, compare com Slurm antes de decidir.

## Por que usar Kubernetes com GPU para IA?

A maioria das empresas começa a IA por inferência: um chatbot interno, RAG sobre documentos, um copiloto de código. São serviços que ficam no ar o dia todo, precisam de réplicas, atualização sem parada e recuperação automática de falhas. É exatamente o que o Kubernetes faz bem. Para filas de jobs de treinamento em vários nós, o Slurm ainda tem vantagens, como mostramos em [Slurm ou Kubernetes para cluster de GPU](https://blog.tyar.com.br/slurm-ou-kubernetes-cluster-gpu/).

O problema é que o Kubernetes, sozinho, não sabe nada sobre GPUs. Um nó com quatro placas aparece para o cluster como um servidor comum até que três camadas estejam instaladas e alinhadas: driver, runtime de containers com suporte a GPU e um componente que anuncie as GPUs ao agendador. Manter isso manualmente em vários nós, a cada atualização de kernel ou de driver, é a principal fonte de incidentes em clusters de GPU.

## O que o NVIDIA GPU Operator instala

Segundo a NVIDIA, o GPU Operator "usa o framework de operadores do Kubernetes para automatizar o gerenciamento de todos os componentes de software NVIDIA necessários para provisionar GPU". Na prática, ele implanta e mantém:

| Componente | Função |
|---|---|
| Driver NVIDIA (em container) | Habilita CUDA no nó sem instalar o driver manualmente no sistema operacional |
| NVIDIA Container Toolkit | Permite que os containers enxerguem e usem a GPU |
| Device plugin | Anuncia as GPUs ao Kubernetes como recurso `nvidia.com/gpu` |
| GPU Feature Discovery (GFD) | Rotula os nós com modelo, memória e recursos da GPU |
| DCGM e DCGM Exporter | Coletam métricas de uso, memória, temperatura e erros para Prometheus |
| MIG Manager | Aplica perfis de particionamento MIG em GPUs compatíveis |
| Validator | Verifica se a pilha de software está funcional no nó |

As métricas do DCGM Exporter são a base do que explicamos em [monitoramento de GPU em servidor de IA com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/). Sem elas, não dá para saber se as GPUs estão ociosas ou saturadas.

## Device plugin ou DRA: como o pod pede a GPU?

### Device plugin: GPU como contador

No modelo tradicional, o nó anuncia, por exemplo, `nvidia.com/gpu: 4`, e o pod pede `nvidia.com/gpu: 1`. É simples e funciona bem quando todas as GPUs do cluster são iguais. As limitações aparecem em clusters mistos: o pod não consegue dizer "quero uma GPU com pelo menos 48 GB" sem depender de rótulos e regras de afinidade montados à mão.

### DRA: GPU por atributo e capacidade

O Dynamic Resource Allocation é, nas palavras da documentação da NVIDIA, um conceito do Kubernetes "para requisitar, configurar e compartilhar de forma flexível dispositivos especializados como GPUs". O blog oficial do Kubernetes registra que, na v1.34, muitas APIs do grupo `resource.k8s.io` foram promovidas a GA. O modelo foi inspirado no de storage:

- **DeviceClass**: categoria de dispositivo, papel parecido com o de uma StorageClass (o driver NVIDIA cria classes como `gpu.nvidia.com` e `mig.nvidia.com`).
- **ResourceSlice**: inventário de dispositivos de cada nó, publicado e atualizado pelo driver DRA.
- **ResourceClaim**: pedido de dispositivo que existe independentemente do pod e pode ser compartilhado por vários pods.
- **ResourceClaimTemplate**: modelo que gera um ResourceClaim para cada pod criado e o remove junto com o pod.

O ganho prático está na seleção. Com expressões CEL, um claim pode pedir uma GPU cuja memória seja maior que 20 GiB ou de um modelo específico, e ainda definir preferências em ordem (`firstAvailable`): tenta a GPU A, se não houver, aceita a B.

### O que muda com o driver DRA da NVIDIA

A documentação do GPU Operator 26.3 descreve o NVIDIA DRA Driver for GPUs v0.4.1 com dois tipos de recurso:

- **Alocação de GPU**, para compartilhamento controlado e reconfiguração dinâmica, que "substitui o método tradicional de alocação usado pelo NVIDIA Kubernetes Device Plugin". Por isso, a instalação desativa o device plugin (`devicePlugin.enabled=false`).
- **ComputeDomains**, abstração para Multi-Node NVLink seguro em sistemas Grace Blackwell como o HGX GB200 NVL72.

Pré-requisitos citados: Kubernetes v1.34.2 ou superior, driver NVIDIA 580 ou mais recente e o rótulo `nvidia.com/dra-kubelet-plugin=true` nos nós. Para conviver com cargas antigas que pedem `nvidia.com/gpu`, é preciso o feature gate `DRAExtendedResource`, ativado por padrão a partir do Kubernetes v1.36.0.

| Critério | Device plugin | DRA |
|---|---|---|
| Como o pod pede | Quantidade (`nvidia.com/gpu: 1`) | ResourceClaim com filtros CEL |
| Clusters com GPUs diferentes | Exige rótulos e afinidade manuais | Seleção nativa por modelo e memória |
| Compartilhar a mesma GPU entre pods | Via time-slicing configurado no nó | ResourceClaim compartilhado ou configuração por claim |
| MIG | Estratégias single/mixed | DeviceClass `mig.nvidia.com` |
| Maturidade | Padrão consolidado | APIs GA desde a v1.34; driver NVIDIA em evolução rápida |

Para um cluster novo de inferência com GPUs de modelos diferentes, o DRA tende a valer o esforço. Em um cluster homogêneo e estável, o device plugin ainda resolve.

## Compartilhar GPU: time-slicing ou MIG?

Ambientes com muitos desenvolvedores e cargas leves (notebooks, testes, modelos pequenos) desperdiçam GPU se cada pod ocupar uma placa inteira. Há dois caminhos:

- **Time-slicing**: o administrador define réplicas de uma GPU; em um nó com uma GPU, a configuração pode anunciar quatro recursos. A NVIDIA alerta que "não há isolamento de memória nem de falhas entre réplicas" e que pedir mais de uma réplica não garante mais capacidade de computação. Com time-slicing ativo, o DCGM Exporter também não associa métricas a containers.
- **MIG**: particiona a GPU no hardware, com memória e falhas isoladas. Detalhamos perfis e limites em [MIG NVIDIA: como dividir uma GPU entre usuários](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/).

Para serviços de produção com SLA, prefira GPUs inteiras ou MIG. Time-slicing é para desenvolvimento e cargas tolerantes.

## Como dimensionar os nós de GPU do cluster

O orquestrador não muda a conta de memória: o modelo e o KV cache precisam caber na GPU alocada ao pod. O que o Kubernetes acrescenta são decisões de arquitetura:

1. **Separe nós de controle e nós de GPU.** O plano de controle roda em servidores sem GPU; GPUs caras não devem hospedar etcd nem ingress.
2. **Padronize perfis de nó.** Grupos de nós iguais (por exemplo, 4 GPUs de 96 GB cada) simplificam agendamento, atualização e reposição.
3. **Dimensione réplicas pela concorrência.** O número de usuários por GPU depende do servidor de inferência; veja [quantos usuários um chatbot interno atende por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/) e [vLLM ou Ollama para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).
4. **Garanta NVMe local para os modelos.** Cada nova réplica precisa carregar dezenas de GB de pesos; disco lento atrasa o autoscaling.
5. **Planeje a rede.** Entre nós, a rede leva tráfego de usuários, de storage e, em treino distribuído, entre GPUs.

### Exemplo prático

Uma empresa quer servir um LLM de 32B em FP8 (cerca de 32 GB de pesos, pela regra de 1 byte por parâmetro) para várias áreas, mais um modelo de embeddings para RAG. Um ponto de partida razoável: dois nós de GPU idênticos, cada um com GPUs de 96 GB, para ter réplica em nós diferentes e manter o serviço no ar durante manutenção; um ResourceClaim por réplica de LLM pedindo GPU inteira; e o modelo de embeddings em uma partição MIG ou GPU menor. Os cientistas de dados prototipam fora do cluster, em uma [workstation para IA sob medida](https://workstations.tyar.com.br/), e só promovem ao Kubernetes o que vai para produção.

## Erros comuns

- **Instalar driver manualmente e depois o GPU Operator.** Os dois disputam o mesmo papel; defina um único responsável pelo driver.
- **Usar time-slicing em produção crítica.** Um pod que estoura a memória pode derrubar os vizinhos na mesma GPU.
- **Misturar GPUs diferentes sem DRA nem rótulos.** O agendador coloca um modelo de 70B na GPU de 24 GB e o pod falha.
- **Ativar o driver DRA sem desativar o device plugin.** A documentação da NVIDIA orienta desligá-lo para a alocação por DRA.
- **Não monitorar por pod.** Sem DCGM Exporter, ninguém sabe qual serviço consome as GPUs.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU e clusters para IA em empresas de todos os portes no Brasil, com mais de 25 anos de experiência, mais de 3.600 projetos e marcas homologadas. Na consultoria, partimos da carga (modelos, usuários, latência) para definir GPUs, perfis de nó, storage e rede, e entregamos o hardware pronto para receber o Kubernetes e o GPU Operator, com suporte pós-venda.

Conheça as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [Cluster](https://tyar.com.br/produtos/cluster) da Tyar.

---

**Fontes:**

- [NVIDIA – About the NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/)
- [NVIDIA – NVIDIA DRA Driver for GPUs (GPU Operator 26.3)](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.3/dra-intro-install.html)
- [NVIDIA – Time-Slicing GPUs in Kubernetes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html)
- [Kubernetes – v1.34: DRA has graduated to GA](https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/)
- [CNCF – Understanding Dynamic Resource Allocation in Kubernetes](https://www.cncf.io/blog/2026/07/01/understanding-dynamic-resource-allocation-in-kubernetes/)
- [DRA Driver for NVIDIA GPUs – kubernetes-sigs](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/)
