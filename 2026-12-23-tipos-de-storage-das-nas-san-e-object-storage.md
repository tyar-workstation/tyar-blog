---
title: "Tipos de storage: DAS, NAS, SAN e object storage"
slug: "tipos-de-storage-das-nas-san-e-object-storage"
description: "Conheça os tipos de storage (DAS, NAS, SAN e object storage): como cada um acessa os dados, protocolos, prós, contras e qual usar em cada caso."
date: "2026-12-23"
author: "Equipe Tyar"
category: "Storage"
tags: ["tipos de storage", "DAS", "NAS", "SAN", "object storage", "armazenamento em bloco", "S3"]
focus_keyword: "tipos de storage"
link_terms: ["tipos de storage", "DAS, NAS e SAN", "armazenamento em bloco, arquivo e objeto"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/storage"
faq:
  - q: "Quais são os principais tipos de storage corporativo?"
    a: "São quatro: DAS (disco ligado direto ao servidor), NAS (storage de arquivos na rede Ethernet, via NFS ou SMB), SAN (rede dedicada que entrega volumes em bloco via iSCSI, Fibre Channel ou NVMe-oF) e object storage (objetos com metadados acessados por API HTTP, normalmente compatível com S3)."
  - q: "Qual a diferença entre armazenamento em bloco, arquivo e objeto?"
    a: "Bloco divide os dados em blocos de tamanho fixo e é o mais rápido, usado por bancos de dados e VMs. Arquivo organiza em pastas e permite compartilhamento entre usuários. Objeto guarda cada item com metadados e um identificador único num espaço plano, escala muito e é acessado por API."
  - q: "Object storage substitui NAS ou SAN?"
    a: "Não em todas as cargas. Object storage é ótimo para backup, arquivo, data lake e grandes volumes de dados não estruturados, mas tem latência maior e normalmente exige reescrever o objeto inteiro para alterá-lo. Bancos transacionais e VMs continuam em bloco (SAN ou DAS)."
  - q: "DAS ainda faz sentido em empresa?"
    a: "Sim. Para um único servidor ou aplicação, DAS com SSD NVMe oferece baixa latência e custo menor. A limitação é que a capacidade não é compartilhada com outros servidores e há menos recursos centralizados como snapshots e replicação."
---

# Tipos de storage: DAS, NAS, SAN e object storage

Os quatro tipos de storage usados em empresas são DAS (disco conectado direto ao servidor), NAS (storage de arquivos compartilhado pela rede), SAN (rede dedicada que entrega volumes em bloco) e object storage (objetos com metadados acessados por API, geralmente S3). Bancos de dados e VMs pedem bloco, pastas compartilhadas pedem arquivo e backup, arquivo morto e data lake ficam melhor em objeto.

## Resumo rápido

- **DAS**: disco interno ou gaveta externa ligada a um servidor só; baixa latência, barato, mas sem compartilhamento.
- **NAS**: armazenamento de arquivos na rede Ethernet via NFS e SMB; ideal para pastas de usuários, mídia e alvo de backup.
- **SAN**: rede dedicada que entrega volumes em bloco via iSCSI, Fibre Channel ou NVMe-oF; padrão para bancos de dados, virtualização e alta disponibilidade.
- **Object storage**: espaço plano de objetos com metadados, acessado por API HTTP (S3); escala para petabytes e é a base de backup imutável e data lakes.
- Na prática, a maioria das empresas combina dois ou três tipos, e muitos equipamentos atuais são unificados (bloco + arquivo + objeto no mesmo sistema).

## Bloco, arquivo e objeto: a diferença que define tudo

Cada tipo de storage entrega uma de três formas de acesso aos dados.

| Forma de acesso | Como organiza os dados | Protocolos típicos | Pontos fortes | Limitações |
|---|---|---|---|---|
| **Bloco** | Divide a mídia em blocos de tamanho igual; o sistema operacional monta o volume como se fosse um disco local | SAS, SATA, NVMe (local); iSCSI, Fibre Channel, NVMe-oF (rede) | Menor latência e menor overhead | Pouco metadado; compartilhar o mesmo volume entre servidores exige sistema de arquivos de cluster |
| **Arquivo** | Pastas e arquivos em hierarquia | NFS (Linux), SMB (Windows) | Compartilhamento entre usuários, familiar, fácil de gerenciar | Gargalos com muitos IOPS ou arquivos muito grandes; escala limitada nos modelos scale-up |
| **Objeto** | Espaço plano, sem diretórios; cada objeto tem dados, metadados e um identificador único | API HTTP/REST, com S3 como padrão de fato | Escala praticamente ilimitada, metadados ricos, redundância e replicação nativas | Latência maior; alterar um objeto normalmente exige regravá-lo inteiro |

A SNIA define object storage como o armazenamento de conjuntos de dados "como itens únicos, identificáveis e indivisíveis", sem estrutura de diretórios, acessados por APIs simples de criar, ler, apagar e buscar metadados, como o Amazon S3, que funcionam sobre HTTP.

## O que é DAS e quando usar?

DAS (Direct Attached Storage) é o armazenamento ligado diretamente ao servidor ou à workstation: os SSDs e HDDs internos ou uma gaveta externa (JBOD) conectada por SAS. Não passa pela rede, então normalmente não é compartilhado entre servidores. O acesso é em bloco, e nos servidores atuais o protocolo preferido é o NVMe.

**Vantagens:** é simples de instalar e expandir, barato, tem baixa latência e isola os dados de uma aplicação (útil em requisitos de conformidade).

**Desvantagens:** não há gerenciamento central, sobra capacidade ociosa em um servidor enquanto outro está cheio e faltam recursos avançados como replicação e snapshots entre equipamentos.

**Onde se encaixa:** filiais e escritórios pequenos, um servidor dedicado a uma aplicação, nós de cluster que usam discos locais e workstations que trabalham com arquivos pesados. A proteção contra falha de disco é feita por RAID; veja [qual nível de RAID escolher em cada cenário](https://blog.tyar.com.br/raid-0-1-5-6-10-qual-escolher/). E na hora de escolher os discos, a diferença entre [SSD enterprise e SSD comum em servidor](https://blog.tyar.com.br/ssd-enterprise-ou-ssd-comum-para-servidor/) pesa tanto quanto o tipo de storage.

## O que é NAS e quando usar?

NAS (Network Attached Storage) é um equipamento dedicado a armazenar arquivos que se conecta à rede Ethernet e entrega pastas compartilhadas por NFS (Linux) e SMB (Windows). Os usuários e servidores enxergam diretórios, não discos.

**Vantagens:** custo menor que SAN, gerenciamento simples, backup centralizado e colaboração em pastas compartilhadas.

**Desvantagens:** desempenho inferior a SAN e DAS em cargas transacionais, limites do sistema de arquivos e impacto no tráfego da LAN se a rede não for separada. Aplicações que esperam acesso em bloco tendem a performar mal sobre arquivo.

**Escalabilidade:** um NAS scale-up cresce até o limite da controladora; um NAS scale-out agrega nós em cluster e cresce em capacidade e desempenho juntos.

**Onde se encaixa:** pastas de departamentos, projetos de engenharia e arquitetura, produção de vídeo, repositório de backup e algumas cargas de VDI e VMs. Para cargas de HPC e IA com muitos clientes lendo ao mesmo tempo, o passo seguinte ao NAS é um sistema de arquivos paralelo, tema do comparativo [Lustre ou BeeGFS](https://blog.tyar.com.br/lustre-ou-beegfs-sistema-de-arquivos-paralelo/).

## O que é SAN e quando usar?

SAN (Storage Area Network) é uma rede de alta velocidade dedicada ao armazenamento, que apresenta volumes (LUNs) em bloco a vários servidores. Para o sistema operacional, cada volume parece um disco local. Os protocolos clássicos são Fibre Channel e iSCSI (sobre Ethernet); o NVMe over Fabrics (NVMe-oF), com RDMA, reduz a latência e aproxima o desempenho da SAN ao de um NVMe local.

**Vantagens:** alto desempenho, capacidade compartilhada em pool, alta disponibilidade (controladoras redundantes e múltiplos caminhos), snapshots e replicação para recuperação de desastres, sem consumir banda da LAN.

**Desvantagens:** custo maior (array, switches, HBAs), rede especializada e necessidade de conhecimento técnico, sobretudo em Fibre Channel. Em ambientes pequenos costuma ser exagero.

**Onde se encaixa:** bancos de dados transacionais, clusters de virtualização (VMware, Hyper-V, Proxmox) e aplicações que não podem parar. A escolha de protocolo está detalhada em [storage SAN para empresas: iSCSI, Fibre Channel ou NVMe-oF](https://blog.tyar.com.br/storage-san-para-empresas-iscsi-fibre-channel-ou-nvme-of/), e o confronto direto com NAS em [NAS ou SAN: qual storage escolher](https://blog.tyar.com.br/nas-ou-san-qual-storage-escolher-empresa/).

## O que é object storage e quando usar?

Object storage guarda cada dado como um objeto com três partes: o conteúdo, os metadados e uma chave única. Não existem pastas de verdade; o espaço é plano e o acesso é feito por API HTTP (PUT, GET, DELETE), com o S3 como padrão de fato. Ceph, MinIO e OpenStack Swift são opções de código aberto compatíveis com S3 para montar object storage on-premise.

**Vantagens:** escala de terabytes a petabytes adicionando nós, redundância e replicação entre sites nativas, metadados pesquisáveis e integração direta com aplicações modernas e softwares de backup.

**Desvantagens:** latência maior que bloco e arquivo, alteração parcial de objetos geralmente não é suportada e, na nuvem, há custo para tirar os dados (saída) e dificuldade de migração.

**Onde se encaixa:** backup e recuperação de desastres, arquivamento de longo prazo, data lakes, conteúdo de mídia, dados de IoT e datasets de IA. Com Object Lock, vira base de backup imutável contra ransomware; veja [storage de objetos S3 on-premise com Object Lock](https://blog.tyar.com.br/storage-de-objetos-s3-on-premise-com-object-lock/) e, se a dúvida for contratar na nuvem ou ter em casa, [object storage S3 no Brasil: contratar ou on-premise](https://blog.tyar.com.br/object-storage-s3-no-brasil-contratar-ou-on-premise/).

## Comparativo dos tipos de storage

| | DAS | NAS | SAN | Object storage |
|---|---|---|---|---|
| Acesso | Bloco | Arquivo | Bloco | Objeto |
| Conexão | Interna, SAS ou NVMe | Ethernet (NFS, SMB) | Fibre Channel, iSCSI, NVMe-oF | Ethernet (HTTP/S3) |
| Compartilhamento | Um servidor | Muitos usuários e servidores | Muitos servidores (volumes) | Muitas aplicações, multisite |
| Latência | Muito baixa | Média | Baixa | Mais alta |
| Escalabilidade | Limitada ao servidor | Média (scale-up) a alta (scale-out) | Alta, até o limite do array | Muito alta |
| Complexidade | Baixa | Baixa | Alta | Média |
| Uso típico | Servidor único, workstation, nós de cluster | Pastas, mídia, backup | Bancos, virtualização, alta disponibilidade | Backup, arquivo, data lake, IA |

## Qual tipo de storage usar em cada carga de trabalho?

Alguns exemplos práticos de dimensionamento por cenário:

- **Escritório de arquitetura com 30 usuários:** NAS com SMB para os projetos, mais uma cópia de backup em object storage com Object Lock. As workstations usam SSD NVMe local (DAS) para cache e arquivos de trabalho.
- **Cluster de virtualização com três hosts:** SAN iSCSI ou NVMe-oF com controladoras redundantes, ou armazenamento definido por software sobre discos locais (como Ceph em um cluster Proxmox).
- **ERP com banco SQL Server:** volume em bloco de baixa latência, em SAN all-flash ou em DAS NVMe se for servidor único.
- **Produtora de vídeo:** NAS de alto desempenho (ou scale-out) na rede de 25 GbE ou mais, com arquivamento em object storage.
- **Projeto de IA:** dados brutos em object storage, camada quente em NVMe ou sistema de arquivos paralelo perto das GPUs; o passo a passo está em [como dimensionar storage para IA](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).

Dentro de cada tipo ainda há a decisão de mídia. Um NAS ou uma SAN podem ser só flash ou combinar SSD e HDD; a comparação está em [storage all-flash ou híbrido](https://blog.tyar.com.br/storage-all-flash-ou-hibrido-qual-escolher/). E quando o gargalo é a estação de trabalho e não o servidor, o caminho é uma [workstation sob medida com SSD NVMe dimensionado para o seu fluxo](https://workstations.tyar.com.br/), que funciona como DAS de alto desempenho para o usuário.

## Erros comuns na escolha do storage

1. **Colocar banco de dados em compartilhamento de arquivos.** Cargas transacionais pedem bloco; sobre NFS ou SMB, a latência e o travamento de arquivos viram gargalo.
2. **Comprar SAN para um servidor só.** Se não há compartilhamento nem alta disponibilidade envolvida, DAS com NVMe entrega desempenho similar por bem menos.
3. **Usar o mesmo NAS como produção e backup.** Backup precisa ficar em outro equipamento, de preferência imutável e fora do site.
4. **Ignorar a rede.** NAS e iSCSI dividindo a mesma LAN dos usuários derrubam o desempenho de ambos; separe VLANs ou switches.
5. **Esperar desempenho de bloco do object storage.** Objeto é para volume e durabilidade, não para VMs ou bancos.
6. **Dimensionar só pela capacidade bruta.** RAID, erasure coding e espaço livre reduzem a capacidade útil; confira [como calcular a capacidade útil do storage](https://blog.tyar.com.br/capacidade-util-de-storage-como-calcular/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a storage para empresas de todos os portes, de servidores com DAS NVMe a soluções de NAS, SAN e object storage com marcas homologadas. São mais de 25 anos de experiência e mais de 3.600 projetos, com consultoria desde o primeiro contato para mapear as cargas de trabalho e definir o tipo de storage certo para cada uma. Conheça as soluções de [Storage](https://tyar.com.br/produtos/storage) e de [Servidores](https://tyar.com.br/produtos/servidores) da Tyar.

---

**Fontes:**

- [TechTarget: NAS vs. SAN vs. DAS — key differences and best use cases](https://www.techtarget.com/it-infrastructure/answer/NAS-vs-SAN-vs-DAS-Key-differences-and-best-use-cases)
- [TechTarget: Block vs. file vs. object storage — differences explained](https://www.techtarget.com/it-infrastructure/tip/Block-vs-file-vs-object-storage-Differences-explained)
- [SNIA: What is Object Storage?](https://snia.org/education/what-is-object-storage)
- [IBM: What is object storage?](https://www.ibm.com/think/topics/object-storage)
