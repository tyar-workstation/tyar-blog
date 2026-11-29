---
title: "Threadripper PRO ou Xeon 600: qual processador para workstation"
slug: "threadripper-pro-ou-xeon-600-processador-workstation"
description: "Threadripper PRO 9000 WX ou Xeon 600? Compare núcleos, canais de memória, linhas PCIe 5.0 e plataforma para escolher a CPU certa da sua workstation."
date: "2026-11-29"
author: "Equipe Tyar"
category: "Workstations"
tags: ["Threadripper PRO 9000 WX", "Xeon 600", "Granite Rapids-WS", "WRX90", "W890", "PCIe 5.0", "processador para workstation"]
focus_keyword: "threadripper pro ou xeon"
link_terms: ["Threadripper PRO", "Xeon 600", "processador para workstation", "WRX90"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/workstations"
faq:
  - q: "Threadripper PRO ou Xeon 600: qual tem mais núcleos?"
    a: "O Threadripper PRO 9995WX chega a 96 núcleos e 192 threads. O topo da linha Xeon 600, o 698X, tem 86 núcleos e 172 threads."
  - q: "Quantas linhas PCIe 5.0 cada plataforma oferece?"
    a: "Nos modelos superiores, as duas chegam a 128 linhas PCIe 5.0 vindas da CPU. Na AMD isso exige a placa WRX90; no Intel, os modelos de entrada do Xeon 600 ficam com 80 linhas e 4 canais de memória."
  - q: "Qual processador é melhor para uma workstation com várias GPUs?"
    a: "Qualquer um com 128 linhas PCIe 5.0 e 8 canais de memória: Threadripper PRO em placa WRX90 ou Xeon 600 dos modelos superiores. O que decide é o número de GPUs, a memória necessária e a certificação do software."
  - q: "Posso usar Threadripper PRO 9000 WX em placa TRX50?"
    a: "Sim. A AMD informa que a TRX50 aceita os PRO 9000 WX, mas a plataforma fica limitada a 4 canais de memória, até 1 TB de RAM e 80 linhas PCIe 5.0."
---

# Threadripper PRO ou Xeon 600: qual processador escolher para a sua workstation

Para workstations com muitas GPUs, muita memória e cargas paralelas pesadas, as duas plataformas atuais chegam ao mesmo teto de 128 linhas PCIe 5.0 e 8 canais de DDR5. O Threadripper PRO 9000 WX vence em número de núcleos (até 96) e em clock máximo (até 5,4 GHz), enquanto o Xeon 600 traz AMX com FP16 e uma escada de modelos mais longa, que começa em 12 núcleos. A escolha certa depende menos da marca e mais de quantas GPUs, quanta RAM e qual software a máquina vai rodar.

## Resumo rápido

- **Teto de núcleos:** Threadripper PRO 9995WX com 96 núcleos; Xeon 698X com 86 núcleos.
- **I/O:** ambos chegam a 128 linhas PCIe 5.0 nos modelos superiores; na AMD isso depende da placa WRX90, no Intel dos SKUs de 8 canais.
- **Memória:** WRX90 suporta até 2 TB de DDR5-6400 RDIMM; o Xeon 600 suporta DDR5-6400 e MRDIMM de até 8.000 MT/s no 698X.
- **Entrada da linha:** o Xeon 600 começa em 12 núcleos (Xeon 634); o Threadripper PRO 9000 WX começa em 16 núcleos (9955WX).
- **Regra prática:** escolha primeiro GPUs, RAM e certificação do software; o processador vem depois.

## O que mudou nas duas plataformas?

A AMD lançou a série Threadripper PRO 9000 WX (Zen 5) em julho de 2025, para as plataformas WRX90 e TRX50. A Intel respondeu em fevereiro de 2026 com o Xeon 600 (Granite Rapids-WS), que substitui os Xeon W-2500 e W-3500 e encerra a marca "Xeon W". O Xeon 600 usa núcleos Redwood Cove no processo Intel 3, socket LGA 4710 e chipset W890.

Na prática, pela primeira vez em alguns anos, as duas fabricantes disputam o mesmo segmento com especificações de plataforma muito parecidas. Isso muda a conversa: em vez de "qual tem mais recursos", a pergunta passa a ser "qual modelo cabe no meu fluxo de trabalho".

## Comparativo técnico: Threadripper PRO 9000 WX × Xeon 600

| Item | Threadripper PRO 9000 WX | Xeon 600 (Granite Rapids-WS) |
|---|---|---|
| Lançamento | Julho de 2025 | Fevereiro de 2026 |
| Núcleos | 16 a 96 | 12 a 86 |
| Clock máximo | até 5,4 GHz (todos os modelos) | até 4,8 GHz (698X) |
| TDP | 350 W em todos os modelos | 150 W (634) a 350 W (698X/696X), turbo até 420 W |
| Canais de memória | 8 (WRX90) ou 4 (TRX50) | 8 nos modelos superiores, 4 nos de entrada |
| Memória máxima | até 2 TB DDR5-6400 RDIMM (WRX90) | DDR5-6400; MRDIMM até 8.000 MT/s (698X); 2 DIMMs por canal |
| PCIe 5.0 da CPU | até 128 (WRX90) ou 80 (TRX50) | até 128 nos modelos superiores, 80 nos de entrada |
| Recursos de IA na CPU | AVX-512 | AMX com suporte a FP16, INT8 e BF16 |
| Plataforma | WRX90 / TRX50 | W890, CXL 2.0 |

Fontes: blog oficial da AMD, ServeTheHome e TechSpot (links ao final).

### Linha Threadripper PRO 9000 WX

| Modelo | Núcleos/threads | Clock base | Cache L3 |
|---|---|---|---|
| 9995WX | 96/192 | 2,5 GHz | 384 MB |
| 9985WX | 64/128 | 3,2 GHz | 256 MB |
| 9975WX | 32/64 | 4,0 GHz | 128 MB |
| 9965WX | 24/48 | 4,2 GHz | 128 MB |
| 9955WX | 16/32 | 4,5 GHz | 64 MB |

### Linha Xeon 600

São 11 modelos, de 12 a 86 núcleos. Os seis com sufixo "X" (698X, 696X, 678X, 676X, 674X e 658X) são desbloqueados; 656, 654, 638, 636 e 634 são bloqueados. O 698X tem 86 núcleos, 336 MB de cache L3, clock base de 2,0 GHz e boost de 4,8 GHz. O 696X tem 64 núcleos, o 678X tem 48 e o 676X tem 32.

Um detalhe importante: os modelos de entrada do Xeon 600 trabalham com 4 canais de memória e 80 linhas PCIe. Quem precisa de 8 canais e 128 linhas deve olhar para os modelos superiores.

## Quantas linhas PCIe e canais de memória você realmente precisa?

Esse é o ponto que mais pesa na escolha e o mais negligenciado. Cada GPU profissional ocupa um slot x16. Some a isso SSDs NVMe (x4 cada) e uma placa de rede de 25/100 GbE (x8 ou x16):

| Configuração | Linhas PCIe 5.0 aproximadas | Plataforma indicada |
|---|---|---|
| 1 GPU + 2 NVMe + rede 10 GbE onboard | cerca de 24 | Qualquer uma, inclusive TRX50 ou Xeon 600 de entrada |
| 2 GPUs + 4 NVMe + rede 25 GbE | cerca de 56 | TRX50 / Xeon 600 de 80 linhas |
| 4 GPUs + 4 NVMe + rede 100 GbE | cerca de 96 | WRX90 / Xeon 600 de 128 linhas |

Com memória, a lógica é parecida. Oito canais dobram a largura de banda em relação a quatro, o que pesa em simulação, ciência de dados e cargas que não cabem no cache. Se a aplicação precisa de mais de 1 TB de RAM, a TRX50 já fica de fora. Vale ainda lembrar que as duas plataformas suportam memória registrada (RDIMM) com ECC; explicamos os motivos em [memória ECC em workstation: vale a pena?](https://blog.tyar.com.br/memoria-ecc-em-workstation-vale-a-pena/).

## Qual processador para cada tipo de trabalho?

**CAD e modelagem paramétrica.** Softwares como SolidWorks e Revit dependem muito de um só núcleo durante a modelagem. Aqui um processador com muitos núcleos nem sempre compensa; veja o raciocínio completo em [workstation para SolidWorks: como escolher](https://blog.tyar.com.br/workstation-para-solidworks-como-escolher/). Se a mesma máquina também faz simulação ou render, um Threadripper PRO 9965WX/9975WX ou um Xeon 658X/676X equilibra as duas coisas.

**Renderização em CPU, simulação e fotogrametria.** Escalam bem com núcleos. Os modelos de 64 a 96 núcleos fazem diferença real em render por CPU, como mostramos no [guia de workstation para renderização 3D](https://blog.tyar.com.br/workstation-para-renderizacao-3d-guia/).

**IA, ciência de dados e multi-GPU.** O processador quase nunca é o gargalo do treino; o que importa é ter linhas PCIe para todas as GPUs, memória suficiente para pré-processamento e NVMe rápido. Nesse caso, WRX90 ou Xeon 600 de 128 linhas. O AMX com FP16 do Xeon 600 pode ajudar em inferência leve rodando na CPU. Detalhamos a configuração em [workstation para ciência de dados: como configurar](https://blog.tyar.com.br/workstation-para-ciencia-de-dados-como-configurar/).

**Tempo real e Unreal Engine.** Clock alto e GPU forte pesam mais que núcleos extras; veja [workstation para Unreal Engine 5](https://blog.tyar.com.br/workstation-para-unreal-engine-5-como-escolher/).

### Exemplo prático de dimensionamento

Um escritório de engenharia quer uma máquina para modelar em CAD durante o dia e rodar simulações FEA e render à noite, com 2 GPUs e 512 GB de RAM. Precisa de cerca de 40 a 50 linhas PCIe e de 8 canais para a banda de memória das simulações. Uma opção é Threadripper PRO de 32 núcleos em WRX90; outra é Xeon 600 de 32 núcleos (676X) com 8 canais. A decisão final passa por certificação do software, disponibilidade de placa-mãe homologada e prazo de entrega. Para fechar essa conta com base no seu software, peça uma [workstation sob medida com orçamento em 1 dia útil](https://workstations.tyar.com.br/).

## Erros comuns na escolha do processador

1. **Comprar núcleos que o software não usa.** Um modelador paramétrico com 96 núcleos ocupa poucos e deixa o restante parado.
2. **Ignorar a placa-mãe.** Um Threadripper PRO em placa TRX50 perde metade dos canais de memória e fica com 80 linhas PCIe.
3. **Escolher Xeon 600 de entrada para multi-GPU.** Os modelos menores têm 4 canais e 80 linhas, o que limita configurações com 4 GPUs.
4. **Subestimar energia e refrigeração.** Os modelos topo têm TDP de 350 W (até 420 W em turbo no Xeon 698X), além das GPUs. Fonte, gabinete e ventilação precisam ser dimensionados juntos.
5. **Comparar com PC gamer.** Plataformas de consumo não têm as linhas PCIe nem a memória registrada dessas linhas; veja [workstation ou PC gamer para trabalho](https://blog.tyar.com.br/workstation-ou-pc-gamer-para-trabalho/).

## Como escolher em 4 passos

1. Liste os softwares e verifique como cada um usa núcleos e se exige certificação de hardware.
2. Defina número de GPUs, SSDs e placas de rede e some as linhas PCIe.
3. Calcule a RAM necessária e decida entre 4 e 8 canais.
4. Só então escolha o modelo: o menor que atende aos passos 2 e 3 com folga para crescer.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega workstations com Threadripper PRO ou Xeon, usando marcas homologadas e com consultoria desde o primeiro contato. São mais de 25 anos de experiência e mais de 18.700 máquinas entregues. Conheça as configurações na página de [workstations da Tyar](https://tyar.com.br/produtos/workstations) e, se o projeto for para IA, veja também as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial).

---

**Fontes:**

- [AMD: AMD introduces new Zen 5-based Ryzen Threadripper PRO](https://www.amd.com/en/blogs/2025/amd-introduces-new-zen-5-based-ryzen-threadripper-pro.html)
- [KitGuru: AMD reveals Ryzen Threadripper PRO 9000WX specs and pricing](https://www.kitguru.net/components/cpu/joao-silva/amd-reveals-ryzen-threadripper-pro-9000wx-specs-and-pricing/)
- [ServeTheHome: Intel announces Xeon 600 series Granite Rapids for workstations](https://www.servethehome.com/intel-announces-xeon-600-series-granite-rapids-for-workstations/)
- [TechSpot: Intel unveils Xeon 600 Granite Rapids workstation CPUs](https://www.techspot.com/news/111177-intel-unveils-xeon-600-granite-rapids-workstation-cpus.html)
