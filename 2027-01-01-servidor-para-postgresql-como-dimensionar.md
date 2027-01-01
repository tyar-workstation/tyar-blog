---
title: "Servidor para PostgreSQL: como dimensionar CPU, RAM e disco"
slug: "servidor-para-postgresql-como-dimensionar"
description: "Como dimensionar um servidor para PostgreSQL: núcleos por consulta simultânea, RAM e shared_buffers, work_mem, SSD NVMe e RAID, com exemplos práticos."
date: "2027-01-01"
author: "Equipe Tyar"
category: "Servidores"
tags: ["PostgreSQL", "servidor de banco de dados", "shared_buffers", "work_mem", "SSD NVMe", "dimensionamento de servidor", "PostgreSQL 18"]
focus_keyword: "servidor para PostgreSQL"
link_terms: ["servidor para PostgreSQL", "shared_buffers", "dimensionar banco de dados PostgreSQL"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/servidores"
faq:
  - q: "Quanto de RAM devo reservar para o shared_buffers do PostgreSQL?"
    a: "A documentação oficial indica 25% da RAM como ponto de partida em um servidor dedicado com 1 GB ou mais, e diz que passar de 40% dificilmente traz ganho. O restante fica para o cache do sistema operacional e para a memória de cada operação."
  - q: "Quantos núcleos de CPU um servidor PostgreSQL precisa?"
    a: "O que define os núcleos é o número de instruções SQL executando ao mesmo tempo, não o total de usuários cadastrados. A EDB recomenda no mínimo 4 núcleos por nó de dados em produção; acima disso, meça a concorrência real da aplicação."
  - q: "SSD comum serve para servidor PostgreSQL?"
    a: "Para produção, prefira SSD NVMe enterprise, com proteção contra perda de energia e resistência a escrita contínua. Bancos com muitas transações dependem mais de armazenamento rápido do que de qualquer outro componente."
  - q: "O PostgreSQL 18 muda o hardware recomendado?"
    a: "O PostgreSQL 18 trouxe um subsistema de I/O assíncrono que pode melhorar varreduras sequenciais, bitmap heap scans e vacuum. Ele aproveita melhor SSDs NVMe, mas não muda a lógica de dimensionamento de CPU, RAM e disco."
---

# Servidor para PostgreSQL: como dimensionar CPU, RAM e disco

Para dimensionar um servidor para PostgreSQL, comece pela carga real: quantas consultas rodam ao mesmo tempo define os núcleos de CPU, o volume de dados acessado com frequência define a RAM, e a taxa de escrita define o tipo de disco. Na prática, isso significa processador com núcleos suficientes para a concorrência de pico, memória para manter o conjunto de dados "quente" em cache (com cerca de 25% dela no shared_buffers) e SSD NVMe enterprise em RAID 10 para dados e WAL.

## Resumo rápido

- **CPU:** dimensione pelos comandos SQL simultâneos, não pelo número de usuários. A EDB recomenda no mínimo 4 núcleos por nó de dados em produção.
- **RAM:** quanto mais, melhor; o ponto de partida oficial do shared_buffers é 25% da RAM, e acima de 40% raramente ajuda.
- **work_mem** vale por operação, não por servidor: muitas sessões ordenando ao mesmo tempo multiplicam o consumo.
- **Disco:** banco transacional pede armazenamento rápido; use SSD NVMe enterprise e RAID 10.
- **PostgreSQL 18** trouxe I/O assíncrono (io_method = worker por padrão), que aproveita melhor discos NVMe.

## Quais perguntas responder antes de escolher o hardware?

Antes de falar de configuração, levante quatro números do sistema atual ou da aplicação planejada:

1. **Tamanho do banco hoje e crescimento anual** (dados + índices).
2. **Conjunto de dados quente**: a parte das tabelas e índices acessada todos os dias.
3. **Concorrência de pico**: quantas consultas executam ao mesmo tempo no horário mais carregado.
4. **Perfil da carga**: transacional (OLTP, muitas escritas curtas), analítica (consultas longas, varreduras grandes) ou mista.

Se já existe um servidor em produção com desempenho satisfatório, Laurenz Albe, da Cybertec, resume bem na lista oficial do PostgreSQL: dimensione a nova máquina de forma parecida e ajuste a partir do que as métricas mostram. É o mesmo raciocínio que usamos no guia de [servidor para SQL Server](https://blog.tyar.com.br/servidor-para-sql-server-como-dimensionar/): medir antes de comprar evita tanto o servidor subdimensionado quanto o superdimensionado.

## Quantos núcleos de CPU o PostgreSQL precisa?

O PostgreSQL atende cada conexão com um processo próprio, e cada consulta ativa ocupa um núcleo enquanto executa (consultas paralelas podem usar mais de um). Por isso, segundo Albe, o que importa "não são os usuários simultâneos, mas o número esperado de comandos SQL simultâneos". Cem usuários logados em um ERP raramente significam cem consultas rodando no mesmo instante.

Algumas referências práticas:

- A EDB recomenda **no mínimo 4 núcleos por nó de dados** em produção e não menos que 2 em desenvolvimento.
- A Tiger Data (antiga Timescale) propõe uma estimativa inicial: **consultas por segundo ≈ (1 / tempo médio da consulta em segundos) × núcleos**. No exemplo deles, 320 consultas por segundo com média de 50 ms pedem cerca de 16 núcleos. O próprio texto alerta que, na maioria dos casos, o resultado real é melhor que o da fórmula, então use-a como piso, não como meta.
- Clock alto ajuda consultas OLTP curtas; muitos núcleos ajudam concorrência e consultas paralelas analíticas. A escolha entre plataformas está detalhada em [Xeon 6 ou AMD EPYC para servidor](https://blog.tyar.com.br/xeon-6-ou-amd-epyc-qual-processador-para-servidor/).

Se a aplicação abre centenas de conexões ociosas, um pool de conexões (como o PgBouncer) reduz o número de processos no servidor e evita comprar núcleos para conexões que não fazem nada.

## Quanta memória RAM colocar no servidor?

A resposta curta de Albe é "quanto mais, melhor". A lógica é simples: o que está em memória não precisa ser lido do disco. O ideal é que o conjunto de dados quente caiba inteiro na RAM, somando o shared_buffers do PostgreSQL e o cache de páginas do sistema operacional.

### Como dividir a RAM entre os parâmetros

| Parâmetro | Padrão no PostgreSQL 18 | Orientação da documentação |
|---|---|---|
| shared_buffers | 128 MB | 25% da RAM em servidor dedicado com 1 GB ou mais; acima de 40% dificilmente melhora |
| work_mem | 4 MB | Limite por operação de ordenação ou hash; várias sessões somam várias vezes esse valor |
| hash_mem_multiplier | 2,0 | Operações de hash podem usar work_mem × esse fator |
| maintenance_work_mem | 64 MB | Usado por VACUUM, CREATE INDEX e similares |
| effective_cache_size | 4 GB | Só informa ao planejador quanto cache existe; não aloca memória |

O ponto que mais derruba servidores é o **work_mem**. Ele não é um teto global: cada ordenação ou hash de cada consulta pode usar esse valor. Um exemplo de conta: com work_mem de 64 MB e 200 operações de ordenação simultâneas no pico, o consumo potencial chega a 12,8 GB, sem contar o fator de hash. Subir work_mem exige subir RAM junto.

Outro detalhe: aumentar bastante o shared_buffers normalmente pede aumentar também o max_wal_size, como alerta a própria documentação.

## Qual disco usar: SSD NVMe, RAID e separação do WAL

Em banco transacional, armazenamento é quase sempre o primeiro gargalo. Albe é direto: com muitas transações, "você precisa principalmente de armazenamento potente e rápido". Na prática:

- **SSD NVMe enterprise**, com proteção contra perda de energia e resistência a escrita contínua (DWPD). As diferenças em relação a modelos de desktop estão em [SSD enterprise ou SSD comum para servidor](https://blog.tyar.com.br/ssd-enterprise-ou-ssd-comum-para-servidor/).
- **RAID 10** para dados e WAL: combina desempenho de escrita com redundância. RAID 5 e 6 penalizam escritas aleatórias, como explicamos em [RAID 0, 1, 5, 6 e 10: qual escolher](https://blog.tyar.com.br/raid-0-1-5-6-10-qual-escolher/).
- **WAL em volume separado** ajuda quando a carga de escrita é alta, porque o log é escrito de forma sequencial e constante.
- **Espaço livre**: reserve margem para crescimento, índices novos, VACUUM e cópias locais de backup.

O PostgreSQL 18 reforça a importância do NVMe. A versão trouxe um subsistema de I/O assíncrono que, segundo as notas de lançamento, "pode melhorar o desempenho de varreduras sequenciais, bitmap heap scans, vacuums e outras operações". O padrão é io_method = worker (também há io_uring no Linux), e o effective_io_concurrency passou a 16 por padrão, valor que a documentação descreve como mais próximo do hardware moderno.

## Exemplos práticos de dimensionamento

As configurações abaixo são pontos de partida para discussão; o número final sai das métricas da sua aplicação.

| Cenário | Perfil | CPU | RAM | Disco |
|---|---|---|---|---|
| ERP de pequena empresa | OLTP, banco de dezenas de GB, baixa concorrência | 8 núcleos | 32 a 64 GB (shared_buffers 8 a 16 GB) | 2 SSD NVMe enterprise em RAID 1 |
| Sistema web com alto volume | OLTP, centenas de GB, concorrência alta | 16 a 32 núcleos | 128 GB ou mais (shared_buffers ~32 GB) | 4+ NVMe em RAID 10, WAL separado |
| BI e relatórios | Analítico, consultas longas e paralelas | 32+ núcleos | 256 GB ou mais, work_mem maior | NVMe com alta vazão sequencial |

No segundo cenário, aplicar a regra de 25% a 128 GB dá 32 GB de shared_buffers; o restante fica para o cache do sistema, work_mem e manutenção. Se a aplicação também usa pgvector para busca semântica, considere a memória extra dos índices vetoriais, tema do artigo sobre [banco de dados vetorial on-premise](https://blog.tyar.com.br/banco-de-dados-vetorial-on-premise-como-dimensionar/).

Quando o banco roda em uma máquina de desenvolvimento ou análise local, a mesma lógica vale em escala menor; nesse caso, uma [workstation sob medida para banco de dados e análise](https://workstations.tyar.com.br/) pode substituir o servidor em testes e homologação.

## Erros comuns

- **Dimensionar CPU pelo número de usuários cadastrados** em vez das consultas simultâneas.
- **Colocar 50% ou mais da RAM no shared_buffers**: a documentação indica que acima de 40% raramente melhora, e o PostgreSQL também depende do cache do sistema operacional.
- **Aumentar work_mem sem refazer a conta de concorrência**, o que leva a falta de memória nos horários de pico.
- **Usar SSD de desktop ou RAID 5 em banco transacional**, trocando economia inicial por latência de escrita e desgaste acelerado.
- **Deixar o servidor sem redundância física**: fontes redundantes, RAID e garantia compatível com a criticidade do sistema; veja [garantia NBD ou 4 horas](https://blog.tyar.com.br/garantia-de-servidor-nbd-ou-4-horas-qual-contratar/).
- **Não planejar backup e alta disponibilidade** (réplica, backup com retenção e teste de restauração) junto com o hardware principal.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores para banco de dados com marcas homologadas, dimensionando CPU, memória e armazenamento a partir da carga real do seu PostgreSQL, com consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos entregues. Conheça as opções de [servidores sob medida](https://tyar.com.br/produtos/servidores) e, para bancos que crescem rápido, as soluções de [storage corporativo](https://tyar.com.br/produtos/storage).

---

**Fontes:**

- [PostgreSQL 18 – Resource Consumption (shared_buffers, work_mem, io_method)](https://www.postgresql.org/docs/18/runtime-config-resource.html)
- [PostgreSQL 18 – Query Planning (effective_cache_size)](https://www.postgresql.org/docs/18/runtime-config-query.html)
- [PostgreSQL 18 – Release Notes](https://www.postgresql.org/docs/18/release-18.html)
- [EDB – Sizing (Postgres Distributed)](https://www.enterprisedb.com/docs/pgd/latest/planning/production-best-practices/sizing/)
- [Laurenz Albe – lista pgsql-admin: escolha de CPU e RAM para PostgreSQL](https://www.postgresql.org/message-id/122f7cc24ebf316b231d61f32c34a907fcc62e30.camel@cybertec.at)
- [Tiger Data – PostgreSQL Performance Tuning: How to Size Your Database](https://www.tigerdata.com/learn/postgresql-performance-tuning-how-to-size-your-database)
