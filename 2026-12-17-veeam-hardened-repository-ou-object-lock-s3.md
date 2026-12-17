---
title: "Veeam Hardened Repository ou Object Lock S3: qual escolher?"
slug: "veeam-hardened-repository-ou-object-lock-s3"
description: "Hardened Repository Linux ou bucket S3 com Object Lock no Veeam: diferenças de segurança, espaço, restore, hardware e quando combinar os dois."
date: "2026-12-17"
author: "Equipe Tyar"
category: "Storage"
tags: ["Veeam Hardened Repository", "S3 Object Lock", "hardened repository vs object lock", "backup imutável", "XFS Fast Clone", "regra 3-2-1-1-0", "repositório Veeam"]
focus_keyword: "hardened repository vs object lock"
link_terms: ["Veeam Hardened Repository", "hardened repository vs object lock", "repositório Linux imutável"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/storage"
faq:
  - q: "Qual é a diferença entre Veeam Hardened Repository e Object Lock?"
    a: "O Hardened Repository é um servidor Linux com disco em bloco em que o Veeam marca os arquivos de backup como imutáveis no sistema de arquivos. O Object Lock é um recurso da API S3: o próprio storage de objetos recusa apagar ou sobrescrever cada versão de objeto até o fim da retenção."
  - q: "Qual dos dois ocupa menos espaço?"
    a: "Depende da versão do Veeam e da retenção. O XFS com reflink permite Fast Clone em fulls sintéticos; o object storage guarda blocos em objetos e, segundo a documentação do Veeam, preserva dados imutáveis conforme o mecanismo Block Generation. Simule os dois cenários na calculadora oficial com a sua retenção."
  - q: "Qual período de imutabilidade o Veeam aceita em object storage?"
    a: "De 1 dia (mínimo) a 999 dias (máximo), segundo a documentação do Veeam Backup & Replication para repositórios de object storage."
  - q: "Posso usar os dois ao mesmo tempo?"
    a: "Sim, e é a combinação mais comum: Hardened Repository local para restauração rápida e cópia em bucket S3 com Object Lock em outro site ou na nuvem, cobrindo a cópia fora do local e a cópia imutável da regra 3-2-1-1-0."
  - q: "O Hardened Repository pode ser uma máquina virtual?"
    a: "A Veeam recomenda servidor físico com discos internos para reduzir a superfície de ataque. Uma VM depende do hipervisor, que vira mais um ponto de ataque capaz de apagar o disco virtual inteiro."
---

# Veeam Hardened Repository ou Object Lock S3: qual escolher?

Use o **Veeam Hardened Repository** quando a prioridade é restaurar rápido no próprio site, com o melhor custo por TB em servidor com discos internos. Use **S3 com Object Lock** quando a trava precisa ficar no próprio storage, independente do sistema operacional de um servidor, ou quando a cópia vai para outro site ou nuvem. Na maioria das empresas a resposta certa é usar os dois: hardened local e Object Lock como segunda cópia imutável.

## Resumo rápido

- **Hardened Repository**: servidor Linux físico com disco em bloco; o Veeam grava os arquivos com atributo de imutabilidade. Restore na velocidade do disco local.
- **Object Lock**: recurso da API S3 que aplica WORM por versão de objeto; em **modo compliance**, nem o root apaga antes do prazo.
- No Veeam, a imutabilidade em object storage vai de **1 a 999 dias**; no Hardened Repository, o padrão de referência da v11 era **7 dias**.
- Espaço: XFS com reflink faz Fast Clone de fulls sintéticos; em object storage, o Veeam preserva blocos conforme o **Block Generation**. A diferença real depende da versão e da retenção.
- Segurança do hardened depende do isolamento do servidor; a do Object Lock depende do modo de retenção e de o storage ser homologado.

Este artigo faz parte da série sobre backup contra ransomware. Para o panorama das três formas de imutabilidade (hardened, Object Lock e mídia offline) e a regra 3-2-1-1-0, veja [backup imutável: como montar o storage contra ransomware](https://blog.tyar.com.br/backup-imutavel-storage-contra-ransomware/).

## Como cada um garante a imutabilidade?

### Hardened Repository (Linux + XFS)

É um servidor Linux dedicado que recebe os backups em disco em bloco. Segundo a Veeam, o repositório grava os arquivos com atributos de imutabilidade, o que impede até o administrador de backup de apagá-los antes do prazo. O serviço que controla a imutabilidade é o Veeam Data Mover/Transport Service (veeamtransport), que roda como usuário não root na porta 6162.

Pontos que vêm da documentação e do blog da Veeam:

- **Servidor físico com armazenamento local ou SAN**, distribuição Linux 64 bits com suporte ao comando `chattr`, e XFS recomendado por causa do *block cloning* (Fast Clone).
- **Tipo de cadeia**: forward incremental com full sintético ou ativo periódico; backup copy jobs precisam de pontos GFS.
- **Credenciais**: a Veeam recomenda credenciais de uso único e autenticação por certificado, com SSH desabilitado. Em repositórios instalados com a ISO do Veeam Infrastructure Appliance (v13), a autenticação por certificado é obrigatória e o SSH não pode ser usado.

### Object Lock (S3 on-premise ou nuvem)

Aqui a trava não está no sistema operacional de um servidor, e sim na API do storage. Cada versão de objeto fica em WORM até o fim da retenção. Pela documentação da AWS, o bucket precisa de versionamento; no **modo governance**, quem tem a permissão `s3:BypassGovernanceRetention` consegue remover a trava; no **modo compliance**, ninguém apaga nem encurta o prazo, incluindo o root. Os detalhes de MinIO, Ceph e erasure coding estão em [armazenamento de objetos imutável: S3 on-premise com Object Lock](https://blog.tyar.com.br/storage-de-objetos-s3-on-premise-com-object-lock/).

Requisitos do lado do Veeam (KB4241 e guia da NetApp para StorageGRID):

- Versionamento só é exigido quando o Object Lock está ativo; o endpoint precisa suportar AWS Signature v4.
- Na AWS, a imutabilidade só pode ser usada com **buckets novos**; no StorageGRID, o Object Lock precisa estar ativo na criação do bucket.
- O Veeam exige endpoint **somente HTTPS** e **consistência forte** no bucket.

## Hardened Repository vs Object Lock: comparação direta

| Critério | Hardened Repository | S3 com Object Lock |
|---|---|---|
| Onde fica a trava | Sistema de arquivos do servidor Linux | API do storage de objetos |
| Período no Veeam | Padrão de 7 dias (referência v11) | 1 a 999 dias |
| Ponto de ataque principal | Acesso ao servidor (SO, BMC, firmware) | Credenciais/configuração do storage; modo governance pode ser contornado |
| Economia de espaço | Fast Clone em XFS com reflink | Blocos em objetos; dados preservados conforme Block Generation |
| Restore | Velocidade do disco e da rede local | Local, se o object storage estiver no site; depende do link, se estiver fora |
| Escala | Servidor a servidor (scale-out por nós) | Nós do cluster de objetos ou capacidade da nuvem |
| Cópia fora do site | Não, por padrão | Natural, se o bucket estiver em outro site ou nuvem |
| Homologação | Distribuição Linux e versão do Veeam | Plataforma listada no Veeam Ready com imutabilidade |

Dois cuidados práticos com object storage: o tamanho de objeto e as exclusões. No guia da NetApp, o bloco padrão de 1 MB do Veeam gera objetos de cerca de 500 kB no full e 100–200 kB nos incrementais; com bloco de 4 MB, cerca de 2 MB no full e 700 kB a 1 MB nos incrementais. Como o erasure coding do StorageGRID exige objetos de pelo menos 200 kB, o bloco recomendado ali é de 4 MB. O Veeam também apaga em lotes de 1.000 objetos por requisição, o que precisa ser compatível com o limite de cada appliance.

## Qual ocupa menos espaço?

Não há resposta universal. Num caso publicado na comunidade Veeam (cerca de 100 VMs, 20 TB de origem, 3% de mudança diária, 30 dias mais GFS), o autor estimou cerca de 20–22 TB em XFS contra 24–26 TB em S3 com Object Lock para a mesma cadeia, e escolheu XFS hardened como primário e Object Lock como cópia secundária. Em comentário no mesmo post, um Veeam Vanguard afirma que, a partir da v13 e do novo Block Generation, a calculadora passou a mostrar economia de 5% a 7% para object storage em relação ao XFS. São estimativas de um cenário, não benchmark: simule os dois casos na calculadora oficial com a sua retenção e a versão que você vai instalar.

## Que hardware cada opção pede?

### Servidor para Hardened Repository

As boas práticas da Veeam para o hardened são bem específicas:

- **Servidor de alta densidade com discos internos**; ponto de partida sugerido de 2U com 12 discos de dados e 2 de sistema operacional.
- **Dados em RAID 6/60** (RAID 5/50 descartado), com pelo menos um hot spare, e **controladora com cache write-back protegido por bateria**. A diferença entre os dois níveis está em [RAID 6 ou RAID 60: quando usar](https://blog.tyar.com.br/raid-6-ou-raid-60-quando-usar/).
- **Sistema operacional em RAID 1** de cerca de 100 GB, de preferência SSD.
- **4 GB de RAM por núcleo**; configuração típica de dois processadores com 16 a 24 núcleos e 128 GB de RAM.
- **Rede redundante**: no mínimo 2 × 10 Gbit/s em dois switches. Copiar 10 TB leva 22h45 a 1 Gbit/s, 2h15 a 10 Gbit/s e menos de 14 minutos a 100 Gbit/s.
- **Gerência fora de banda** (iLO, iDRAC, XCC) com MFA, alertas de disco e firewall; Secure Boot ativo; saída de internet só para os servidores de atualização da distribuição.

Para o servidor de backup e os proxies que alimentam esse repositório, veja [como dimensionar o servidor para Veeam Backup](https://blog.tyar.com.br/servidor-para-veeam-backup-como-dimensionar/).

### Object storage para Object Lock

On-premise, o desenho é um cluster de objetos com erasure coding, várias controladoras e rede própria. Confirme três itens antes de comprar: a plataforma está no programa Veeam Ready com imutabilidade, suporta modo compliance como padrão do bucket e tem consistência forte. Se a dúvida é contratar o serviço ou ter o equipamento, o comparativo está em [object storage S3 no Brasil: contratar ou ter on-premise](https://blog.tyar.com.br/object-storage-s3-no-brasil-contratar-ou-on-premise/).

## Como escolher

1. **Só um site e restore rápido é prioridade** → Hardened Repository físico, com RAID 6 e rede de 10/25 GbE.
2. **Precisa de cópia fora do site imutável** → bucket S3 com Object Lock em outro site ou nuvem, como backup copy.
3. **Volume grande e crescimento contínuo** → object storage on-premise escala por nós sem refazer o repositório.
4. **Equipe pequena para manter Linux endurecido** → Object Lock em plataforma homologada reduz a superfície que depende de configuração do SO.
5. **Ambiente regulado ou alvo provável de ransomware** → os dois: hardened local + Object Lock remoto, cobrindo os dois "1" da regra 3-2-1-1-0.

## Erros comuns

- **Hardened Repository em VM ou no domínio de produção.** Quem controla o hipervisor ou o AD alcança o repositório.
- **BMC exposto.** iLO/iDRAC com senha padrão permite reinstalar o servidor e apagar tudo, imutável ou não.
- **Object Lock em modo governance.** Uma conta com permissão de bypass comprometida remove a trava.
- **Bloco de 1 MB em storage com erasure coding.** Objetos pequenos demais podem ficar abaixo do mínimo da plataforma.
- **Dimensionar pela média.** Nada travado pode ser apagado para abrir espaço; calcule pelo pico da retenção.
- **Não testar restauração.** É o "0" da regra 3-2-1-1-0.

Se a mesma equipe também precisa de máquinas para trabalhar com os dados restaurados, a Tyar monta [workstations sob medida para cada fluxo de trabalho](https://workstations.tyar.com.br/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores para Hardened Repository e a storages de objetos para backup imutável, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. Com mais de 25 anos de experiência e mais de 3.600 projetos, ajudamos a definir discos, RAID ou erasure coding, rede e retenção com base no volume real de dados.

👉 Conheça as soluções de [Storage da Tyar](https://tyar.com.br/produtos/storage) e os [Servidores](https://tyar.com.br/produtos/servidores) para montar o repositório hardened ou o object storage com Object Lock.

---

**Fontes:**

- [Veeam – Hardened Repository Best Practices: Hardware and Environment Setup](https://www.veeam.com/blog/hardened-linux-repository-best-practices.html)
- [Veeam – V11: Immutable primary backup storage (Hardened Repository)](https://www.veeam.com/blog/v11-immutable-backup-storage.html)
- [Veeam Help Center – Hardened Repository: Requirements and Limitations](https://helpcenter.veeam.com/docs/vbr/userguide/hardened_repository_limitations.html?ver=13)
- [Veeam Help Center – How Immutability Works (Hardened Repository)](https://helpcenter.veeam.com/docs/vbr/userguide/hardened_repository_immutability.html?ver=13)
- [Veeam Help Center – Object storage immutability: Considerations and Limitations](https://helpcenter.veeam.com/docs/vbr/userguide/os_immutability_limitations.html)
- [Veeam – Immutability: Everything You Need to Know](https://www.veeam.com/blog/veeam-immutability-everything-you-need-to-know.html)
- [Veeam KB4241 – Using Object Storage with Veeam Products](https://www.veeam.com/kb4241)
- [NetApp – StorageGRID best practices with Veeam Backup & Replication](https://docs.netapp.com/us-en/storagegrid-enable/tools-apps-guides/veeam-br.html)
- [Veeam Community – XFS, ReFS ou S3 Object Lock para backups](https://community.veeam.com/blogs-and-podcasts-57/when-every-terabyte-counts-how-i-chose-between-xfs-refs-and-s3-object-lock-for-backups-12289)
- [AWS – Locking objects with Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
