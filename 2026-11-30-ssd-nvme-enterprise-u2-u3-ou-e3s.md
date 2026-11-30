---
title: "SSD NVMe enterprise: U.2, U.3 ou E3.S, qual usar no servidor?"
slug: "ssd-nvme-enterprise-u2-u3-ou-e3s"
description: "SSD NVMe enterprise em U.2, U.3, E1.S ou E3.S? Compare conectores, linhas PCIe, potência, densidade e compatibilidade de backplane antes de comprar."
date: "2026-11-30"
author: "Equipe Tyar"
category: "Storage"
tags: ["SSD NVMe enterprise", "U.2", "U.3", "E3.S", "EDSFF", "E1.S", "PCIe 5.0"]
focus_keyword: "ssd nvme enterprise"
link_terms: ["U.3 tri-mode", "E3.S", "EDSFF", "formato de SSD NVMe"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/storage"
faq:
  - q: "Posso colocar um SSD U.2 em uma baia U.3?"
    a: "Não. Um SSD U.3 funciona em baia U.2, mas um SSD U.2 NVMe não funciona em host U.3, porque a pinagem das linhas de dados é diferente. Confira o tipo de backplane antes de comprar os discos."
  - q: "Qual a diferença entre U.2 e U.3?"
    a: "Os dois usam o formato 2,5 polegadas, 15 mm, conector SFF-8639 e PCIe x4. O U.3 segue o SFF-TA-1001 e é tri-mode: a mesma baia aceita SAS, SATA e NVMe por uma única controladora."
  - q: "E3.S substitui o U.2?"
    a: "É a tendência. O E3 (SFF-TA-1008) foi projetado para substituir o 2,5 polegadas em servidores de data center, com até 16 linhas PCIe e até 70 W, mas U.2/U.3 continuam muito usados e disponíveis."
  - q: "Quantos SSD E3.S cabem em um servidor 2U?"
    a: "Pela especificação, até 46 unidades E3.S de 7,5 mm ou 23 de 16,8 mm (2T) em um chassi 2U com montagem vertical. O número real depende do modelo do servidor."
---

# SSD NVMe enterprise: U.2, U.3 ou E3.S, qual usar no servidor?

Para a maioria dos servidores comprados hoje, a escolha do **SSD NVMe enterprise** depende do backplane: **U.3** é o padrão mais flexível em chassis 2,5" (aceita NVMe, SAS e SATA na mesma baia), enquanto **E3.S** é o formato da nova geração EDSFF, pensado para PCIe 5.0, mais densidade e melhor refrigeração. U.2 ainda funciona, mas um disco U.2 não funciona em baia U.3, e isso precisa ser conferido antes da compra.

Este artigo complementa o nosso comparativo [SSD enterprise ou SSD comum para servidor](https://blog.tyar.com.br/ssd-enterprise-ou-ssd-comum-para-servidor/), que trata de DWPD, PLP e latência. Aqui o foco é o **formato físico e a interface**.

## Resumo rápido

- **U.2 e U.3** têm o mesmo corpo (2,5", 15 mm), conector SFF-8639 e PCIe x4; o U.3 é tri-mode e compatível com hosts U.2, mas o contrário não vale.
- **E1.S** é o "M.2 do data center": pequeno, hot-plug, PCIe x4, até 25 W na geração PCIe 5.0.
- **E3.S** aceita x4, x8 ou x16 e perfis de até 70 W, e foi projetado para substituir o 2,5" em servidores de data center.
- Pela especificação, cabem até **46 E3.S de 7,5 mm em 2U**, contra baias 2,5" com backplane vertical que restringe o fluxo de ar.
- O mesmo SSD costuma sair em vários formatos: o Micron 9550 PRO (PCIe 5.0, 1 DWPD) é vendido em U.2, E1.S e E3.S.

## O que muda entre U.2, U.3, E1.S e E3.S?

Todos são SSDs NVMe de data center; o que muda é o encaixe mecânico, o conector, o número de linhas PCIe, a potência disponível e quantos discos cabem por unidade de rack.

| Formato | Especificação | Dimensões | Linhas PCIe | Potência | Densidade de referência |
|---|---|---|---|---|---|
| U.2 | SFF-8639 | 2,5" × 15 mm | x4 | tipicamente até 25 W | baias 2,5" frontais |
| U.3 | SFF-8639 + SFF-TA-1001 | 2,5" × 15 mm | x4 | tipicamente até 25 W | baias 2,5" tri-mode |
| E1.S | SFF-TA-1006 | 31,5 × 111,49 mm | x4 | 20 W ou 25 W | até 32 por 1U |
| E1.L | SFF-TA-1007 | 38,4 × 318,75 mm | x4 / x8 | 25 W ou 40 W | até 32 por 1U |
| E3.S | SFF-TA-1008 | 76 × 112,75 mm | x4 / x8 / x16 | até 70 W | até 46 (7,5 mm) ou 23 (16,8 mm) por 2U |
| E3.L | SFF-TA-1008 | 76 × 142,2 mm | x4 / x8 / x16 | até 70 W | maior capacidade por disco |

Os formatos EDSFF (E1 e E3) são hot-plug e acessíveis pela frente do servidor. Os conectores de borda SFF-TA-1002 e a pinagem SFF-TA-1009 já ganharam revisões com suporte a PCIe 6.0.

## U.2 ou U.3: qual a diferença na prática?

Fisicamente, nenhuma: mesmo tamanho, mesmo conector SFF-8639, mesmas quatro linhas PCIe. A diferença está na pinagem e no backplane.

- **U.3 é tri-mode.** Segue o padrão SFF-TA-1001 e permite que uma única controladora atenda SAS, SATA e NVMe na mesma baia. Isso simplifica o servidor: você não precisa decidir no dia da compra quantas baias serão NVMe e quantas serão SAS/SATA.
- **U.3 funciona em host U.2.** Os SSDs U.3 são retrocompatíveis.
- **U.2 não funciona em host U.3.** A pinagem das linhas de dados não coincide. Se o servidor tem backplane U.3 e você compra discos U.2 NVMe, eles não serão reconhecidos.

Regra simples: em servidor novo com backplane tri-mode, compre **U.3**. Em servidor antigo com backplane NVMe U.2, tanto U.2 quanto U.3 funcionam; prefira U.3 para reaproveitar os discos numa futura troca de servidor.

## Por que o mercado está migrando para EDSFF (E1.S e E3.S)?

O formato 2,5" nasceu para discos mecânicos. Com SSDs PCIe 5.0, três limitações começaram a pesar:

1. **Potência.** SSDs 2,5" SFF-8639 costumam chegar no máximo a 25 W. O E3 suporta perfis de até 70 W, o que deixa espaço para controladores mais rápidos e mais NAND.
2. **Refrigeração.** O backplane vertical das baias 2,5" bloqueia o ar. Em material apresentado na SNIA, a troca de U.2 por E3.S aparece com cerca de 75% mais área de abertura frontal, ~20% mais vazão de ar no sistema e ~40% menos perda de sinal. São números de fabricante, mas indicam a direção. Ainda segundo a mesma compilação técnica, o E1.S é até 3× mais eficiente termicamente que um U.2 de 7 mm.
3. **Densidade e linhas PCIe.** O E3.S aceita até x16 e cabe em maior quantidade no 2U. O E3.S 2T também é o formato usado por módulos de memória CXL, o que torna a mesma baia útil para expansão de memória.

Por isso o E3 foi descrito pelos fabricantes como o substituto do 2,5" em servidores de data center, e E3.S/E3.L já vêm substituindo U.2 em novas implantações. Isso não torna o U.2/U.3 obsoleto: ainda é o formato mais comum em servidores de uso geral e o mais fácil de repor.

### E o M.2?

M.2 continua útil para **boot** do sistema operacional (geralmente em par espelhado). Para dados, a SNIA aponta que o M.2 não é adequado para SSDs PCIe 5.0 de alta capacidade, e o E1.S ocupa esse papel no data center: mesmo desempenho de um U.2, mais capacidade que um M.2 e hot-plug.

## Exemplo: o mesmo SSD em formatos diferentes

O Micron 9550 ilustra como o formato é escolha do servidor, não do disco:

| Modelo | Formatos | Capacidades | Resistência | Desempenho (até) |
|---|---|---|---|---|
| 9550 PRO | U.2, E1.S, E3.S | 3,84 a 30,72 TB | 1 DWPD | 14 GB/s leitura, 10 GB/s gravação, 3,3 M IOPS leitura |
| 9550 MAX | U.2, E1.S | 3,2 a 25,6 TB | 3 DWPD | mesmos valores de pico |

Ambos são PCIe 5.0 x4, com consumo de até 18 W em leitura, dentro do envelope do 2,5". Ou seja: em PCIe 5.0 x4, o U.2/U.3 ainda dá conta do desempenho de um disco; a vantagem do E3.S aparece na **densidade por chassi**, no **fluxo de ar** e em discos futuros com mais linhas e mais potência.

## Como escolher o formato do SSD NVMe enterprise

1. **Comece pelo servidor, não pelo disco.** O backplane define o formato. Verifique se as baias são U.2 NVMe, U.3 tri-mode ou EDSFF, e quantas estão cabeadas para NVMe.
2. **Conte as linhas PCIe.** Cada SSD NVMe x4 consome 4 linhas da CPU ou de um switch PCIe. Em plataformas com muitas linhas, como as que comparamos em [Xeon 6 ou AMD EPYC para servidor](https://blog.tyar.com.br/xeon-6-ou-amd-epyc-qual-processador-para-servidor/), o número de linhas disponíveis define quantos NVMe podem ser ligados direto à CPU, sem switch.
3. **Defina a densidade necessária.** Para storage all-flash com muitos TB por rack, E3.S/E3.L ou E1.L fazem mais sentido. Veja quando o all-flash compensa em [storage all-flash ou híbrido](https://blog.tyar.com.br/storage-all-flash-ou-hibrido-qual-escolher/).
4. **Escolha a resistência pela carga.** O formato não muda o DWPD: o mesmo disco existe em 1 DWPD (leitura intensiva) e 3 DWPD (uso misto).
5. **Planeje a proteção.** Com NVMe, o RAID costuma ser por software (ZFS, mdadm, Storage Spaces) ou por controladora tri-mode. Revise os níveis em [RAID 0, 1, 5, 6 e 10: qual escolher](https://blog.tyar.com.br/raid-0-1-5-6-10-qual-escolher/).
6. **Pense na reposição.** U.2/U.3 é o formato mais difundido em servidores de uso geral; com EDSFF, confirme com o fabricante do servidor quais discos são homologados.

### Dimensionamento prático por cenário

| Cenário | Formato sugerido | Por quê |
|---|---|---|
| Servidor de virtualização ou banco de dados, 2U | U.3 tri-mode | Flexibilidade para misturar NVMe e SAS; reposição simples |
| Storage all-flash de alta capacidade | E3.S / E3.L | Mais TB por U e melhor fluxo de ar |
| Servidor 1U denso (cache, edge, hiperconvergência) | E1.S | Muitos discos em 1U, hot-plug |
| Servidor de GPU para IA (scratch/dataset local) | E3.S ou U.3 | Alta vazão local; veja [storage para IA](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/) |
| Workstation de alto desempenho | M.2 ou U.2 via adaptador | Poucos discos, sem backplane |

Em estações de trabalho, a lógica é outra: poucos discos, quase sempre M.2. Se o seu caso é uma máquina individual de alto desempenho, uma [workstation sob medida com NVMe dimensionado para a carga](https://workstations.tyar.com.br/) costuma resolver melhor do que adaptar formatos de servidor.

## Erros comuns

- **Comprar U.2 para backplane U.3.** Não funciona. Confira o manual do servidor.
- **Assumir que toda baia 2,5" é NVMe.** Muitos servidores têm só parte das baias cabeadas para NVMe.
- **Escolher E3.S sem servidor compatível.** O E3.S usa outro conector (SFF-TA-1002) e exige baias EDSFF no chassi.
- **Ignorar o fluxo de ar.** SSD PCIe 5.0 aquece; tampas cegas e ventilação do chassi precisam estar corretas.
- **Usar M.2 para dados críticos em servidor.** Deixe o M.2 para boot espelhado; para dados, use formatos hot-plug de data center (U.3, E1.S, E3.S).

## Como a Tyar pode ajudar

A Tyar projeta servidores e storages com o backplane, as linhas PCIe e o formato de SSD certos para a sua carga, com marcas homologadas e suporte pós-venda. São mais de 25 anos de experiência e +3.600 projetos entregues.

Conheça nossas soluções de [Storage](https://tyar.com.br/produtos/storage) e de [Servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Glenn K. Lockwood – NVMe drive form factors](https://glennklockwood.com/garden/nvme-drive)
- [KIOXIA – EDSFF: a new SSD form factor](https://americas.kioxia.com/en-us/business/ssd/solution/edsff.html)
- [Quarch – What you need to know about U.3](https://quarch.com/news/what-you-need-know-about-u3)
- [SNIA – The Latest on Form Factors (CMSS24)](https://www.snia.org/sites/default/files/SSSI/CMSS24/CMSS24-Hands-The-Latest-on-Form-Factors.pdf)
- [StorageReview – The future of SSD form factors](https://www.storagereview.com/news/the-future-of-ssd-form-factors)
- [AnandTech – Micron launches 9550 PCIe Gen5 SSDs](https://at-web1.www.anandtech.com/show/21488/micron-launches-9550-pcie-gen5-ssds-14-gbs-with-massive-endurance)
