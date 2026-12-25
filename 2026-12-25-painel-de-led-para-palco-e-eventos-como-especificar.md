---
title: "Painel de LED para palco e eventos: como especificar"
slug: "painel-de-led-para-palco-e-eventos-como-especificar"
description: "Painel de LED para palco: como definir pixel pitch, brilho em nits, refresh rate para câmera, peso, energia, processadora e media server, e quando locar."
date: "2026-12-25"
author: "Equipe Tyar"
category: "MediaServer Watchout"
tags: ["painel de LED para palco", "pixel pitch", "nits", "refresh rate", "processadora de LED", "IP65", "Watchout"]
focus_keyword: "painel de LED para palco"
link_terms: ["painel de LED para palco", "processadora de LED", "LED para eventos"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/mediaserver-watchout"
faq:
  - q: "Qual pixel pitch usar em um painel de LED para palco?"
    a: "Depende da distância do público mais próximo. As regras de mercado vão de cerca de 1 m por milímetro de pitch (PRG) a 1,5 a 2 m por milímetro (Dynamo). Um painel de 2,6 mm, por exemplo, fica confortável a partir de 4 a 5 m."
  - q: "Quantos nits precisa ter um painel de LED para evento?"
    a: "Para interior, fornecedores trabalham na faixa de 800 a 1.200 nits; para exterior, de 3.500 a 6.000 nits ou mais, com proteção IP65 na face frontal."
  - q: "Qual refresh rate pedir se o evento for filmado ou transmitido?"
    a: "O mínimo recomendado pelo mercado é 3.840 Hz, medido no brilho real de operação. Para câmeras em alta taxa de quadros, fala-se em 7.680 Hz ou mais."
  - q: "Quantas portas de processadora um painel de LED precisa?"
    a: "Some o total de pixels da parede e divida pela capacidade por porta. Em processadoras NovaStar de entrada, a referência é cerca de 650 mil pixels por porta gigabit, usando no máximo cerca de 85% dela."
---

# Painel de LED para palco e eventos: como especificar

Para especificar um **painel de LED para palco**, comece pela distância do público mais próximo (que define o pixel pitch), depois pelo ambiente (interior pede cerca de 1.000 nits; exterior, 3.500 nits ou mais com IP65) e pelo uso de câmeras (refresh de pelo menos 3.840 Hz). Em seguida, feche a parte que mais derruba eventos: peso e estrutura, energia, capacidade da processadora e o media server que vai gerar o conteúdo.

## Resumo rápido

- **Pixel pitch:** sai da distância do público. Regras de mercado vão de 1 m a 2 m por milímetro de pitch.
- **Brilho:** 800 a 1.200 nits em interior; 3.500 a 6.000+ nits em exterior, com IP65 na frente.
- **Câmera:** evento filmado ou transmitido pede refresh de 3.840 Hz ou mais, medido no brilho de operação.
- **Infraestrutura:** peso por m², potência máxima por m² e pixels por porta da processadora entram na especificação, não no improviso da montagem.
- **Locar ou comprar:** uso recorrente no mesmo espaço favorece a compra; eventos esporádicos e formatos variados favorecem a locação.

Se ainda não está claro se LED é a melhor escolha, veja o comparativo [painel de LED ou projeção para museus e eventos](https://blog.tyar.com.br/painel-de-led-ou-projecao-qual-escolher/). Para instalações fixas com público encostando na tela, o artigo sobre [painel de LED para museus e encapsulamento COB, GOB ou SMD](https://blog.tyar.com.br/painel-de-led-para-museus-como-especificar/) aprofunda a proteção dos módulos. Aqui o foco é palco, show, convenção e feira.

## Qual pixel pitch usar no palco?

O pixel pitch é a distância, em milímetros, entre o centro de dois pixels. Quanto menor, mais perto o público pode ficar sem ver a "grade" de LEDs, e mais caro fica o painel. Não existe fórmula definitiva: a própria 4Wall diz que não há uma regra exata e cita guias de 3 pés ou 3 metros por milímetro de pitch. As referências mais usadas:

| Fonte | Regra de distância mínima | Painel de 2,6 mm |
|---|---|---|
| PRG Gear | ~1 m por mm de pitch | ~2,6 m |
| MarketScale (PixelFLEX) | ~1 jarda (0,91 m) por mm | ~2,4 m |
| Dynamo | pitch × 1,5 a 2,0 (em metros) | 4 a 5 m |
| 4Wall | até 3 m por mm (guia conservador) | ~7,8 m |

Na prática, use a regra mais conservadora para a primeira fila que importa (plateia VIP, câmera fechada no apresentador) e a mais permissiva para áreas de público distante. A PRG divide o mercado em pitch baixo (1 a 3 mm), médio (3 a 5 mm) e alto (acima de 5 mm).

O conteúdo também pesa. Segundo a 4Wall, texto estático e cores chapadas pedem pitch mais fino; vídeo em movimento tolera pitch maior. Por isso uma convenção com slides de planilha precisa de mais resolução que um show com conteúdo de VJ. A 4Wall lista 1,5, 1,9, 2,5 e 2,8 mm como opções comuns de locação em interior, e lembra que um painel de 12 m a 8 mm pode funcionar muito bem em show grande, porque o público está longe.

### Exemplo: quantos pixels tem o painel?

Para um fundo de palco de 8 m × 4,5 m com gabinetes de 500 × 500 mm em pitch de 2,6 mm:

| Item | Valor |
|---|---|
| Gabinetes | 16 × 9 = 144 |
| Pixels por gabinete (500 ÷ 2,6) | ~192 × 192 |
| Resolução total | ~3.072 × 1.728 |
| Total de pixels | ~5,3 milhões |

Esse número define processadora e media server, como veremos abaixo. A 4Wall faz a mesma conta para uma parede de cerca de 7,9 × 4,6 m: 2.816 × 1.584 pixels a 2,8 mm e 4.096 × 2.304 a 1,9 mm.

## Quantos nits o painel precisa ter?

| Ambiente | Brilho de referência | Proteção |
|---|---|---|
| Interior (auditório, centro de convenções, estúdio) | ~1.000 nits (4Wall); 800 a 1.200 nits (Dynamo) | Não exige IP |
| Exterior (festival, fachada, evento a céu aberto) | 4.000 a 6.000+ nits (4Wall); 3.500+ nits (Dynamo) | IP65 na frente (a Dynamo cita IP54 na traseira) |

Mais brilho não é sempre melhor. Em interior, o painel quase nunca roda a 100%, e dimerizar demais reduz o refresh efetivo e piora os tons escuros, segundo a Learn Stage Lighting. Peça ao fornecedor o desempenho no brilho em que o painel vai realmente operar.

## Refresh rate: o evento vai ser filmado?

Quase todo evento corporativo hoje é transmitido, gravado ou fotografado pelo público. Câmeras com sensor CMOS leem a imagem linha a linha; com refresh baixo, aparecem faixas escuras no vídeo. A Planar explica que partes do sensor capturam quatro pulsos do LED e outras apenas três.

- **Mínimo para evento filmado:** 3.840 Hz (Learn Stage Lighting; a Dynamo usa o mesmo número para eventos com câmera).
- **Câmeras em alta taxa de quadros ou produção virtual:** 7.680 Hz ou mais.
- **Scan ratio:** a PRG alerta que a varredura influencia o risco de moiré na câmera, e a Planar mostra que uma varredura mais baixa (1:8 em vez de 1:16) dá mais tempo ao driver para elevar refresh e profundidade de cor.

Não aceite o refresh "máximo" do catálogo: peça o valor no brilho de operação e, se possível, teste com a câmera do evento.

## Peso, estrutura e energia

### Peso

Um painel de LED pesa muito mais que uma tela de projeção. A Dynamo informa 9,2 kg por gabinete de 496 × 496 mm em uma linha de locação, cerca de **37 kg/m²** antes de estrutura. No exemplo de 8 × 4,5 m (36 m²), isso dá cerca de 1,3 tonelada só de gabinetes, sem barras de suspensão, estrutura de apoio no chão (ground stack), cabos e processadoras. Peça a ficha do gabinete, a carga de cada ponto de suspensão e o ângulo permitido entre gabinetes quando houver curva.

### Energia

A Dynamo propõe uma conta simples: corrente ≈ (potência máxima em W/m² × área) ÷ tensão, com pelo menos 15% de folga. No exemplo dela, um painel de 7 × 3 m a 600 W/m² chega a 12,6 kW. Aplicando o mesmo valor de 600 W/m² ao nosso painel de 36 m², são até 21,6 kW, o que normalmente leva a alimentação trifásica dedicada. Use sempre o consumo máximo do gabinete escolhido, não o médio, e divida pela tensão disponível no local.

## Processadora e media server: o elo que mais falha

A processadora de LED recebe o vídeo e distribui os pixels para os gabinetes por portas Ethernet. A capacidade é limitada por porta:

| Processadora (exemplo) | Capacidade informada |
|---|---|
| NovaStar MCTRL300 / VX400 | ~650 mil pixels por porta gigabit |
| NovaStar MCTRL600 / VX600 | ~1,3 milhão por saída (2 portas) |
| NovaStar MCTRL660 Pro / VX1000 | ~2,6 milhões por saída (4 portas) |
| Brompton Tessera | até 500 painéis por porta de saída |

A Dynamo recomenda planejar com cerca de **85% da capacidade nominal** e reduzir ainda cerca de 20% para fontes de 10 ou 12 bits. No exemplo de 5,3 milhões de pixels, com ~552 mil pixels úteis por porta gigabit, são pelo menos 10 portas, sem contar redundância.

Acima da processadora está o media server, que gera, sincroniza e reproduz o conteúdo. Segundo a Dataton, cada nó Runner do WATCHOUT 7 controla até 70.778.880 pixels em saídas físicas, e uma GPU de workstation típica tem quatro saídas. Um painel de 5,3 milhões de pixels cabe com folga em um nó; o que aumenta o número de servidores é somar telas laterais, painel de piso, projeção e redundância na mesma timeline. Os detalhes de CPU, GPU e armazenamento estão em [requisitos de hardware do Watchout 7](https://blog.tyar.com.br/watchout-7-requisitos-media-server/), e a comparação entre plataformas em [Watchout, Resolume ou Disguise](https://blog.tyar.com.br/watchout-resolume-ou-disguise-qual-media-server-escolher/). A máquina de criação e edição do conteúdo pode ser dimensionada à parte como uma [workstation sob medida para criação de conteúdo](https://workstations.tyar.com.br/).

## Locar ou comprar o painel de LED?

Não há uma conta universal. O que pesa em cada lado:

| Cenário | Tende a favorecer |
|---|---|
| Teatro, igreja, auditório ou estúdio com uso semanal no mesmo lugar | Compra |
| Eventos esporádicos, formatos e tamanhos diferentes a cada vez | Locação |
| Evento externo pontual (IP65, alto brilho) | Locação |
| Equipe técnica própria para montagem, calibração e manutenção | Compra |
| Necessidade de pitch muito fino só em alguns eventos | Locação |

Na compra, entram no cálculo módulos reserva do mesmo lote, transporte em cases, depósito, manutenção e a depreciação do equipamento (veja [taxa de depreciação e vida útil de equipamentos](https://blog.tyar.com.br/depreciacao-de-servidores-e-computadores-taxa-e-vida-util/)). Já o media server costuma ser comprado mesmo quando o LED é locado, porque o conteúdo, a timeline e a operação ficam com a produtora ou com o espaço.

## Erros comuns

- **Escolher pitch pelo catálogo, não pela distância real** do público e da câmera.
- **Comparar só brilho máximo**, sem refresh e uniformidade no brilho de operação.
- **Esquecer o peso** no projeto de estrutura e descobrir o limite de carga no dia da montagem.
- **Dimensionar energia pelo consumo médio**, não pelo máximo com folga.
- **Ligar portas da processadora no limite**, sem os 15% de margem e sem redundância.
- **Subdimensionar o media server**, contando só o painel principal e esquecendo telas laterais e retorno.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores de mídia para palcos, eventos e exposições com LED, projeção ou os dois, com mais de 25 anos de experiência e mais de 3.600 projetos realizados. A consultoria começa no primeiro contato: total de pixels, saídas, GPU, armazenamento e redundância calculados a partir do layout real do palco, com suporte pós-venda. Conheça as soluções de [MediaServer Watchout](https://tyar.com.br/produtos/mediaserver-watchout) e veja projetos como o Museu do Futebol em [Cases](https://tyar.com.br/cases).

---

**Fontes:**

- [4Wall – Pixel Perspectives: A Guide to LED Pixel Pitch](https://www.4wall.com/blog/2025/10/31/pixel-perspectives-a-guide-to-led-pixel-pitch)
- [PRG Gear – How to Choose the Perfect LED Wall](https://prggear.com/how-to-choose-the-perfect-led-wall/)
- [MarketScale – Items You Should Consider Before Renting an LED Video Wall](https://www.marketscale.com/industries/pro-av/items-you-should-consider-before-renting-an-led-video-wall-or-screen)
- [Dynamo LED Displays – Event Rental LED Display Panels](https://dynamo-led-displays.co.uk/event-rental-led-display-panels/)
- [Dynamo LED Displays – NovaStar LED Processor Calculator](https://dynamo-led-displays.co.uk/novastar-led-processor-calculator/)
- [Brompton Technology – Tessera Processor Capacity](https://dl.bromptontech.com/tessera/docs/processor_capacity/?filter=all)
- [Learn Stage Lighting – What Refresh Rate Do I Need in an LED Wall?](https://learnstagelighting.com/blog/what-refresh-rate-do-i-need-in-an-led-wall)
- [Planar – Lower Scan Means Higher Performance for On-Camera LED](https://www.planar.com/blog/2023/4/4/lower-scan-means-higher-performance-for-on-camera-led)
- [Dataton – Welcome to WATCHOUT 7](https://docs.dataton.com/guide/watchout/getting-started/welcome-to-watchout-7.html)
