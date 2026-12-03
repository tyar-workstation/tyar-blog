---
title: "RAID 6 ou RAID 60: quando usar em servidor e storage"
slug: "raid-6-ou-raid-60-quando-usar"
description: "RAID 6 ou RAID 60? Compare capacidade útil, tolerância a falhas e tempo de rebuild com discos de 24 a 32 TB e veja quando cada nível compensa."
date: "2026-12-03"
author: "Equipe Tyar"
category: "Storage"
tags: ["RAID 60", "RAID 6", "rebuild de RAID", "dupla paridade", "controladora MegaRAID", "HDD de alta capacidade", "dRAID"]
focus_keyword: "raid 60"
link_terms: ["RAID 60", "RAID 6 ou RAID 60", "spans de RAID 6"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/storage"
faq:
  - q: "Qual a diferença entre RAID 6 e RAID 60?"
    a: "RAID 6 é um único grupo com dupla paridade que tolera a falha de 2 discos. RAID 60 faz striping (RAID 0) sobre dois ou mais grupos RAID 6, chamados spans, e tolera 2 falhas por span."
  - q: "Quantos discos são necessários para RAID 60?"
    a: "Em controladoras Broadcom MegaRAID, como a 9460-16i, o RAID 60 exige de 2 a 8 spans de RAID 6 e no mínimo 6 discos no total. Na prática, ele faz sentido a partir de 12 a 16 discos."
  - q: "RAID 60 perde mais capacidade que RAID 6?"
    a: "Sim. Cada span reserva o equivalente a 2 discos para paridade. Com 24 discos, RAID 6 único usa 22 para dados; RAID 60 com 2 spans usa 20; com 3 spans, 18."
  - q: "RAID 60 deixa o rebuild mais rápido?"
    a: "O rebuild envolve só os discos do span afetado, e não o array inteiro. Isso reduz o volume lido e o impacto no desempenho, mas o tempo mínimo continua limitado pela velocidade de escrita do disco novo."
---

# RAID 6 ou RAID 60: quando usar em servidor e storage

Use RAID 6 em grupos de até cerca de 12 discos, quando capacidade útil é a prioridade. Use RAID 60 quando o array passa disso: ele divide os discos em vários grupos RAID 6 (spans), tolera 2 falhas por span e faz o rebuild envolver apenas o grupo afetado, ao custo de mais discos dedicados à paridade.

## Resumo rápido

- **RAID 6:** um grupo com dupla paridade (P e Q). Tolera 2 discos com falha. Capacidade útil = (N − 2) discos.
- **RAID 60:** striping sobre 2 a 8 spans RAID 6 (em controladoras MegaRAID). Tolera 2 falhas **por span**. Capacidade útil = N − (2 × spans).
- Com HDDs de 24 a 32 TB, só gravar um disco inteiro leva **28 a 31 horas** no melhor caso. Quanto menos discos envolvidos no rebuild, melhor.
- RAID 60 tende a ganhar em leitura e em arrays grandes. RAID 6 ganha em capacidade e simplicidade em arrays pequenos.
- Em ZFS, o equivalente é um pool com várias vdevs RAIDZ2. Para dezenas de discos, o dRAID oferece rebuild mais rápido com spare distribuído.

Se você ainda está comparando os níveis básicos, comece pelo nosso guia [RAID 0, 1, 5, 6 e 10: qual escolher](https://blog.tyar.com.br/raid-0-1-5-6-10-qual-escolher/). Este artigo aprofunda a escolha entre dupla paridade em um grupo único e em grupos combinados.

## O que é RAID 60, na prática?

RAID 60 é um nível "aninhado": a controladora cria dois ou mais grupos RAID 6 independentes e distribui os dados entre eles em striping, como num RAID 0. A Dell descreve assim: "Stripes over RAID 6 sets", com tolerância a "dual disk failure per span".

O guia da controladora Broadcom MegaRAID 9460-16i (documentação Huawei) traz os limites:

| Item | RAID 6 | RAID 60 |
|---|---|---|
| Discos no total | 3 a 32 | 6 a 240 |
| Spans | não se aplica | 2 a 8 grupos RAID 6 |
| Discos por span | — | 3 a 32 |
| Falhas toleradas | 2 | 2 × número de spans |
| Discos de paridade | 2 | 2 por span |

O detalhe que importa: as 2 falhas são toleradas **dentro de cada span**. Um RAID 60 com 3 spans aguenta até 6 discos com falha, desde que não caiam 3 no mesmo grupo. Se 3 discos do mesmo span falharem, o volume inteiro é perdido, porque o striping depende de todos os spans.

## Quanto de capacidade útil cada opção entrega?

A regra é simples: cada grupo RAID 6 reserva o equivalente a 2 discos para paridade. Exemplo com 24 HDDs de 24 TB (576 TB brutos):

| Layout | Discos de dados | Capacidade útil (antes do sistema de arquivos) | Falhas toleradas |
|---|---|---|---|
| RAID 6, 1 grupo de 24 | 22 | 528 TB | 2 |
| RAID 60, 2 spans de 12 | 20 | 480 TB | até 4 (2 por span) |
| RAID 60, 3 spans de 8 | 18 | 432 TB | até 6 (2 por span) |
| RAID 60, 4 spans de 6 | 16 | 384 TB | até 8 (2 por span) |

Esses números são em TB decimais e ainda não descontam sistema de arquivos, reserva de espaço livre e diferença entre TB e TiB. Para chegar ao número que o usuário vai ver, use o passo a passo de [como calcular a capacidade útil de um storage](https://blog.tyar.com.br/capacidade-util-de-storage-como-calcular/).

## Por que o tempo de rebuild decide a escolha?

Com discos grandes, o rebuild é o momento mais arriscado da vida do array. Durante a reconstrução, todos os discos restantes do grupo são lidos por inteiro e o desempenho cai.

O limite físico é a velocidade de gravação do disco novo. Pela ficha técnica da linha Seagate Exos, o modelo de 32 TB sustenta até 285 MB/s e o de 24 TB (CMR SATA) até 240 MB/s. Fazendo a conta:

- **24 TB a 240 MB/s:** cerca de 100.000 s, ou **≈ 28 horas**.
- **32 TB a 285 MB/s:** cerca de 112.000 s, ou **≈ 31 horas**.

Esse é o piso teórico, com o array parado e o disco gravando na velocidade máxima da trilha externa. Com o servidor em produção, a controladora divide o I/O com as aplicações e o rebuild costuma levar bem mais.

### Onde o RAID 60 ajuda no rebuild

Num RAID 6 de 24 discos, a reconstrução lê os 23 discos restantes. Com discos de 24 TB, isso é **552 TB lidos**, e todo o array fica com desempenho degradado. Num RAID 60 com 2 spans de 12, apenas os 11 discos restantes do span afetado são lidos (**264 TB**). O outro span continua atendendo normalmente.

Menos dados lidos também significa menos exposição a erros de leitura. A mesma ficha da Seagate especifica no máximo 1 setor não recuperável a cada 10^15 bits lidos (cerca de 125 TB). É um limite de especificação, não a taxa observada no dia a dia, mas mostra por que ler 264 TB é melhor que ler 552 TB enquanto o array está vulnerável. Na dupla paridade, mesmo com um disco já perdido, ainda resta uma paridade para corrigir esses erros pontuais. Com paridade simples (RAID 5), essa margem não existe durante o rebuild.

## E o desempenho?

A Dell aponta para ambos os níveis a mesma desvantagem: queda no desempenho de escrita por causa do cálculo de dupla paridade. Para o RAID 60, ela afirma que pode haver ganho sobre o RAID 6, "dependendo da configuração", porque cada cálculo de paridade exige menos leituras de disco.

Na prática:

- **Leitura sequencial** (backup, vídeo, arquivos grandes): os dois vão bem. RAID 60 escala melhor com muitos discos.
- **Escrita aleatória pequena** (bancos de dados, VMs): os dois sofrem com a penalidade de paridade. Para esse perfil, RAID 10 ou SSD continuam mais indicados. Veja [storage all-flash ou híbrido](https://blog.tyar.com.br/storage-all-flash-ou-hibrido-qual-escolher/) e [SSD NVMe enterprise U.2, U.3 ou E3.S](https://blog.tyar.com.br/ssd-nvme-enterprise-u2-u3-ou-e3s/).
- **Durante o rebuild:** no RAID 60 só o span afetado fica degradado, então a queda percebida tende a ser menor.

## Quando usar RAID 6 e quando usar RAID 60?

| Cenário | Recomendação |
|---|---|
| 4 a 12 HDDs, foco em capacidade (arquivos, backup secundário) | RAID 6 |
| 12 a 16 HDDs de alta capacidade | Avaliar os dois. RAID 60 com 2 spans se a janela de rebuild preocupar |
| 16 a 60+ HDDs em um único volume (repositório de backup, vídeo, dados de pesquisa) | RAID 60 com spans de 8 a 12 discos |
| Banco de dados, virtualização com muita escrita aleatória | RAID 10 ou SSD, não RAID 6/60 |
| Storage com ZFS (TrueNAS, Proxmox) | Várias vdevs RAIDZ2 (o "RAID 60" do ZFS) ou dRAID em pools muito grandes |

### Exemplos de dimensionamento

**Repositório de backup com 12 discos de 20 TB.** Um RAID 6 entrega 10 × 20 = 200 TB úteis e tolera 2 falhas. Um RAID 60 com 2 spans de 6 entregaria 160 TB. Aqui, RAID 6 costuma ser a escolha, com um hot spare e monitoramento ativo. Se esse repositório também for a cópia protegida contra ransomware, combine com [backup imutável](https://blog.tyar.com.br/backup-imutavel-storage-contra-ransomware/).

**Storage de 36 discos de 24 TB para mídia ou dados de pesquisa.** Um RAID 6 único não seria aconselhável: o rebuild leria 35 discos. RAID 60 com 3 spans de 12 entrega 30 × 24 = 720 TB, tolera até 2 falhas por span e limita cada rebuild a 11 discos.

**Estação de edição com 8 discos internos.** Em uma workstation com volume local grande, RAID 6 em um grupo é suficiente. Esse tipo de projeto, com controladora, gabinete e discos definidos pelo fluxo de trabalho, pode ser montado como [workstation sob medida com storage interno](https://workstations.tyar.com.br/).

### E o dRAID no ZFS?

Em pools ZFS com dezenas de discos, o dRAID é a alternativa moderna ao "RAIDZ2 em várias vdevs". Segundo a documentação do OpenZFS, ele é uma variante do RAIDZ com hot spares distribuídos "que permite resilvering mais rápido" e suporta resilver sequencial, cujo desempenho escala com o número de discos dividido pela largura do stripe. O custo é a largura de stripe fixa: a alocação mínima padrão é de 32 KB (D=8, setores de 4K), o que reduz capacidade útil e compressão com arquivos pequenos. A própria documentação recomenda uma special vdev espelhada se houver muitos blocos pequenos.

## Erros comuns

1. **Criar um RAID 6 com 24 ou mais HDDs grandes.** Funciona, mas o rebuild lê o array inteiro e pode levar dias com o servidor em produção.
2. **Spans grandes demais ou pequenos demais.** Spans de 4 ou 6 discos desperdiçam capacidade (até 50% em paridade). Spans de 16 ou mais trazem de volta o problema do rebuild longo.
3. **Achar que RAID 60 tolera "qualquer" falha de 4 discos.** Ele tolera 2 por span. Três falhas no mesmo grupo derrubam o volume.
4. **Não ter hot spare.** O rebuild só começa quando alguém troca o disco. Em arrays grandes, mantenha ao menos um spare global.
5. **Tratar RAID como backup.** RAID protege contra falha de disco, não contra exclusão, corrupção lógica ou ransomware.

## Como a Tyar pode ajudar

A Tyar projeta storages e servidores com o layout de RAID definido a partir do volume de dados, do perfil de acesso e da janela de rebuild aceitável, com marcas homologadas, controladoras compatíveis e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos entregues. Conheça as soluções de [storage corporativo](https://tyar.com.br/produtos/storage) e de [servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Huawei – RAID Controller Card User Guide (x86): RAID 0, 1, 5, 6, 10, 50 and 60 (controladora Broadcom MegaRAID 9460-16i)](https://support.huawei.com/enterprise/en/doc/EDOC1000163569/4671d970/raid-0-1-5-6-10-50-and-60)
- [Dell – Help Me Choose: RAID Configuration](https://www.dell.com/en-us/lp/hmc-raid-configuration)
- [Seagate – Exos hard drives data sheet (DS2046)](https://www.seagate.com/content/dam/seagate/assets/support/internal-hard-drive/enterprise-hard-drives/exos/exos-ds2046.1-2512-en_us_V2_en_IN.pdf)
- [OpenZFS – dRAID Howto](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Pool%20Structure/dRAID%20Howto.html)
