---
title: "Servidor TrueNAS: como dimensionar o hardware para ZFS"
slug: "servidor-truenas-zfs-como-dimensionar-hardware"
description: "Quanta RAM, qual controladora, RAIDZ ou espelho e quando usar SLOG, L2ARC e special vdev: guia para dimensionar um servidor TrueNAS com ZFS."
date: "2026-12-29"
author: "Equipe Tyar"
category: "Storage"
tags: ["TrueNAS", "ZFS", "RAIDZ", "SLOG", "L2ARC", "special vdev", "HBA"]
focus_keyword: "servidor TrueNAS"
link_terms: ["TrueNAS", "ZFS", "SLOG e L2ARC", "special vdev"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/storage"
faq:
  - q: "Quanta memória RAM um servidor TrueNAS precisa?"
    a: "O guia de hardware do TrueNAS pede no mínimo 8 GB para até oito discos e mais 1 GB por disco adicional. Deduplicação pede cerca de 5 GB por TB e L2ARC cerca de 1 GB de RAM a cada 50 GB de cache. Memória extra vira cache de leitura (ARC)."
  - q: "Posso usar controladora RAID com TrueNAS?"
    a: "Não é recomendado. O ZFS precisa enxergar os discos diretamente; a documentação indica HBA (ou controladora em modo HBA/IT) e desaconselha usar o RAID do hardware, que pode esconder dados SMART e causar perda de dados com cache de escrita."
  - q: "Quando vale a pena ter um SLOG no TrueNAS?"
    a: "Quando a carga tem muitas escritas síncronas, como NFS e bancos de dados. Um SSD de 8 a 32 GB, de baixa latência, alta resistência e com proteção contra queda de energia é suficiente; o ideal é espelhar o log."
  - q: "RAIDZ ou dRAID: qual usar?"
    a: "A TrueNAS recomenda RAIDZ como padrão. O dRAID só compensa em arrays muito grandes, com mais de 100 discos, onde o tempo de resilver é crítico e os blocos de dados são grandes."
  - q: "Dá para adicionar discos a um RAIDZ existente?"
    a: "Sim. Desde o TrueNAS 25.04, com OpenZFS 2.3, a expansão de RAIDZ permite adicionar um disco por vez a um vdev RAIDZ1, RAIDZ2 ou RAIDZ3, mas não muda o nível de proteção."
---

# Servidor TrueNAS: como dimensionar o hardware para ZFS

Um servidor TrueNAS bem dimensionado parte de três decisões: memória suficiente para o cache do ZFS (no mínimo 8 GB até oito discos, mais 1 GB por disco extra), uma controladora HBA que entregue os discos diretamente ao sistema e um layout de pool (espelho ou RAIDZ) coerente com a carga. SLOG, L2ARC e special vdev são opcionais e só fazem diferença em cargas específicas; comprá-los "por precaução" é o erro mais comum.

## Resumo rápido

- RAM: 8 GB para até 8 discos + 1 GB por disco adicional; deduplicação exige cerca de 5 GB por TB e L2ARC cerca de 1 GB de RAM a cada 50 GB.
- Use HBA (Broadcom em firmware IT) ou controladora em modo passthrough; não use o RAID do hardware.
- RAIDZ é o padrão recomendado; dRAID só para arrays com mais de 100 discos.
- SLOG (8 a 32 GB, com proteção contra queda de energia) ajuda só em escrita síncrona, como NFS e bancos de dados.
- Special vdev acelera metadados, mas precisa de redundância igual ou maior que a do pool: se ele falhar, o pool inteiro fica inacessível.

## O que é um servidor TrueNAS e quando ele faz sentido?

O TrueNAS é um sistema operacional de storage baseado em OpenZFS que entrega compartilhamentos SMB e NFS, blocos via iSCSI e, nas versões recentes, NVMe-oF. Na prática, transforma um servidor padrão em um storage unificado — NAS e SAN no mesmo equipamento. Se você ainda está escolhendo a arquitetura, vale comparar antes os [tipos de storage: DAS, NAS, SAN e object storage](https://blog.tyar.com.br/tipos-de-storage-das-nas-san-e-object-storage/).

O ZFS cuida de tudo o que uma controladora RAID faria (paridade, cache, verificação de integridade por checksum, snapshots), por isso o hardware precisa ser escolhido pensando nele, não em RAID tradicional. A documentação estável atual (TrueNAS 27) informa que o sistema gerencia até 1.250 discos em um único array com ajustes de nível enterprise.

## Requisitos mínimos de hardware do TrueNAS

| Componente | Mínimo do guia oficial | Recomendação prática para empresa |
|---|---|---|
| CPU | Qualquer x86_64 (Intel ou AMD) | CPU de servidor, com suporte a ECC e AES-NI |
| Memória | 8 GB | 8 GB + 1 GB por disco acima de 8, com folga para o ARC |
| Boot | SSD de 20 GB | Dois SSDs espelhados; evitar pendrive e SATA DOM |
| Discos | 2 dispositivos de mesmo tamanho | Discos CMR enterprise; nunca SMR |
| Controladora | — | HBA SAS em firmware IT (ou modo HBA) |
| Rede | — | 10/25/100GbE em interfaces únicas, não agregação de portas lentas |

O guia recomenda CPU de classe servidor "pela potência e pelo suporte a ECC" e um Xeon E5 ou similar para pools com criptografia por software. Para cargas só de SMB, frequência alta pesa mais que núcleos; para criptografia e máquinas virtuais, mais núcleos ajudam.

### Quanta memória RAM o ZFS precisa?

A regra do guia oficial é somar:

- **Base:** 8 GB para até oito discos, mais 1 GB por disco adicional.
- **Deduplicação:** cerca de 5 GB por TB de dados deduplicados (a tabela de dedup fica em RAM).
- **L2ARC:** cerca de 1 GB de RAM para cada 50 GB de L2ARC, porque cada bloco no cache SSD ocupa uma entrada no ARC.
- **iSCSI para backup de VMs:** pelo menos 16 GB; 32 GB ou mais para desempenho ideal.
- **Serviços de diretório (AD):** mais 2 GB para o cache do Winbind.

Esses números são o piso. Toda memória que sobra vira ARC, o cache de leitura em RAM do ZFS — e o próprio guia lembra que o ARC em RAM é sempre mais rápido que um L2ARC em SSD. Sobre ECC, a documentação diz que a maioria dos usuários "recomenda fortemente" memória ECC como defesa adicional de integridade, e sugere testar toda a RAM antes de colocar o servidor em produção.

## Controladora: por que HBA e não RAID?

O ZFS precisa acessar cada disco diretamente. A documentação orienta não usar o recurso de RAID da placa quando ela suporta modo HBA, e cita os riscos: o RAID de hardware pode esconder números de série e dados SMART, e o cache de escrita com bateria (BBU) defeituosa pode causar perda de dados. A opção preferida são HBAs SAS da Broadcom com firmware IT. Criar um RAID 0 por disco "funciona", mas não é o ideal. Quem vem de controladoras tradicionais encontra a comparação dos níveis clássicos em [RAID 0, 1, 5, 6 e 10: qual escolher](https://blog.tyar.com.br/raid-0-1-5-6-10-qual-escolher/).

Outro ponto: a TrueNAS não recomenda discos SMR com ZFS, por causa da escrita lenta e do risco de instabilidade ou perda de dados durante o resilver. Confirme com o fabricante se o modelo é CMR.

## Qual layout de pool escolher: espelho, RAIDZ ou dRAID?

| Layout | Tolerância a falhas | Quando usar |
|---|---|---|
| Espelho (mirror) | 1 disco por par (ou mais em espelho triplo) | VMs, bancos de dados, iSCSI: melhor IOPS; espelhos em faixa escalam a escrita |
| RAIDZ1 | 1 disco por vdev | Dados não críticos, discos pequenos |
| RAIDZ2 | 2 discos por vdev | Uso geral, arquivos, backup — o equilíbrio mais comum |
| RAIDZ3 | 3 discos por vdev | Vdevs largos com discos de alta capacidade |
| dRAID | Paridade + spares distribuídos | Arrays com mais de 100 discos e blocos grandes |

A documentação do TrueNAS 27 recomenda "RAIDZ como padrão" e indica dRAID apenas para arrays grandes (mais de 100 discos) que precisam de resilver mais rápido. O dRAID tem largura de faixa fixa: com discos de setor 4K e oito discos de dados, a alocação mínima é de 32 KB, o que desperdiça espaço com arquivos pequenos.

Sobre espelhos, o guia dá um exemplo útil: dois discos espelhados escrevem como um disco só; oito discos de 4 TB em quatro espelhos em faixa entregam cerca de quatro vezes o desempenho de escrita. Para saber quanto sobra de espaço depois da paridade, veja [como calcular a capacidade útil de um storage](https://blog.tyar.com.br/capacidade-util-de-storage-como-calcular/).

Desde o TrueNAS 25.04 (OpenZFS 2.3), é possível expandir um vdev RAIDZ adicionando um disco por vez, sem mudar o nível de proteção. No 25.10 chegou o "ZFS rewrite", que rebalanceia os dados depois da expansão.

## SLOG, L2ARC e special vdev: quando cada um ajuda?

| Dispositivo | O que faz | Quando vale | Requisito |
|---|---|---|---|
| SLOG (log) | Guarda o ZIL para escritas síncronas | NFS, bancos de dados, escrita síncrona | SSD de 8 a 32 GB, baixa latência, alta resistência e proteção contra queda de energia; espelhar |
| L2ARC (cache) | Cache de leitura em SSD | Conjunto de dados "quente" maior que a RAM | Bom IOPS de leitura aleatória; 5 a 20 vezes o tamanho da RAM |
| Special vdev | Guarda metadados (e, opcionalmente, blocos pequenos) | Pools de HDD com muitos arquivos | Redundância igual ou maior que a do pool |

Detalhes que mudam a decisão:

- **SLOG** não acelera escrita assíncrona. Sem proteção contra queda de energia ele perde a razão de existir. Um log não espelhado que falhe pode perder as últimas escritas síncronas.
- **L2ARC** consome RAM. A documentação lembra que um único SSD de cache na frente de um pool com 40 SSDs não traz ganho.
- **Special vdev** pode reduzir pela metade os acessos a disco para localizar um arquivo em HDD, mas, se falhar, o pool fica inacessível. Em pools RAIDZ ele não pode ser removido depois. Para um pool RAIDZ2, use RAIDZ2 ou espelho triplo no special vdev. Use [SSD enterprise em vez de SSD comum](https://blog.tyar.com.br/ssd-enterprise-ou-ssd-comum-para-servidor/) nesses papéis, por resistência e proteção contra queda de energia.

## Exemplos de dimensionamento

**Servidor de arquivos para 50 usuários (SMB):** 12 HDDs CMR em dois vdevs RAIDZ2 de 6 discos, HBA SAS, 2 SSDs de boot espelhados. RAM mínima pela regra: 8 + 4 = 12 GB; com Active Directory, +2 GB. Na prática, 32 GB ou mais deixam um ARC útil para os arquivos mais acessados. Rede de 10GbE.

**Storage de VMs via iSCSI ou NFS:** SSDs NVMe em espelhos em faixa, SLOG espelhado se as VMs estiverem em NFS com escrita síncrona, pelo menos 32 GB de RAM (o guia cita 32 GB ou mais como ideal para iSCSI com backup de VMs) e rede de 25GbE. Para entender protocolos de bloco, veja [storage SAN: iSCSI, Fibre Channel ou NVMe-oF](https://blog.tyar.com.br/storage-san-para-empresas-iscsi-fibre-channel-ou-nvme-of/).

**Repositório de backup:** HDDs de alta capacidade em RAIDZ2 ou RAIDZ3, sem SLOG nem L2ARC. Deduplicação só com RAM calculada a 5 GB por TB deduplicado.

Se o mesmo projeto inclui as estações que vão consumir esse storage (edição de vídeo, CAD, renderização), dimensione as duas pontas juntas: rede de 10/25GbE no storage não adianta se a máquina do usuário tem 1GbE. Uma [workstation sob medida](https://workstations.tyar.com.br/), configurada junto com o storage, evita esse gargalo.

## Erros comuns ao montar um servidor TrueNAS

1. **Usar controladora RAID** em vez de HBA, escondendo os discos do ZFS.
2. **Comprar discos SMR** para economizar e sofrer no primeiro resilver.
3. **Ligar deduplicação sem RAM** para a tabela de dedup.
4. **Special vdev em SSD único**: um ponto de falha que derruba o pool inteiro.
5. **SLOG sem proteção contra queda de energia**, ou SLOG em carga que só escreve de forma assíncrona.
6. **Agregar várias portas de 1GbE** em vez de uma interface de 10/25GbE, contra o que recomenda o próprio guia.
7. **Boot em pendrive**, que a documentação considera de qualidade muito variável.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega soluções de [storage](https://tyar.com.br/produtos/storage) dimensionadas — controladora, discos, SSDs e rede — para o seu volume de dados e o tipo de carga (arquivos, VMs ou backup). Se o storage vai conviver com servidores de virtualização ou banco de dados, veja também a linha de [servidores](https://tyar.com.br/produtos/servidores). São mais de 25 anos de experiência e mais de 3.600 projetos, com consultoria desde o primeiro contato e suporte pós-venda.

---

**Fontes:**

- [TrueNAS Hardware Guide (TrueNAS 27)](https://www.truenas.com/docs/scale/27/gettingstarted/tnhardwareguide/)
- [TrueNAS Hardware Guide (versão em desenvolvimento)](https://www.truenas.com/docs/scale/gettingstarted/tnhardwareguide)
- [Creating Pools — TrueNAS 27](https://www.truenas.com/docs/scale/27/storage/pools/creatingpools/)
- [ZFS dRAID Primer — TrueNAS](https://www.truenas.com/docs/references/draid-primer/)
- [Creating Fusion Pools — TrueNAS](https://www.truenas.com/docs/scale/26/storage/pools/creatingfusionpools/)
- [TrueNAS Fangtooth includes OpenZFS 2.3.0](https://www.truenas.com/blog/fangtooth-openzfs-23/)
- [TrueNAS 25.10-RC1: Features, Improvements, and Polish](https://www.truenas.com/blog/truenas-25-10-rc1-features)
