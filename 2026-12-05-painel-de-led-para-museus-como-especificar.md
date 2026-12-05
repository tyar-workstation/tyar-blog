---
title: "Painel de LED para museus: como especificar o projeto"
slug: "painel-de-led-para-museus-como-especificar"
description: "Painel de LED para museus: como especificar tecnologia COB, GOB ou SMD, brilho, refresh rate, proteção ao toque e integração com o media server."
date: "2026-12-05"
author: "Equipe Tyar"
category: "MediaServer Watchout"
tags: ["painel de LED para museus", "LED COB", "GOB", "refresh rate", "pixel pitch", "Watchout", "museografia"]
focus_keyword: "painel de LED para museus"
link_terms: ["LED COB", "painel de LED para museus", "refresh rate de painel de LED"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/mediaserver-watchout"
faq:
  - q: "Qual tecnologia de painel de LED é melhor para museus com público próximo?"
    a: "Onde o visitante pode tocar a tela, COB ou GOB são mais indicados que SMD, porque os LEDs ficam cobertos por resina ou cola epóxi. Fabricantes recomendam SMD para ambientes sem risco de contato físico, como centros de controle."
  - q: "Qual refresh rate pedir em um painel de LED para museu?"
    a: "Fornecedores de LED recomendam pelo menos 3.840 Hz, principalmente se o espaço for filmado ou fotografado pelos visitantes. O refresh efetivo cai quando o painel é dimerizado, então confira o valor no brilho real de operação."
  - q: "Painel de LED pode ficar perto de obras sensíveis à luz?"
    a: "Pode, mas a luz da tela soma à iluminação do acervo. Segundo o Canadian Conservation Institute, a taxa de dano por luz é proporcional à intensidade, então a posição e o brilho do painel devem ser avaliados junto com a conservação."
  - q: "Quantos servidores Watchout um painel de LED precisa?"
    a: "Depende do total de pixels e de saídas. A Dataton informa que cada nó Runner controla até 70.778.880 pixels em saídas físicas, e uma GPU de workstation típica tem quatro saídas."
---

# Painel de LED para museus: como especificar o projeto

Especificar um **painel de LED para museus** vai além de escolher o pixel pitch: é preciso definir a tecnologia de encapsulamento (COB, GOB ou SMD) conforme o risco de toque, o brilho de operação compatível com a sala e o acervo, o refresh rate para fotos e vídeos dos visitantes e a forma de integrar a parede ao media server. Em salas com público próximo, COB ou GOB costumam ser a escolha mais segura; SMD fica para áreas sem contato físico.

## Resumo rápido

- **Encapsulamento:** COB e GOB protegem os LEDs com resina ou epóxi; SMD é indicado onde ninguém encosta na tela.
- **Brilho:** museu raramente precisa do brilho máximo de catálogo; dimerizar demais reduz o refresh efetivo e a qualidade em tons escuros.
- **Refresh rate:** fornecedores recomendam pelo menos 3.840 Hz para evitar faixas em câmeras e celulares.
- **Acervo:** a luz do painel soma à iluminação das obras; posicione e regule o brilho junto com a equipe de conservação.
- **Media server:** o total de pixels da parede define quantas saídas e quantos nós Watchout o projeto exige.

Se a dúvida ainda é entre LED e projeção, comece pelo comparativo [painel de LED ou projeção para museus e eventos](https://blog.tyar.com.br/painel-de-led-ou-projecao-qual-escolher/), que também traz as regras de distância por pixel pitch. Este artigo parte do ponto em que o LED já foi escolhido.

## COB, GOB ou SMD: qual tecnologia usar no museu?

A diferença está em como os LEDs são montados e protegidos no módulo:

- **SMD:** cada LED é um componente encapsulado soldado sobre a placa, exposto na superfície.
- **GOB (glue on board):** módulo SMD coberto por uma camada transparente de cola epóxi em toda a superfície.
- **COB (chip on board):** os chips de LED, sem encapsulamento individual, são montados direto na placa e cobertos por resina.

| Critério | SMD | GOB | COB |
|---|---|---|---|
| Proteção contra toque e impacto | Baixa (LEDs expostos) | Alta (camada de epóxi) | Alta (resina, sem solda exposta) |
| Uso indicado pelos fabricantes | Salas sem contato físico | Pisos interativos, varejo, locação | Pitch muito fino, salas de reunião, controle |
| Pitch típico de destaque | Amplo | Amplo | Abaixo de 1,2 mm |
| Manutenção | Troca de LED ou módulo | Troca de módulo | Troca de módulo |
| Custo relativo (Dynamo) | Base | 15% a 25% acima do SMD | 50% a 100% acima do GOB |

A Panasonic resume o critério de forma direta: SMD entrega bons pretos, mas só para salas sem risco de contato físico. Em museus, isso pesa muito. Crianças encostam na tela, grupos escolares se apoiam na parede e o painel costuma ficar na altura das mãos. A AVIXA cita como vantagens do COB menos pontos de solda e melhor condução térmica, o que contribui para uma vida útil maior.

**Regra prática:** se o painel fica abaixo de cerca de 2 m de altura em área de circulação, trate o toque como certo e especifique COB ou GOB. SMD faz sentido em painéis elevados, atrás de guarda-corpo ou fora do alcance do público.

Um cuidado com o GOB: epóxi de baixa qualidade pode amarelar com UV, segundo a Dynamo. Peça ao fornecedor a especificação da cola e a garantia sobre a uniformidade de cor. Em COB e GOB, uma falha exige troca do módulo inteiro, então o estoque de módulos reserva do mesmo lote entra na especificação desde o início.

## Qual brilho especificar?

Painéis de interior trabalham na faixa de **~1.000 nits** (4Wall), e lançamentos de pitch fino como o Panasonic TL-55LV12A (1,26 mm) chegam a 800 cd/m². Em uma sala expositiva com iluminação controlada, esse brilho no máximo costuma ser excessivo: ofusca, chama mais atenção que as peças e aumenta o calor e o consumo.

O problema é que reduzir muito o brilho tem custo técnico. A Learn Stage Lighting alerta que, ao dimerizar o painel abaixo de 100%, o refresh efetivo também cai. A Planar explica que uma relação de varredura (scan ratio) mais baixa dá ao driver tempo para aumentar o refresh e os bits de PWM, o que reduz artefatos principalmente em conteúdo de baixa luminância.

**Na prática, peça ao fornecedor:**

1. A curva de brilho e refresh no nível de operação previsto (por exemplo, 20% a 40%), não só no máximo.
2. O scan ratio do módulo (1:8 é melhor que 1:16 para tons escuros e câmeras).
3. Uma amostra rodando o conteúdo real da exposição, no brilho real, com a luz da sala ligada.

## Refresh rate: por que importa se o museu não é um estúdio?

Visitantes fotografam e filmam tudo, e o museu também grava conteúdo institucional. Câmeras com sensor CMOS capturam a imagem linha a linha; se o refresh do painel for baixo, aparecem faixas escuras no vídeo. A Planar descreve o mecanismo: partes do sensor captam quatro pulsos do LED, outras apenas três.

A recomendação de mercado é de **pelo menos 3.840 Hz**; para produções com câmera em alta taxa de quadros ou rastreamento, fala-se em 7.680 Hz ou mais (Learn Stage Lighting). Para a maioria dos museus, 3.840 Hz medidos no brilho de operação resolve.

## A parede de LED e a conservação do acervo

A luz de um painel não some porque ele é uma tela. O Canadian Conservation Institute afirma que a taxa de dano por luz é proporcional à intensidade, e usa **50 lux** como referência de visibilidade para iluminação de acervos. Um painel grande e claro ao lado de uma vitrine com papel, têxteis ou fotografias soma luz à exposição e pode atrapalhar o controle feito pela equipe de conservação.

Boas práticas:

- Evitar painéis voltados diretamente para vitrines de materiais sensíveis.
- Definir o brilho máximo do painel em conjunto com a museologia e travá-lo no processador.
- Usar conteúdo com fundos escuros perto de peças sensíveis.
- Considerar a carga térmica da parede no projeto de climatização da sala.

Esse cuidado é parecido com o que se faz em [projeção mapeada para museus](https://blog.tyar.com.br/projecao-mapeada-para-museus-como-planejar/), onde a luz que escapa da superfície também precisa ser controlada.

## Como o painel conversa com o media server

O processador de LED recebe o sinal de vídeo e distribui para os módulos. Quem gera e sincroniza o conteúdo é o media server. A documentação do **WATCHOUT 7** cita o controle de processadores de LED com resolução personalizada e o mapeamento de pixels em displays virtuais.

O dimensionamento parte do total de pixels da parede. Exemplo de cálculo:

| Item | Valor |
|---|---|
| Parede | 6 m × 2,5 m, pitch 1,5 mm |
| Pixels | 4.000 × 1.667 ≈ 6,7 milhões |
| Limite por nó Runner (Dataton) | 70.778.880 pixels |
| Saídas físicas por GPU típica (Dataton) | 4 |

Uma parede como essa cabe com folga em um único nó. O que normalmente aumenta o número de servidores é o conjunto do espaço: várias paredes, projeções e telas na mesma timeline, cada uma pedindo saídas. Para comparar plataformas, veja [Watchout, Resolume ou Disguise](https://blog.tyar.com.br/watchout-resolume-ou-disguise-qual-media-server-escolher/), e para a configuração do servidor, os [requisitos de hardware do Watchout 7](https://blog.tyar.com.br/watchout-7-requisitos-media-server/). Se a operação e a criação de conteúdo vão rodar em máquinas separadas, vale dimensionar também uma [workstation sob medida para criação e edição de conteúdo](https://workstations.tyar.com.br/).

## Erros comuns

- **Especificar SMD em área de toque** para economizar e depois conviver com LEDs arrancados.
- **Comparar fornecedores pelo brilho máximo** em vez do refresh e da uniformidade no brilho de operação.
- **Esquecer os módulos reserva do mesmo lote**, gerando diferença de cor na primeira troca.
- **Ignorar a conservação**, instalando um painel claro ao lado de obras sensíveis à luz.
- **Dimensionar o media server só pela parede de LED**, sem contar as outras saídas da exposição.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores de mídia para exposições com LED, projeção ou os dois, com mais de 25 anos de experiência e mais de 3.600 projetos realizados. A consultoria começa no primeiro contato: total de pixels, saídas, GPU e armazenamento a partir do layout real da exposição, com suporte pós-venda. Conheça as soluções de [MediaServer Watchout](https://tyar.com.br/produtos/mediaserver-watchout) e veja projetos como o Museu do Futebol em [Cases](https://tyar.com.br/cases).

---

**Fontes:**

- [AVIXA – Chip on Board LED: Benefits and Applications](https://www.avixa.org/explore/articles/chip-on-board)
- [Panasonic Connect – The 1.2mm Moment: Why CoB Is Rewriting the dvLED Playbook](https://eu.connect.panasonic.com/be/en/blog/12mm-moment-why-cob-rewriting-dvled-playbook)
- [Dynamo LED Displays – COB vs GOB vs SMD](https://dynamo-led-displays.co.uk/cob-vs-gob-vs-smd-led/)
- [Planar – Lower Scan Means Higher Performance for On-Camera LED](https://www.planar.com/blog/2023/4/4/lower-scan-means-higher-performance-for-on-camera-led)
- [Learn Stage Lighting – What Refresh Rate Do I Need in an LED Wall?](https://learnstagelighting.com/blog/what-refresh-rate-do-i-need-in-an-led-wall)
- [4Wall – A Guide to LED Pixel Pitch](https://www.4wall.com/blog/2025/10/31/pixel-perspectives-a-guide-to-led-pixel-pitch)
- [Canadian Conservation Institute – Agent of Deterioration: Light, Ultraviolet and Infrared](https://www.canada.ca/en/conservation-institute/services/agents-deterioration/light.html)
- [Dataton – Welcome to WATCHOUT 7](https://docs.dataton.com/guide/watchout/getting-started/welcome-to-watchout-7.html)
