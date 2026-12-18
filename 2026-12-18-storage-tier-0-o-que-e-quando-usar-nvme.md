---
title: "Storage tier 0: o que é e quando usar NVMe all-flash"
slug: "storage-tier-0-o-que-e-quando-usar-nvme"
description: "Storage tier 0 é a camada mais rápida e cara do storage. Veja os tiers 0 a 3, quando o NVMe all-flash compensa e como fazer tiering ou cache sem errar."
date: "2026-12-18"
author: "Equipe Tyar"
category: "Storage"
tags: ["storage tier 0", "tiering de storage", "NVMe all-flash", "dados quentes e frios", "ZFS special vdev", "auto-tiering", "L2ARC"]
focus_keyword: "storage tier 0"
link_terms: ["storage tier 0", "tiering de storage", "dados quentes", "auto-tiering"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/storage"
faq:
  - q: "O que é storage tier 0?"
    a: "É a camada mais rápida e mais cara de uma arquitetura de storage em níveis, reservada a aplicações críticas que não toleram latência nem indisponibilidade. Hoje é formada principalmente por SSDs NVMe e, em alguns casos, memória."
  - q: "Qual a diferença entre tier 0 e tier 1?"
    a: "O tier 1 atende dados quentes de aplicações de produção (ERP, CRM, VMs, e-mail) e tolera um pouco mais de latência e menos IOPS que o tier 0. O tier 0 fica para o pequeno conjunto de dados em que cada milissegundo afeta o negócio."
  - q: "Quanto dos dados de uma empresa precisa estar no tier 0?"
    a: "Pouco. Segundo a TechTarget, apenas 10% a 20% dos dados são considerados quentes em um dado momento, e os 80% a 90% restantes podem ficar em camadas mais baratas. O tier 0 costuma ser uma fração desses dados quentes."
  - q: "Tiering e cache são a mesma coisa?"
    a: "Não. Tiering move o dado para outra mídia; cache mantém uma cópia temporária na mídia rápida enquanto o original continua na camada lenta. Perder um cache não perde dados; perder uma camada de tiering pode perder."
  - q: "Preciso de um storage separado para ter tier 0?"
    a: "Nem sempre. O tier 0 pode ser um array all-flash NVMe dedicado, um pool NVMe dentro do mesmo servidor ou uma classe de alocação rápida em sistemas como o ZFS. A escolha depende do volume quente, da latência exigida e do orçamento."
---

# Storage tier 0: o que é e quando usar NVMe all-flash

**Storage tier 0** é a camada mais rápida e mais cara de uma arquitetura de storage em níveis, destinada a aplicações críticas que não toleram latência nem indisponibilidade. Na prática, hoje é NVMe all-flash (e, em casos extremos, memória), usado para um volume pequeno de dados muito acessados, como bancos transacionais, inferência de IA e processamento financeiro em tempo real. O resto dos dados fica em tiers mais baratos.

## Resumo rápido

- **Tier 0** é o topo da hierarquia: SSDs NVMe, memória de classe de armazenamento ou memória, para cargas críticas.
- A maioria das empresas usa de **2 a 5 tiers**; o modelo comum é tier 0 (crítico), tier 1 (quente), tier 2 (morno) e tier 3 (frio/arquivo).
- Só **10% a 20% dos dados costumam estar quentes** num dado momento; o tier 0 é uma fração disso.
- **Tiering move dados; cache copia.** Essa diferença define o risco de cada arquitetura.
- Antes de comprar NVMe all-flash para tudo, meça o conjunto de dados ativo e a latência que a aplicação realmente precisa.

## O que é storage tier 0?

Storage em camadas (*tiered storage*) é o método de colocar cada categoria de dado na mídia adequada, para reduzir o custo total e garantir desempenho a quem precisa. A classificação é feita principalmente pela frequência com que usuários e aplicações acessam cada dado.

Historicamente, a hierarquia começava no tier 1. A chegada dos SSDs criou uma camada acima: o tier 0. A TechTarget o define como "a camada mais rápida e mais cara da hierarquia", adequada a aplicações de missão crítica com pouca tolerância a indisponibilidade ou latência. As mídias citadas são SSDs flash (normalmente PCIe/NVMe), memória de classe de armazenamento (SCM) e, em alguns casos, RAM.

## Quais são os tiers de storage (0 a 3)?

Não existe norma única. A TechTarget fala em 2 a 5 camadas; a Pure Storage (hoje Everpure) descreve um modelo comum de 4 a 5. A tabela consolida as duas fontes:

| Tier | Tipo de dado | Mídia típica | Exemplos de carga |
|---|---|---|---|
| **0 – crítico** | Dados de missão crítica, sensíveis a cada milissegundo | SSD NVMe, SCM, bancos em memória | Transações financeiras em tempo real, bancos transacionais críticos, inferência de IA/ML, imagens médicas |
| **1 – quente** | Produção do dia a dia | SSD, arrays de alto desempenho, híbridos | ERP, CRM, bancos transacionais, e-mail, VMs |
| **2 – morno** | Acesso ocasional, backups dos tiers 0 e 1 | Arrays híbridos, HDD SATA, flash QLC, appliances de backup, nuvem | E-mails antigos, histórico financeiro, cópias de recuperação |
| **3 – frio / arquivo** | Raramente acessado, retenção longa | HDD de baixo custo, object storage, fita, nuvem de arquivo | Projetos encerrados, arquivo legal, dados de compliance |

Duas observações úteis: o tier 2 não precisa de latência abaixo de milissegundo, e no arquivo a Everpure considera aceitável recuperar dados em horas. Para o tier 3 on-premise, o desenho mais comum hoje é [armazenamento de objetos S3 com Object Lock](https://blog.tyar.com.br/storage-de-objetos-s3-on-premise-com-object-lock/), que também resolve retenção imutável.

## Quando o NVMe all-flash no tier 0 compensa?

O tier 0 é caro, e as próprias fontes recomendam usá-lo "com critério". Ele se paga quando a latência tem custo direto no negócio. Sinais de que você precisa de um tier 0:

1. **Banco transacional com fila de I/O alta.** Se o servidor de banco passa tempo esperando disco (latência de leitura e gravação subindo nos horários de pico), mover logs de transação e índices para NVMe resolve mais que trocar CPU. Veja como separar dados, logs e tempdb em [servidor para SQL Server: como dimensionar](https://blog.tyar.com.br/servidor-para-sql-server-como-dimensionar/).
2. **Inferência de IA e analytics em tempo real.** A Everpure lista inferência de modelos de IA/ML entre os usos típicos de tier 0. Em IA, o tier 0 costuma ser o NVMe local do servidor de GPU, que recebe os dados quentes do treino e os checkpoints.
3. **VDI e virtualização densa.** Muitas VMs juntas geram I/O aleatório pequeno, o pior cenário para disco mecânico.
4. **Janelas de processamento curtas.** Fechamento contábil, processamento em lote noturno ou renderização com prazo: quando o tempo de execução está limitado pelo disco.

E quando **não** compensa: servidor de arquivos com acesso sequencial, backup, vídeo arquivado e repositórios de documentos. Esses dados são grandes, pouco acessados e se dão bem em HDD ou flash QLC. Se a dúvida é entre um array só de flash e um array misto, o comparativo [storage all-flash ou híbrido](https://blog.tyar.com.br/storage-all-flash-ou-hibrido-qual-escolher/) mostra como o volume ativo de dados muda a escolha.

## Tiering ou cache: qual a diferença?

É a confusão mais comum, e ela importa para a proteção dos dados:

| | Tiering | Cache |
|---|---|---|
| O que faz | **Move** o dado para outra mídia | **Copia** o dado quente para a mídia rápida |
| Onde fica o original | Na camada para onde foi movido | Na camada lenta, sempre |
| Se a mídia rápida falhar | Pode perder dados (precisa de redundância própria) | Perde só desempenho |
| Melhor para | Volumes grandes com dados que esfriam com o tempo | Leituras repetidas sobre um conjunto menor |

O ZFS ilustra bem as duas lógicas no mesmo sistema. Pela documentação do OpenZFS:

- **Cache (L2ARC)** guarda apenas uma segunda cópia de dados que já estão no pool; perdê-lo é inofensivo.
- **Log (SLOG)** não é cache de gravação: só gravações síncronas o usam. Perder um SLOG moderno custa, no máximo, os últimos segundos de gravações síncronas.
- **Special vdev** é uma classe de alocação que guarda metadados e, opcionalmente, blocos pequenos (parâmetro `special_small_blocks`, desligado por padrão). Não é cache: os blocos que vão para lá existem **só** lá. O special vdev precisa ser pelo menos tão redundante quanto o resto do pool, porque **perdê-lo significa perder o pool**, e em pools RAIDZ ele não pode ser removido depois de adicionado.

Ou seja, colocar um único SSD NVMe como special vdev em um pool de HDDs em RAIDZ2 é criar um ponto único de falha para todo o storage.

## Como funciona o auto-tiering?

Nos sistemas com tiering automático, o software monitora o padrão de acesso e move blocos entre camadas: promove quando a atividade passa de um limite e rebaixa quando cai. Um exemplo documentado é o auto-tiering do Google Cloud NetApp Volumes:

- O **limite de resfriamento** pode ser configurado de 2 a 183 dias, com padrão de 31 dias. Dados frios migram para o tier frio uma vez por dia.
- O acesso é rastreado em blocos de 4 KiB; uma **leitura aleatória** devolve o bloco ao tier quente, enquanto leituras sequenciais (cópia, backup, antivírus) não o promovem.
- Limites de resfriamento curtos geram mais transferências entre camadas, o que reduz o desempenho e aumenta o custo.

O último ponto vale para qualquer fabricante: tiering mal ajustado faz os dados "pingarem" entre camadas. Comece com um limite conservador e ajuste pelo relatório de acessos.

## Exemplo prático de dimensionamento

Uma empresa tem 60 TB em um storage de HDDs: ERP com banco de dados de 1,5 TB, 40 VMs que somam 8 TB, servidor de arquivos de 35 TB e o restante em arquivo histórico. Uma divisão em tiers seria:

| Dado | Volume | Tier | Mídia |
|---|---|---|---|
| Banco do ERP (dados, logs, tempdb) | 1,5 TB | 0 | NVMe em RAID 10, no servidor ou em array NVMe |
| VMs de produção | 8 TB | 1 | SSD (all-flash ou camada SSD de um híbrido) |
| Servidor de arquivos | 35 TB | 2 | Híbrido ou HDD com cache SSD |
| Arquivo histórico e cópias | 15,5 TB | 3 | HDD de alta capacidade ou object storage |

Com isso, menos de 3% dos dados vão para o tier 0 e cerca de 16% para flash no total, coerente com a faixa de 10% a 20% de dados quentes citada pela TechTarget. Os números do exemplo são ilustrativos: o volume real de cada camada vem da medição do seu ambiente, incluindo a margem de ocupação de cada pool.

Na hora de escolher os discos NVMe do tier 0, o formato depende do backplane do servidor; veja [SSD NVMe enterprise: U.2, U.3 ou E3.S](https://blog.tyar.com.br/ssd-nvme-enterprise-u2-u3-ou-e3s/). Se o tier 0 vai ser compartilhado entre vários servidores, o protocolo também entra na conta, como mostramos em [storage SAN: iSCSI, Fibre Channel ou NVMe-oF](https://blog.tyar.com.br/storage-san-para-empresas-iscsi-fibre-channel-ou-nvme-of/). Quando o "tier 0" é uma única máquina de trabalho pesado (simulação, edição 8K, ciência de dados), uma [workstation sob medida com NVMe dimensionado para a carga](https://workstations.tyar.com.br/) costuma ser mais barata que um array dedicado.

## Erros comuns

- **Colocar tudo no tier 0.** Paga-se preço de NVMe por dados que ninguém acessa.
- **Confundir cache com tier.** Um SSD de cache pode ser único; uma camada de tiering ou um special vdev precisam de redundância.
- **Dimensionar pela capacidade, não pelo conjunto ativo.** O que define o tamanho do tier 0 é o volume quente e o I/O, não o total de TB.
- **Ignorar a resistência dos SSDs.** Logs de banco e cargas de escrita intensa pedem SSDs de uso misto (mais DWPD), não modelos de leitura intensiva.
- **Limite de resfriamento curto demais.** Gera migrações constantes, tráfego e perda de desempenho.
- **Esquecer o backup do tier 0.** Velocidade não é proteção; os tiers 2 e 3 também servem para guardar as cópias do tier 0.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a storages e servidores com camadas NVMe, SSD e HDD dimensionadas pelo perfil real de acesso, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. Com mais de 25 anos de experiência e mais de 3.600 projetos, ajudamos a medir o conjunto de dados quente, definir quanto vai para o tier 0 e escolher entre tiering, cache ou arrays separados.

Conheça as soluções de [Storage da Tyar](https://tyar.com.br/produtos/storage) e os [Servidores](https://tyar.com.br/produtos/servidores) com NVMe para bancos de dados, virtualização e IA.

---

**Fontes:**

- [TechTarget – What is tiered storage?](https://www.techtarget.com/searchstorage/definition/tiered-storage)
- [Everpure (Pure Storage) – What is tiered data storage?](https://www.everpuredata.com/knowledge/what-is-tiered-data-storage.html)
- [OpenZFS – VDEVs](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Pool%20Structure/VDEVs.html)
- [OpenZFS – Special vdev](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Pool%20Structure/Special%20vdev.html)
- [Google Cloud – NetApp Volumes: Manage auto-tiering](https://docs.cloud.google.com/netapp/volumes/docs/configure-and-use/volumes/manage-auto-tiering)
- [NetApp – Tiering](https://www.netapp.com/data-services/tiering/)
