---
title: "Projetor para projeção mapeada: lúmens, lente e resolução"
slug: "projetor-para-projecao-mapeada-lumens-lente-resolucao"
description: "Como escolher projetor para projeção mapeada: cálculo de lúmens pela área, throw ratio da lente, tamanho do pixel, laser x lâmpada e 1DLP, 3DLP ou 3LCD."
date: "2026-12-24"
author: "Equipe Tyar"
category: "MediaServer Watchout"
tags: ["projetor para projeção mapeada", "lúmens ISO 21118", "throw ratio", "projetor laser", "3DLP", "video mapping", "edge blending"]
focus_keyword: "projetor para projeção mapeada"
link_terms: ["projetor para projeção mapeada", "cálculo de lúmens", "throw ratio da lente"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/mediaserver-watchout"
faq:
  - q: "Quantos lúmens preciso para projeção mapeada?"
    a: "Depende da área e da luz ambiente. Pela fórmula usada pela ProjectorCentral, lúmens = foot-lamberts × área em pés quadrados ÷ ganho. Em metros: lúmens ≈ fL × área em m² × 10,76 ÷ ganho. Para 16 fL (alvo de sala escura) em 36 m², são cerca de 6.200 lúmens; com luz ambiente, alvos perto de 50 fL triplicam o valor."
  - q: "Como calcular a distância do projetor até a superfície?"
    a: "Use o throw ratio da lente: distância = largura da imagem × throw ratio. Uma imagem de 10 m de largura com lente de razão 1,2 exige o projetor a 12 m. Se só houver 6 m disponíveis, é preciso uma lente com razão próxima de 0,6."
  - q: "Projetor laser ou de lâmpada para projeção mapeada?"
    a: "Para instalações permanentes, laser. A Sony cita até 20.000 horas para laser contra até 10.000 horas para lâmpada, e a Barco calcula que um laser de 25.000 horas elimina pelo menos doze trocas de lâmpada. Lâmpada ainda serve para uso intermitente."
  - q: "Lúmens ANSI e lúmens ISO são a mesma coisa?"
    a: "Ambos medem a luz em nove pontos da tela, mas a Epson destaca que o padrão ISO 21118 usa uma amostra representativa da produção, enquanto o ANSI usa um único projetor selecionado. Números de 'lúmens' sem norma, ou da fonte de luz, não servem para comparar."
---

# Projetor para projeção mapeada: lúmens, lente e resolução

O projetor para projeção mapeada é escolhido por quatro números: lúmens suficientes para a área e a luz ambiente, uma lente cujo throw ratio caiba na distância disponível, resolução que entregue pixels pequenos o bastante para a distância do público e uma fonte de luz (laser ou lâmpada) compatível com as horas de uso. Marca e preço vêm depois. Abaixo estão as contas de cada critério, com exemplos de dimensionamento.

## Resumo rápido

- **Lúmens:** lúmens ≈ foot-lamberts × área (m²) × 10,76 ÷ ganho. Use 16 fL como piso em ambiente escuro e chegue perto de 50 fL com luz ambiente.
- **Lente:** distância = largura da imagem × throw ratio. A lente é definida pelo local de montagem, não o contrário.
- **Resolução:** divida a largura da superfície pelos pixels úteis (já descontada a sobreposição do edge blending) para saber o tamanho do pixel.
- **Fonte de luz:** laser para instalação permanente (20.000 a 25.000 horas segundo Sony, Barco e Christie); lâmpada só para uso intermitente.
- **Compare lúmens ISO 21118 ou ANSI**, nunca "lúmens" da fonte de luz.

Este artigo detalha a etapa de projetores do nosso [passo a passo de projeção mapeada](https://blog.tyar.com.br/projecao-mapeada-como-fazer-passo-a-passo/).

## Quantos lúmens o projetor precisa ter?

A ProjectorCentral usa uma fórmula simples: **lúmens = ft-L × área em pés quadrados ÷ ganho da superfície**. O foot-lambert (ft-L) mede o brilho percebido na superfície. Convertendo a área para metros (1 m² = 10,76 pés²), fica:

**lúmens ≈ ft-L × área (m²) × 10,76 ÷ ganho**

Os alvos de brilho citados pela mesma fonte:

| Situação | Alvo de brilho | Referência |
|---|---|---|
| Ambiente escuro | 16 ft-L (SMPTE admite 12 a 22 ft-L) | ProjectorCentral |
| Ambiente com luz | cerca de 50 ft-L | ProjectorCentral |
| Conteúdo claro com luz ambiente | 60 ft-L ou mais | ProjectorCentral |

O ganho de uma tela comum fica perto de 1,0. Em fachadas, paredes e objetos cenográficos o ganho real não aparece em ficha técnica: a Christie lembra que superfícies escuras reduzem muito o brilho percebido. Por isso, trate 1,0 como teto, faça um teste no local e mantenha folga.

### Exemplo 1: parede de museu, 8 × 4,5 m

- Área: 36 m² → 387 pés².
- Sala escura (16 ft-L): 387 × 16 ≈ **6.200 lúmens**.
- Com luz de circulação (50 ft-L): 387 × 50 ≈ **19.400 lúmens**.

A diferença entre os dois cenários é o que mais pesa no orçamento. Controlar a luz do espaço costuma sair mais barato que triplicar os lúmens. O guia de [projeção mapeada para museus](https://blog.tyar.com.br/projecao-mapeada-para-museus-como-planejar/) trata do controle de luz ambiente em exposições.

### Exemplo 2: fachada de 20 × 11,25 m à noite

- Área: 225 m² → 2.421 pés².
- 16 ft-L com ganho 1,0: ≈ **38.700 lúmens** no total.
- Na prática, dois ou mais projetores em blend. Como referência da Christie, projetores 1DLP a laser chegam a 23.750 lúmens e os RGB pure laser vão de 15.750 a 50.000 lúmens.

Com iluminação pública forte, o alvo sobe, e às vezes a resposta certa é outra tecnologia. A comparação está em [painel de LED ou projeção](https://blog.tyar.com.br/painel-de-led-ou-projecao-qual-escolher/).

### Lúmens ISO, ANSI e "lúmens" de marketing

Compare sempre o mesmo tipo de número:

| Especificação | O que mede | Serve para comparar? |
|---|---|---|
| ISO 21118 | Luz branca em 9 pontos, amostra representativa da produção (Epson) | Sim |
| ANSI (IT7.228) | Luz branca em 9 pontos, um único projetor selecionado (Epson) | Sim, com cautela |
| Lúmens da fonte de luz | Luz da lâmpada ou do laser antes da óptica | Não: a BenQ estima que o projetor entrega cerca de 30% disso |
| Brilho de cor (IDMS 15.4) | Luz em cores, não só no branco | Útil para conteúdo muito colorido |

## Qual lente usar? O cálculo do throw ratio

O throw ratio é a razão entre a distância de projeção e a largura da imagem (BenQ, Wikipedia):

**distância = largura da imagem × throw ratio**

| Largura da imagem | Throw ratio 0,6 | Throw ratio 1,2 | Throw ratio 2,0 |
|---|---|---|---|
| 5 m | 3 m | 6 m | 10 m |
| 10 m | 6 m | 12 m | 20 m |
| 20 m | 12 m | 24 m | 40 m |

O caminho é inverso ao que muita gente faz: primeiro se define onde o projetor pode ficar (andaime, prédio em frente, treliça, teto da sala), depois se calcula a razão necessária e só então se escolhe projetor e lente. As definições de "short throw" variam: a Wikipedia usa razão de 0,4 ou menos; a BenQ chama de curta distância modelos com razão perto de 0,6. Confira o número na ficha, não o nome comercial.

Projetores de instalação com lentes intercambiáveis e lens shift dão flexibilidade para ajustar a posição sem distorcer a imagem. Keystone digital deve ficar desligado: a correção geométrica é feita no media server, como explicamos no guia de [edge blending de projetores](https://blog.tyar.com.br/edge-blending-projetores-como-fazer/).

## Qual resolução escolher?

O que o público enxerga é o tamanho do pixel na superfície. A conta:

**tamanho do pixel = largura da superfície ÷ pixels horizontais úteis**

Em blend, desconte a sobreposição. A documentação do Watchout 7 cita 10% a 20% da largura de cada projetor como faixa comum.

Exemplo com a fachada de 20 m e dois projetores WUXGA (1.920 pixels de largura) com 15% de sobreposição:

- Pixels úteis: 1.920 × 2 − 288 = 3.552.
- Tamanho do pixel: 20.000 mm ÷ 3.552 ≈ **5,6 mm**.

Para um público a dezenas de metros, isso é invisível. Em uma parede de museu vista a 2 m, o mesmo cálculo pede mais resolução por metro. Para isso, use projetores 4K ou mais projetores menores em grade. Lembre que a resolução total define também o canvas do conteúdo e as saídas do media server.

## Laser ou lâmpada?

| Critério | Laser | Lâmpada |
|---|---|---|
| Vida útil | Até 20.000 h (Sony); 25.000 h (Barco) | Até 10.000 h nos modelos recentes (Sony) |
| Manutenção | Sem troca de lâmpada; ainda exige limpeza de filtros e lentes (Barco) | Trocas periódicas de lâmpada |
| Ligar e desligar | Partida quase instantânea (Sony) | Precisa aquecer |
| Falha | Queda de um diodo não apaga a imagem (Barco) | Lâmpada queimada encerra a projeção |
| Custo inicial | Maior | Menor |

A Christie informa que um 3DLP RGB pure laser roda 25.000 horas em brilho máximo até chegar a 50% do brilho, e um laser fósforo, 20.000 horas. Em instalações permanentes, esse dado é o que define o plano de substituição. Ele também importa porque projetores em blend precisam envelhecer juntos.

## 1DLP, 3DLP ou 3LCD?

- **3DLP:** três chips, sem roda de cor. A Christie o considera ideal para grandes eventos e projeção mapeada, com melhor cor e contraste.
- **1DLP:** um chip e roda de cor, mais compacto e barato. A ViewSonic aponta o efeito arco-íris, que alguns espectadores percebem, e menor brilho de cor que um 3LCD com a mesma especificação.
- **3LCD:** cores com bom brilho e sem efeito arco-íris (Epson, ViewSonic). Em compensação, a ViewSonic cita mais manutenção de filtros e possível amarelamento com o tempo.

Para fachadas e espetáculos grandes, 3DLP laser é o padrão. Em salas de exposição e superfícies menores, 1DLP laser e 3LCD laser costumam atender com custo menor.

## Erros comuns

- **Comparar "lúmens" de normas diferentes** ou da fonte de luz.
- **Calcular lúmens com ganho de tela** em superfície escura ou texturizada.
- **Escolher o projetor antes de saber onde ele pode ficar**, e descobrir depois que nenhuma lente fecha a conta.
- **Ignorar a sobreposição do blend** no cálculo de resolução e de brilho.
- **Misturar modelos ou horas de uso** no mesmo blend.
- **Dimensionar o media server por último**, sem validar saídas e resolução total.

## E o media server?

Cada projetor é uma saída de vídeo, e a resolução somada define a carga de reprodução. Os requisitos estão em [Watchout 7: requisitos do media server](https://blog.tyar.com.br/watchout-7-requisitos-media-server/). Com o número de projetores, a resolução e os codecs definidos, a Tyar configura um [media server ou workstation sob medida](https://workstations.tyar.com.br/) para o projeto, com orçamento em um dia útil.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega media servers Watchout para projeção mapeada em eventos, cenografia e museus, com consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos, incluindo o Museu do Futebol.

Conheça o [MediaServer Watchout da Tyar](https://tyar.com.br/produtos/mediaserver-watchout) e veja projetos entregues em [Cases](https://tyar.com.br/cases).

---

**Fontes:**

- [ProjectorCentral – Simple guide to calculating projector lumens](https://www.projectorcentral.com/simple-guide-to-calculating-projector-lumens.htm)
- [BenQ – Units of brightness: lumens, lux, foot-lamberts, nits and ANSI lumens](https://www.benq.com/en-us/knowledge-center/knowledge/the-different-units-of-brightness-for-projectors-lumens-lux-foot-lamberts-nits-and-ansi-lumens.html)
- [BenQ – What is throw ratio for projectors](https://www.benq.com/en-us/knowledge-center/knowledge/what-is-throw-ratio-for-projectors.html)
- [Wikipedia – Throw (projector)](https://en.wikipedia.org/wiki/Throw_(projector))
- [Epson – TrueLumens (ISO 21118 e IDMS 15.4)](https://www.epson.co.th/truelumens)
- [Barco – Lamp vs. laser: 3 things you should know](https://barco.com/news/2020-05-12-lamp-vs-laser)
- [Sony – Lamp and laser projection compared](https://pro.sony/ue_US/products/professional-projectors/lamp-laser-technologies-compared)
- [Christie – What is a DLP projector?](https://christiedigital.com/spotlight/whats-dlp-projection)
- [Christie – What is projection mapping?](https://www.christiedigital.com/spotlight/projection-mapping-101/)
- [Christie – How to start a projection mapping project](https://www.christiedigital.com/spotlight/projection-mapping-201/)
- [ViewSonic – DLP vs. 3LCD projector](https://www.viewsonic.com/library/tech/dlp-vs-3lcd-projector-which-one-is-better/)
- [Dataton – WATCHOUT 7: Edge Blending](https://docs.dataton.com/watchout-7-new/watchout/displays-and-outputs/edge-blending.html)
