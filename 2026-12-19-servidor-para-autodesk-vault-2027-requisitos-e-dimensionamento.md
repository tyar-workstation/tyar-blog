---
title: "Servidor para Autodesk Vault 2027: requisitos e dimensionamento"
slug: "servidor-para-autodesk-vault-2027-requisitos-e-dimensionamento"
description: "Requisitos do Vault Server 2027: Windows Server 2022/2025, SQL Server 2022, CPU, RAM e disco, quando sair do SQL Express e como dimensionar por usuários."
date: "2026-12-19"
author: "Equipe Tyar"
category: "Servidores"
tags: ["Autodesk Vault 2027", "Vault Server", "SQL Server 2022", "Windows Server 2025", "PDM", "servidor de arquivos CAD", "file store"]
focus_keyword: "requisitos vault 2027"
link_terms: ["Vault Server 2027", "servidor para Autodesk Vault", "requisitos do Vault"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/servidores"
faq:
  - q: "Quais sistemas operacionais de servidor o Vault 2027 suporta?"
    a: "Segundo a Autodesk, o Vault Server 2027 roda em Windows Server 2022 e Windows Server 2025, edições Standard e Datacenter, sempre 64 bits. O Windows 11 Pro ou Enterprise é aceito só para o Vault Basic. O Windows Server 2019 deixou de ser suportado."
  - q: "Qual versão do SQL Server o Vault 2027 exige?"
    a: "O Vault 2027 suporta apenas o Microsoft SQL Server 2022 (CU18): Express, Standard ou Enterprise em site único, e Standard ou Enterprise em replicação completa (multi-site). O SQL Server 2019 não é mais suportado."
  - q: "O SQL Server Express atende o Vault?"
    a: "Atende ambientes pequenos. O SQL Server 2022 Express limita cada banco a 10 GB, usa no máximo 1 socket ou 4 núcleos e 1.410 MB de buffer pool. Com muitos usuários, base crescendo ou replicação, é preciso o SQL Server Standard."
  - q: "Quanta memória RAM o servidor do Vault precisa?"
    a: "A tabela oficial do Vault 2026 pedia 8 GB no mínimo e 16 GB recomendados para site único, e 16 GB/32 GB para replicação completa. Integradores recomendam 32 GB quando há replicação ou mais de 20 usuários ativos."
---

# Servidor para Autodesk Vault 2027: requisitos e dimensionamento

O Vault Server 2027 exige Windows Server 2022 ou 2025 (Standard ou Datacenter) e Microsoft SQL Server 2022, em Express, Standard ou Enterprise para site único e Standard ou Enterprise para replicação. Na prática, um servidor com CPU de 3 GHz ou mais, 16 a 32 GB de RAM e SSD para banco e file store atende a maioria das equipes de engenharia; o que muda o projeto é o número de usuários ativos, o volume de arquivos CAD e a necessidade de multi-site.

## Resumo rápido

- **Sistema operacional:** Windows Server 2022 ou 2025, Standard ou Datacenter, 64 bits. O Windows Server 2019 saiu da lista no Vault 2027.
- **Banco de dados:** somente SQL Server 2022 (CU18). O SQL Server 2019 não é mais suportado.
- **SQL Express:** serve para começar, mas limita cada banco a 10 GB, 4 núcleos e 1.410 MB de buffer pool.
- **Hardware:** a referência oficial mais recente publicada por completo (Vault 2026) pede de 8 a 16 GB de RAM em site único e de 16 a 32 GB em replicação, com CPU de 3 GHz ou mais recomendada.
- **Dimensionamento:** some banco + file store + crescimento de 3 a 5 anos + backup, e defina se o SQL fica no mesmo servidor ou separado.

## Quais são os requisitos oficiais do Vault Server 2027?

A Autodesk publica os requisitos por versão. Para o Vault 2027, a página oficial traz as mudanças mais importantes em relação ao 2026: sai o Windows Server 2019, entra o Windows Server 2025, e o banco passa a ser exclusivamente SQL Server 2022. A Autodesk também confirma que o Vault Server 2027 é a única versão suportada no Windows Server 2025; versões anteriores do Vault não rodam oficialmente nele.

| Item | Vault 2026 | Vault 2027 |
|---|---|---|
| Windows Server | 2019 e 2022 (Standard, Datacenter) | 2022 e 2025 (Standard, Datacenter) |
| Windows 10/11 Pro ou Enterprise | Só Vault Basic | Só Windows 11, só Vault Basic |
| SQL Server – site único | 2019 (CU29) e 2022 (CU16): Express, Standard, Enterprise | 2022 (CU18): Express, Standard, Enterprise |
| SQL Server – replicação completa | 2019 e 2022: Standard, Enterprise | 2022: Standard, Enterprise |
| Arquitetura | 64 bits | 64 bits |

Se a empresa ainda está em Windows Server 2019 ou SQL Server 2019, o upgrade para o Vault 2027 implica migrar a plataforma junto. Vale planejar também o licenciamento: o Windows Server 2025 é licenciado por núcleo, como explicamos no guia de [licenciamento do Windows Server 2025](https://blog.tyar.com.br/licenciamento-windows-server-2025-como-calcular/).

## Quanto de CPU, RAM e disco o servidor do Vault precisa?

A tabela de hardware do Vault 2027 não estava totalmente disponível no momento desta publicação. A última tabela completa (Vault 2026) é a melhor referência oficial e serve de piso:

| Recurso | Site único (mín. / recom.) | Replicação completa (mín. / recom.) | Vault File Server (mín. / recom.) |
|---|---|---|---|
| CPU | 2,5 GHz / 3 GHz | 2,5 GHz / 3,3 GHz | 2 GHz / 3 GHz |
| RAM | 8 GB / 16 GB | 16 GB / 32 GB | 16 GB / 32 GB |
| Disco | 100 GB / 200 GB | 300 GB / 500 GB | 300 GB / 500 GB |

Repare que a Autodesk especifica **frequência**, não número de núcleos. A própria documentação de planejamento do Vault diz que o produto, por usar SQL Server, é mais intensivo em processador do que em memória. Por isso processadores de clock alto rendem mais do que muitos núcleos lentos, e um servidor já carregado por outras aplicações degrada o Vault rapidamente.

Os números de disco da tabela cobrem instalação e banco; **o file store (onde ficam os arquivos CAD) é dimensionado à parte** e costuma ser o maior volume do servidor.

## SQL Server Express ou Standard: quando trocar?

O instalador do Vault Server instala o SQL Server Express com Advanced Services, e muitas empresas nunca saem dele. Os limites do SQL Server 2022 Express, segundo a Microsoft:

| Limite | SQL Server 2022 Express | SQL Server 2022 Standard |
|---|---|---|
| Processamento por instância | menor entre 1 socket ou 4 núcleos | menor entre 4 sockets ou 24 núcleos |
| Buffer pool | 1.410 MB | 128 GB |
| Tamanho máximo do banco | 10 GB | 524 PB |

Troque para o Standard quando:

- o banco do Vault (não o file store) se aproxima de 10 GB;
- há mais de duas dezenas de usuários ativos e as operações de check-in, check-out e pesquisa ficam lentas;
- a empresa vai usar replicação completa (multi-site), que exige Standard ou Enterprise;
- o servidor tem RAM sobrando que o Express não consegue usar (o buffer pool trava em 1.410 MB).

Para quem já roda o SQL Server em outras aplicações, o artigo sobre [como dimensionar um servidor para SQL Server](https://blog.tyar.com.br/servidor-para-sql-server-como-dimensionar/) ajuda a decidir se o banco do Vault divide a instância ou ganha servidor próprio.

## Como dimensionar o servidor do Vault na prática?

A ModernCAD, parceira Autodesk que publica uma calculadora de sizing para o Vault 2026 e 2027, usa três variáveis: total de usuários, total de desenhos e edição (Basic ou Professional). As regras práticas dela:

- **CPU:** 2 núcleos a 3 GHz ou mais costumam bastar para até 50 usuários ativos.
- **RAM:** 32 GB para replicação completa ou mais de 20 usuários ativos; 16 GB nos demais casos.
- **Disco:** calcule pelo volume atual de arquivos e pelo ciclo de vida previsto (de 1 a 10 anos).

Somando a referência oficial e essas regras, três perfis típicos:

| Perfil | Usuários ativos | Configuração sugerida |
|---|---|---|
| Escritório pequeno | até 10 | CPU 3 GHz+, 16 GB RAM, SQL Express, SSD para banco e file store |
| Engenharia média | 10 a 50 | CPU 3 GHz+ com mais núcleos para SQL e Job Processor, 32 GB RAM, SQL Standard, SSD NVMe para banco e RAID para file store |
| Multi-site | 50+ ou várias filiais | Servidor principal com 32 GB+ e SQL Standard/Enterprise, Vault File Server em cada site remoto (16 a 32 GB RAM) |

**Exemplo:** uma engenharia com 25 projetistas em Inventor e AutoCAD, 600 GB de arquivos hoje e crescimento de 20% ao ano. Em 5 anos o file store passa de 1,4 TB (600 GB × 1,2⁵ ≈ 1,49 TB). Com folga de 30%, o volume do file store fica em torno de 2 TB úteis, mais um volume SSD separado para o SQL Server Standard e o sistema. Com mais de 20 usuários ativos, 32 GB de RAM.

Para calcular quanto espaço sobra depois do RAID, use o guia de [capacidade útil de storage](https://blog.tyar.com.br/capacidade-util-de-storage-como-calcular/) e o comparativo de [RAID 0, 1, 5, 6 e 10](https://blog.tyar.com.br/raid-0-1-5-6-10-qual-escolher/). Para o banco, um [SSD enterprise em vez de SSD comum](https://blog.tyar.com.br/ssd-enterprise-ou-ssd-comum-para-servidor/) evita surpresas de desgaste e latência.

Do lado do cliente, o Vault é leve (a tabela de 2026 pede 4 GB de RAM no mínimo e 8 GB recomendados), mas quem usa o Vault são estações rodando Inventor, Revit, AutoCAD ou SolidWorks. Essas máquinas seguem os requisitos dos próprios softwares, como mostramos em [requisitos do Revit 2027 e AutoCAD 2027](https://blog.tyar.com.br/requisitos-revit-2027-e-autocad-2027-hardware-minimo-e-ideal/). Se for renovar o parque junto com o Vault, vale cotar uma [workstation para CAD sob medida](https://workstations.tyar.com.br/) com a mesma consultoria.

## Multi-site, Job Processor e Vault Gateway

- **Replicação:** o Vault Professional suporta multi-site com banco central e um Vault File Server em cada filial. Replicação completa exige SQL Standard ou Enterprise.
- **Alta disponibilidade:** a Autodesk suporta SQL Server AlwaysOn Failover Cluster Instances; operações em andamento durante o failover podem precisar ser repetidas.
- **Vault Gateway:** para acesso remoto sem VPN, exige Vault Professional, banco KnowledgeVaultMaster totalmente migrado e uma binding HTTP na porta 80 do site padrão do servidor para requisições locais.
- **Job Processor:** gera PDFs, DWFs e outros formatos em lote. Em ambientes médios, rode-o em uma VM ou máquina separada para não competir com o SQL.

O Vault também pode rodar virtualizado; nesse caso, reserve CPU e memória para a VM do Vault em vez de disputar recursos com o restante do cluster. Veja como dimensionar o host em [servidor para virtualização com Proxmox](https://blog.tyar.com.br/servidor-para-virtualizacao-proxmox-como-dimensionar/).

## Erros comuns

1. **Atualizar o Vault sem atualizar SQL e Windows.** O Vault 2027 não suporta SQL Server 2019 nem Windows Server 2019. A Autodesk não bloqueia a instalação em versões antigas, mas também não dá suporte a problemas nelas.
2. **Ficar no SQL Express até o banco travar em 10 GB.** Monitore o tamanho do banco e planeje a migração para Standard antes do limite.
3. **Instalar o SQL em controlador de domínio.** A documentação do Vault cita a recomendação da Microsoft de não fazer isso.
4. **Esquecer o backup do file store.** Banco e arquivos precisam ser copiados de forma consistente; combine com uma estratégia de [backup imutável contra ransomware](https://blog.tyar.com.br/backup-imutavel-storage-contra-ransomware/).
5. **Comprar pelo número de núcleos.** Para o Vault, clock alto pesa mais. Prefira menos núcleos e frequência maior, deixando os núcleos extras para SQL Standard e Job Processor.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores para engenharia e PDM desde o primeiro contato, com marcas homologadas e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos. Para o Vault, dimensionamos CPU, RAM, volumes de banco e file store, RAID e backup a partir do seu número de usuários e do seu acervo de arquivos. Conheça nossos [servidores](https://tyar.com.br/produtos/servidores) e, se o acervo for grande, as soluções de [storage](https://tyar.com.br/produtos/storage).

---

**Fontes:**

- [Autodesk – System requirements for Autodesk Vault 2027 products](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/System-requirements-for-Autodesk-Vault-2027-products.html)
- [Autodesk – Vault 2027 系统要求 (versão em chinês da tabela oficial)](https://www.autodesk.com.cn/support/technical/article/caas/sfdcarticles/sfdcarticles/CHS/System-requirements-for-Autodesk-Vault-2027-products.html)
- [Autodesk – Support for Windows Server 2025 for Vault Server](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/Support-for-Windows-Server-2025-for-Vault-Server.html)
- [System requirements for Autodesk Vault 2026 products (PDF, cópia ICN)](https://icn.nl/hubfs/pdf/2026-System-requirements-Vault.pdf?hsLang=nl-nl)
- [Autodesk Vault 2026 – Installation Requirements](https://help.autodesk.com/cloudhelp/2026/ENU/Vault-ReleaseNotes-CLC/files/release_notes/Vault_ReleaseNotes_CLC_release_notes_installation_requirements_html.html)
- [Autodesk Vault 2026 – Plan Your Deployment](https://help.autodesk.com/cloudhelp/2026/ENU/Vault-Install/files/GUID-590CC16D-0CA4-47A2-AA4E-713B8116DEAC.htm)
- [Autodesk Vault 2027 – Vault Gateway Requirements](https://help.autodesk.com/cloudhelp/2027/ENU/Vault-Admin/files/GUID-49EC8651-D072-40DF-B6FB-5335631327E7.htm)
- [Autodesk Community – Running Vault Pro 2026 with SQL Server 2017](https://forums.autodesk.com/t5/vault-forum/running-vault-pro-2026-with-sql-server-2017/td-p/13657399)
- [Microsoft – Editions and supported features of SQL Server 2022](https://learn.microsoft.com/sql/sql-server/editions-and-components-of-sql-server-2022)
- [ModernCAD – Autodesk Vault System Requirements: Sizing a Server for 2026 and 2027](https://moderncad.com.au/blog/autodesk-vault-systems-requirements/)
- [Cideon – Autodesk Vault 2027: neue Funktionen und Vorteile](https://www.cideon.blog/autodesk-vault-2027-funktionen-vorteile)
