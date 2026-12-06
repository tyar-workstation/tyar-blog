---
title: "Lustre ou BeeGFS: qual sistema de arquivos paralelo usar?"
slug: "lustre-ou-beegfs-sistema-de-arquivos-paralelo"
description: "Lustre ou BeeGFS no cluster HPC ou de GPUs: arquitetura, metadados, rede RDMA, licenças, alta disponibilidade e qual escolher pelo porte do projeto."
date: "2026-12-06"
author: "Equipe Tyar"
category: "Cluster"
tags: ["Lustre", "BeeGFS", "sistema de arquivos paralelo", "cluster HPC", "BeeOND", "RDMA", "LNet"]
focus_keyword: "Lustre ou BeeGFS"
link_terms: ["sistema de arquivos paralelo", "BeeGFS", "Lustre", "BeeOND"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/cluster"
faq:
  - q: "Qual a diferença principal entre Lustre e BeeGFS?"
    a: "Os dois distribuem dados e metadados entre vários servidores e são acessados como um sistema de arquivos POSIX. O Lustre foi feito para as maiores instalações do mundo e tem mais componentes para operar; o BeeGFS é mais simples de instalar, permite rodar todos os serviços nas mesmas máquinas e se adapta bem a clusters pequenos e médios."
  - q: "O BeeGFS é gratuito?"
    a: "Existe uma Community Edition gratuita, mas desde a série 8 o uso depende de licença: sem nenhuma licença instalada, o número de clientes fica limitado a cinco. Recursos como storage pools no BeeOND e ACLs NFSv4 exigem a Enterprise Edition, usada sob contrato de suporte."
  - q: "Lustre e BeeGFS funcionam com InfiniBand e RoCE?"
    a: "Sim. O Lustre usa a camada de rede LNet, que suporta Ethernet, InfiniBand e Omni-Path, com roteamento e multi-rail. O BeeGFS suporta RDMA via InfiniBand, RoCE e Omni-Path, ativado por padrão nos clientes da versão 8."
  - q: "Preciso de sistema de arquivos paralelo em um cluster pequeno?"
    a: "Não necessariamente. Com poucos nós e datasets que cabem em NVMe local, um NAS bem dimensionado costuma bastar. O sistema de arquivos paralelo passa a compensar quando vários nós leem e gravam os mesmos dados ao mesmo tempo e um único servidor de arquivos vira gargalo."
---

# Lustre ou BeeGFS: qual sistema de arquivos paralelo usar?

Lustre e BeeGFS resolvem o mesmo problema: fazer dezenas ou milhares de nós lerem e gravarem os mesmos arquivos ao mesmo tempo sem que um único servidor vire gargalo. Em regra, o Lustre faz sentido em instalações grandes, com equipe dedicada e necessidade de escalar a centenas de petabytes; o BeeGFS costuma ser a escolha mais prática para clusters pequenos e médios, em que simplicidade de instalação e operação pesa mais. A decisão depende de escala, equipe, licenciamento e do padrão de I/O das aplicações.

## Resumo rápido

- Os dois separam **metadados** (nomes, diretórios, permissões) de **dados** (conteúdo dos arquivos) e espalham os arquivos em vários servidores por *striping*.
- **Lustre**: arquitetura com MGS, MDS/MDT, OSS/OST e rede LNet; limite teórico de 512 PB por sistema de arquivos com ldiskfs e escala para milhares de clientes.
- **BeeGFS**: serviços de gerenciamento, metadados, storage e cliente que podem rodar nas mesmas máquinas; instalação mais simples e modo BeeOND para storage temporário por job.
- **Licença** pesa: o BeeGFS 8 limita a cinco clientes sem licença instalada; o Lustre é open source, sem limite de clientes.
- Ambos suportam RDMA (InfiniBand, RoCE, Omni-Path), o que torna a rede tão importante quanto o storage.

## O que é um sistema de arquivos paralelo e quando ele é necessário?

Num NAS tradicional, todos os clientes falam com um único servidor (ou par de servidores). Quando 20 nós de um cluster de simulação ou 8 servidores de GPU leem o mesmo dataset, esse servidor satura antes dos discos. Um sistema de arquivos paralelo divide cada arquivo em blocos distribuídos entre vários servidores de storage, e o cliente lê desses servidores ao mesmo tempo. A banda agregada cresce à medida que se adicionam servidores.

Se você ainda está avaliando a necessidade, vale comparar com as arquiteturas tradicionais descritas em [NAS ou SAN: qual storage escolher](https://blog.tyar.com.br/nas-ou-san-qual-storage-escolher-empresa/). Em projetos de IA, o tema aparece no [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/) e no artigo sobre [como dimensionar storage para IA](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/), que trata de throughput de leitura e checkpoints.

## Como o Lustre funciona?

Segundo a documentação do projeto, o Lustre tem cinco componentes:

| Componente | Função |
|---|---|
| MGS / MGT | Guarda a configuração do sistema de arquivos |
| MDS / MDT | Serve e armazena os metadados (namespace) |
| OSS / OST | Serve e armazena os dados dos arquivos |
| Clientes | Montam o sistema de arquivos como POSIX |
| LNet | Camada de rede: Ethernet, InfiniBand e Omni-Path, com roteamento e multi-rail |

Os limites publicados no wiki do Lustre mostram a escala para a qual ele foi projetado: até 512 PB por sistema de arquivos com ldiskfs (8 EB teóricos com ZFS), até 2.000 OSTs por arquivo em *striping* e até 4 bilhões de arquivos por MDT com ldiskfs. É possível usar vários MDTs, colocando subdiretórios ou diretórios grandes em MDTs diferentes para distribuir a carga de metadados. O wiki cita instalações com mais de 50 PB utilizáveis e throughput acima de 1 TB/s.

A contrapartida é operacional: Lustre exige kernel e módulos compatíveis nos servidores e clientes, configuração de LNet e, para alta disponibilidade, pares de servidores com failover. Na arquitetura de referência da NetApp para IA, por exemplo, cada bloco de construção tem dois servidores OSS/MDS em par de HA com Pacemaker/Corosync, e cada cluster de HA fica limitado a cinco blocos (dez servidores). As versões atuais são a 2.15 (LTS) e a 2.17.

## Como o BeeGFS funciona?

O BeeGFS, desenvolvido pela ThinkParQ (spin-off do Fraunhofer), tem papéis parecidos com nomes mais simples:

| Serviço | Função |
|---|---|
| Management | Registro e "cão de guarda" de clientes e servidores; fora do caminho dos dados |
| Metadata | Metadados, distribuídos por diretório entre os servidores |
| Storage | Dados dos arquivos, em *chunks* distribuídos entre targets |
| Client | Módulo de kernel que monta o sistema de arquivos |

Dois pontos diferenciam o BeeGFS na prática. Primeiro, a documentação permite **rodar qualquer combinação de serviços nas mesmas máquinas**, inclusive no modo convergente, sem servidores de storage dedicados. Isso reduz o número de servidores num cluster pequeno. Segundo, o **BeeOND** (BeeGFS On Demand) cria um sistema de arquivos temporário durante um job, usando os SSDs internos dos nós de computação, e o desfaz ao final. É útil como área de *scratch* rápida para jobs que geram muitos arquivos intermediários.

Para alta disponibilidade, o BeeGFS usa **buddy mirroring**: pares de targets de storage ou de servidores de metadados com replicação síncrona e failover automático. A própria documentação lembra que espelhamento não substitui backup.

## Lustre ou BeeGFS: comparação direta

| Critério | Lustre | BeeGFS |
|---|---|---|
| Escala típica | Grandes centros de HPC, centenas de PB | Clusters pequenos a grandes; forte em pequenos e médios |
| Complexidade | Maior: MGS, MDS, OSS, LNet, HA com Pacemaker | Menor: serviços podem ser combinados nas mesmas máquinas |
| Metadados | Um ou vários MDTs | Distribuídos por diretório entre servidores |
| Alta disponibilidade | Pares de servidores com failover sobre storage compartilhado | Buddy mirroring (replicação síncrona) |
| Rede | LNet: Ethernet, InfiniBand, Omni-Path, multi-rail | TCP e RDMA (InfiniBand, RoCE, Omni-Path) |
| Storage temporário por job | Não tem equivalente nativo direto | BeeOND |
| Licença | Open source | Community gratuita com licença; Enterprise sob contrato de suporte |

## O que mudou no licenciamento do BeeGFS 8

Este ponto pega muita gente que conhece versões antigas. As notas da versão 8.4 dizem que, **sem nenhuma licença instalada, o número de clientes fica limitado a cinco**; qualquer licença (inclusive a Community, gratuita) remove o limite. O BeeOND passou a exigir licença Community ou Enterprise para iniciar, e a licença Community limita o BeeOND a cinco nós contribuindo com storage. Storage pools no BeeOND e ACLs no estilo NFSv4 são recursos Enterprise. Na Wikipedia, o servidor aparece como proprietário e o cliente como GPL v2.

Na prática: o BeeGFS continua acessível, mas o projeto precisa prever a licença correta desde o início, sobretudo se o cluster vai crescer ou usar BeeOND em muitos nós.

## Exemplos de dimensionamento

**Cluster de CFD com 8 nós de computação.** Os casos transientes gravam resultados e checkpoints com frequência, mas a escala é modesta. Um BeeGFS com 2 servidores rodando metadados e storage em buddy mirroring, NVMe e rede InfiniBand ou RoCE costuma atender. Os critérios de nós, licenças e rede estão em [cluster HPC para CFD com Ansys Fluent](https://blog.tyar.com.br/cluster-hpc-para-cfd-como-dimensionar-ansys-fluent/).

**Cluster de GPUs com 4 a 8 servidores para treino.** O que manda é a banda de leitura agregada e a escrita de checkpoints. Os dois sistemas atendem; BeeGFS tende a ser mais simples de operar, e o BeeOND pode usar o NVMe local dos servidores de GPU como *scratch*. A escolha da interconexão é decisiva; veja [InfiniBand ou Ethernet para cluster HPC e IA](https://blog.tyar.com.br/infiniband-ou-ethernet-para-cluster-hpc-e-ia/).

**Centro de pesquisa com centenas de nós e vários PB.** Aqui o Lustre mostra suas vantagens de escala, com múltiplos MDTs e blocos de construção HA. Exige equipe que conheça a operação ou contrato de suporte.

Em todos os casos, o sistema de arquivos precisa conversar com o agendador de jobs. Se o cluster ainda não tem um, compare as opções em [Slurm ou Kubernetes para cluster de GPU](https://blog.tyar.com.br/slurm-ou-kubernetes-cluster-gpu/). E as estações dos usuários também entram na conta: quem pré-processa dados ou analisa resultados localmente precisa de uma [workstation sob medida para HPC e IA](https://workstations.tyar.com.br/) com rede compatível com o cluster.

## Erros comuns

- **Adotar sistema de arquivos paralelo sem necessidade.** Com 2 ou 3 nós e dados que cabem em NVMe local, um NAS rápido é mais simples e barato.
- **Subdimensionar metadados.** Aplicações que criam milhões de arquivos pequenos saturam o MDS/servidor de metadados antes dos discos. Use NVMe para metadados e avalie mais de um servidor.
- **Ignorar a rede.** Sem RDMA e banda adequada, o ganho de paralelismo não chega aos clientes.
- **Confundir espelhamento com backup.** Buddy mirroring e failover protegem contra falha de hardware, não contra exclusão ou ransomware.
- **Não prever a licença do BeeGFS 8.** Um cluster que passa de cinco clientes sem licença instalada para de crescer.
- **Esquecer o *striping*.** Padrões de distribuição valem só para arquivos novos; defina por diretório de acordo com o tamanho dos arquivos.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a clusters, servidores e storage de alta performance para empresas de todos os portes no Brasil, com mais de 25 anos de experiência e mais de 3.600 projetos. A consultoria começa no primeiro contato: levantamos o padrão de I/O das aplicações, o número de nós e a rede para indicar se o projeto precisa de um sistema de arquivos paralelo e qual arquitetura faz mais sentido, com marcas homologadas e suporte pós-venda.

👉 Conheça as soluções de [Cluster da Tyar](https://tyar.com.br/produtos/cluster) e de [Storage](https://tyar.com.br/produtos/storage).

---

**Fontes:**

- [Lustre Wiki – Introduction to Lustre](https://wiki.lustre.org/Introduction_to_Lustre)
- [Lustre Wiki – Main Page](https://wiki.lustre.org/Main_Page)
- [BeeGFS Documentation – Architecture overview](https://doc.beegfs.io/latest/architecture/overview.html)
- [BeeGFS Documentation – BeeOND](https://doc.beegfs.io/latest/advanced_topics/beeond.html)
- [BeeGFS Documentation – RDMA support](https://doc.beegfs.io/latest/advanced_topics/rdma_support.html)
- [BeeGFS – Release Notes 8.4](https://doc.beegfs.io/latest/release_notes.html)
- [Wikipedia – BeeGFS](https://en.wikipedia.org/wiki/BeeGFS)
- [NetApp – Lustre architecture for AI on E-Series](https://docs.netapp.com/us-en/netapp-solutions-ai/infra/ai-eseries-lustre-architecture.html)
