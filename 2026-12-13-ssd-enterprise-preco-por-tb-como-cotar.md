---
title: "SSD enterprise: preço por TB e como cotar para servidor"
slug: "ssd-enterprise-preco-por-tb-como-cotar"
description: "Quanto custa o TB de SSD enterprise em 2026, por que o preço subiu tanto, como comparar por TB útil e o que pedir na cotação de SSD para servidor."
date: "2026-12-13"
author: "Equipe Tyar"
category: "Decisão de compra"
tags: ["SSD enterprise preço", "preço por TB", "cotação de SSD", "NAND", "TrendForce", "DWPD", "tiering"]
focus_keyword: "ssd enterprise preço"
link_terms: ["preço de SSD enterprise", "preço por TB útil", "cotação de SSD para servidor"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/storage"
faq:
  - q: "Quanto custa o TB de SSD enterprise em 2026?"
    a: "Depende muito do modelo e do momento. Em agosto de 2026, uma revendedora americana encontrou SSDs NVMe U.2 novos entre US$ 300 e US$ 1.172 por TB, e o índice da VDURA apontava um SSD TLC de 30 TB a US$ 22.600 (cerca de US$ 750/TB). Em 2025 o mesmo disco custava perto de US$ 3.000."
  - q: "Por que o SSD enterprise ficou tão caro?"
    a: "A demanda de data centers de IA esgotou a oferta de NAND. Segundo a TrendForce, os preços de contrato de SSD enterprise subiram cerca de 80% no 1º trimestre de 2026, 48% a 53% no 2º e quase 20% no 3º."
  - q: "Qual o preço certo para comparar duas cotações de SSD?"
    a: "Compare o preço por TB útil, não o preço por disco: divida o custo total dos discos pela capacidade que sobra depois do RAID, considerando a mesma classe de resistência (DWPD), interface e garantia."
  - q: "Vale esperar o preço do SSD cair?"
    a: "Só se o projeto puder esperar. A TrendForce projeta estabilidade ou leve queda (0% a -5%) nos preços de contrato de NAND no 1º trimestre de 2027, mas o fornecimento segue apertado e cotações têm validade curta."
---

# SSD enterprise: preço por TB e como cotar para servidor

O preço do SSD enterprise mais do que quintuplicou entre meados de 2025 e o segundo semestre de 2026: um SSD TLC de 30 TB que custava cerca de US$ 3.000 chegou a US$ 22.600 no índice da VDURA de agosto de 2026, algo perto de US$ 750 por TB. Com esse cenário, a forma certa de comprar é comparar **preço por TB útil** (depois do RAID), pedir a **resistência (DWPD) que a carga realmente usa** e combinar SSD com HDD em camadas, em vez de pagar flash para dado frio.

## Resumo rápido

- **Alta histórica:** segundo a TrendForce, o preço de contrato de SSD enterprise subiu cerca de 80% no 1º tri de 2026, 48% a 53% no 2º e quase 20% no 3º.
- **Faixa de mercado:** em agosto de 2026, SSD NVMe U.2 novo foi encontrado entre US$ 300 e US$ 1.172 por TB no varejo americano; HDD nearline, perto de US$ 25/TB.
- **Compare por TB útil:** o mesmo disco sai 50% mais caro por TB útil em RAID 10 do que em RAID 6 com 8 discos.
- **Não pague DWPD sobrando:** leitura intensiva (1 DWPD) entrega mais capacidade pelo mesmo valor que uso misto (3 DWPD).
- **Cotação vale pouco tempo:** a Gartner relatou fornecedores com cotações válidas por apenas uma semana.

## Por que o preço do SSD enterprise disparou em 2026?

O motivo é a demanda de infraestrutura de IA. Data centers passaram a consumir NAND em volume para datasets, checkpoints, bancos vetoriais e cache de inferência, e a oferta não acompanhou. A Kioxia declarou que toda a sua produção de NAND de 2026 estava vendida, e o CEO da Phison chegou a dizer que a escassez pode durar uma década.

A sequência de preços de contrato medida pela TrendForce mostra o tamanho do choque:

| Trimestre | Variação do preço de contrato de SSD enterprise | Fonte |
|---|---|---|
| 1º tri 2026 | cerca de +80% | TrendForce (via Astute Group) |
| 2º tri 2026 | +48% a +53% | TrendForce, relatório 2Q26 |
| 3º tri 2026 | quase +20% | TrendForce (via Dataconomy) |
| 1º tri 2027 (projeção NAND) | 0% a -5% | TrendForce (via PCSP) |

O dinheiro acompanhou: no 3º trimestre de 2026 a receita dos cinco maiores fornecedores de SSD enterprise somou US$ 55,69 bilhões, alta de 48,2% sobre o trimestre anterior, recorde segundo a TrendForce.

O HDD também subiu, mas muito menos. No índice da VDURA, o HDD de 30 TB foi de US$ 495 no 3º tri de 2025 para US$ 1.216 em agosto de 2026. Mesmo assim, o TB em flash custava 18,6 vezes o TB em disco. Seagate e Western Digital informaram a investidores que a produção de HDD nearline está praticamente alocada até 2027.

## Quanto custa o TB de SSD enterprise hoje?

Não existe um preço único. Os números públicos mais citados vêm de duas fontes diferentes, e as duas são de empresas com interesse comercial, o que vale ter em mente:

| Referência | Data | Preço | Preço por TB (aprox.) |
|---|---|---|---|
| SSD TLC 30 TB (índice VDURA) | 3º tri 2025 | US$ 3.460 | ~US$ 115 |
| SSD TLC 30 TB (índice VDURA) | 1º tri 2026 | US$ 17.500 | ~US$ 583 |
| SSD TLC 30 TB (índice VDURA) | ago/2026 | US$ 22.600 | ~US$ 753 |
| SSD QLC 30 TB (índice VDURA) | 1º tri 2026 | US$ 15.121 | ~US$ 504 |
| SSD NVMe U.2 novo, varejo EUA (PCSP) | ago/2026 | — | US$ 300 a US$ 1.172 |
| HDD nearline 30 TB (índice VDURA) | ago/2026 | US$ 1.216 | ~US$ 40 |

A amplitude de US$ 300 a US$ 1.172 por TB para o mesmo formato mostra por que pedir "o preço do SSD" não basta. Capacidade, geração PCIe, DWPD, marca e disponibilidade mudam o valor por TB em até quatro vezes. No Brasil, entram ainda câmbio, impostos de importação e o prazo de entrega do distribuidor; por isso a única referência confiável em reais é a cotação formal do projeto.

## Como comparar cotações: preço por TB útil

O erro mais comum é comparar preço por disco ou por TB bruto. O que importa é quanto você paga por TB que sobra para dados depois da proteção:

**Preço por TB útil = custo total dos discos ÷ capacidade útil após RAID (ou erasure coding)**

Exemplo com 8 SSDs de 15,36 TB (122,88 TB brutos):

| Layout | Capacidade útil | Eficiência | Custo relativo por TB útil |
|---|---|---|---|
| RAID 6 (8 discos) | 92,16 TB | 75% | 1,00 |
| RAID 10 (8 discos) | 61,44 TB | 50% | 1,50 |
| RAID 5 (8 discos) | 107,52 TB | 87,5% | 0,86 |

Com o TB de flash a centenas de dólares, a diferença de 50% entre RAID 10 e RAID 6 vira o maior item da proposta. Isso não quer dizer que RAID 10 esteja errado: ele reconstrói mais rápido e entrega mais desempenho de escrita. Quer dizer que a escolha precisa ser consciente. Revise os trade-offs em [RAID 0, 1, 5, 6 e 10: qual escolher](https://blog.tyar.com.br/raid-0-1-5-6-10-qual-escolher/) e reserve ainda 10% a 20% de espaço livre no volume.

## O que pedir na cotação de SSD para servidor

Para que duas propostas sejam comparáveis, a cotação deve trazer, para cada disco:

1. **Modelo e part number do fabricante do servidor**, não só da marca do SSD. Discos homologados têm firmware e monitoramento suportados.
2. **Capacidade e formato** (U.2, U.3, E1.S, E3.S). Um SSD U.2 não funciona em baia U.3, como explicamos em [SSD NVMe enterprise U.2, U.3 ou E3.S](https://blog.tyar.com.br/ssd-nvme-enterprise-u2-u3-ou-e3s/).
3. **Classe de resistência (DWPD) e TBW**, com o prazo de garantia.
4. **PLP (proteção contra queda de energia)** declarada no datasheet.
5. **Interface e geração** (SATA, SAS, NVMe PCIe 4.0 ou 5.0).
6. **Prazo de entrega e validade da proposta.** Em 2026, a Gartner relatou cotações válidas por apenas uma semana.
7. **Garantia e SLA de troca** do disco no servidor, alinhados ao contrato do equipamento.

Se a diferença entre SSD de data center e SSD de consumo ainda não estiver clara para quem aprova a compra, vale o comparativo [SSD enterprise ou SSD comum para servidor](https://blog.tyar.com.br/ssd-enterprise-ou-ssd-comum-para-servidor/), que explica DWPD, PLP e latência.

## Como reduzir o custo sem perder desempenho

**Dimensione o DWPD pela carga medida.** Some o volume gravado por dia e divida pela capacidade útil. Arquivos, repositórios, VDI de leitura e datasets de IA costumam caber em 1 DWPD; bancos transacionais, cache e logs pedem uso misto. Pagar 3 DWPD para dado de leitura é comprar resistência que nunca será usada.

**Use camadas (tiering).** Deixe em NVMe só o que é quente (VMs, bancos, índices, cache) e leve dados frios, arquivos e backup para HDD nearline ou storage de objetos. No exemplo de 100 TB úteis da PCSP, uma solução com 10 TB de NVMe e 90 TB em HDD custou cerca de um quinto da opção toda em NVMe novo. O artigo [storage all-flash ou híbrido](https://blog.tyar.com.br/storage-all-flash-ou-hibrido-qual-escolher/) mostra quando cada arquitetura compensa.

**Compre a capacidade do ciclo, não a de cinco anos.** Com preço volátil, faz sentido comprar o necessário para 12 a 24 meses, com servidor e backplane que aceitem expansão. Para workstations, onde poucos discos M.2 resolvem, o raciocínio é parecido: configure a [workstation sob medida com o NVMe certo para a carga](https://workstations.tyar.com.br/) em vez de superdimensionar.

**Coloque o storage no TCO.** O disco é ativo depreciável, e o custo por TB útil entra na comparação com nuvem. Veja como fazer a conta em [servidor próprio ou nuvem: como calcular o TCO](https://blog.tyar.com.br/servidor-proprio-ou-nuvem-como-calcular-tco/) e as regras fiscais em [depreciação de servidores e computadores](https://blog.tyar.com.br/depreciacao-de-servidores-e-computadores-taxa-e-vida-util/).

## Erros comuns

- **Comparar preço por disco.** Discos de capacidades diferentes só se comparam por TB útil.
- **Tomar um índice como preço de mercado.** Os números da VDURA são um índice de uma empresa que vende sistemas mistos de SSD e HDD; servem para ver tendência, não para fechar orçamento.
- **Esperar a cotação "envelhecer".** Com validade curta, aprovar devagar pode significar recotar mais caro.
- **Trocar SSD enterprise por SSD de consumo para economizar.** Sem PLP e com DWPD baixo, a economia some na primeira falha ou no desgaste precoce.
- **Comprar disco fora da lista de compatibilidade do servidor.** Alguns fabricantes tratam discos de terceiros de forma diferente no monitoramento e no suporte.

## Como a Tyar pode ajudar

A Tyar dimensiona o storage a partir da carga real: medimos o volume gravado, definimos a classe de SSD, o layout de RAID e as camadas de SSD e HDD, e cotamos discos homologados com prazo e validade claros. São mais de 25 anos de experiência, +3.600 projetos e suporte pós-venda.

Conheça nossas soluções de [Storage](https://tyar.com.br/produtos/storage) e de [Servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Dataconomy – Enterprise SSD revenue hits record $55.69 billion on AI demand (TrendForce, dez/2026)](https://dataconomy.com/2026/12/08/enterprise-ssd-revenue-hits-record-5569-billion-on-ai-demand/)
- [TrendForce – Enterprise SSD Contract Price 2Q26](https://www.trendforce.com/research/download/RP260427NK)
- [Astute Group – AI memory shortage drives enterprise SSD prices up 80%](https://www.astutegroup.com/news/memory-shortages/ai-memory-shortage-drives-enterprise-ssd-prices-up-80/)
- [Tom's Hardware – Enterprise SSDs cost 18.6 times more than HDDs as 30TB drives hit $22,600](https://www.tomshardware.com/pc-components/ssds/enterprise-ssds-now-cost-18-times-more-than-hard-drives-per-terabyte)
- [Tom's Hardware – Vdura hikes its enterprise SSD pricing](https://www.tomshardware.com/pc-components/ssds/vdura-sharply-revises-its-enterprise-ssd-pricing-figures)
- [Forbes – SSD storage capacity prices are over 20 times HDD storage capacity prices](https://www.forbes.com/sites/tomcoughlin/2026/04/16/ssd-storage-capacity-prices-are-over-20-times-hdd-storage-capacity-prices/)
- [PCSP – Enterprise SSD prices 2026: server storage buying guide](https://pcserverandparts.com/news/enterprise-ssd-prices-2026-server-storage-buying-guide/)
