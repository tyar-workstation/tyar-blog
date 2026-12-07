---
title: "Projeção mapeada: como fazer, passo a passo e equipamentos"
slug: "projecao-mapeada-como-fazer-passo-a-passo"
description: "Projeção mapeada: como fazer em 7 etapas, do levantamento da superfície à calibração no Watchout 7, com equipamentos, codecs e cronograma de referência."
date: "2026-12-07"
author: "Equipe Tyar"
category: "MediaServer Watchout"
tags: ["projeção mapeada", "video mapping", "Watchout 7", "calibração de projetor", "HAP", "NotchLC", "media server"]
focus_keyword: "projeção mapeada como fazer"
link_terms: ["como fazer projeção mapeada", "video mapping passo a passo", "calibração 3D no Watchout"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/mediaserver-watchout"
faq:
  - q: "Quais equipamentos são necessários para fazer projeção mapeada?"
    a: "Projetores com brilho e lente adequados à superfície e à distância, um media server que faça warping, mapeamento 3D, blending e sincronismo (como o Dataton Watchout), conteúdo produzido sobre um modelo fiel da superfície, além de suportes, energia e, em área externa, proteção contra chuva, vento e calor."
  - q: "Quanto tempo leva um projeto de projeção mapeada?"
    a: "A Christie cita projetos feitos em uma semana e projetos ambiciosos que levam mais de um ano. Seu cronograma de referência tem seis meses, com levantamento da superfície quatro meses antes e conteúdo final um mês antes do evento."
  - q: "Quantos pontos são necessários para calibrar um projetor 3D no Watchout 7?"
    a: "A documentação do Watchout 7 exige no mínimo seis pontos virtuais no modelo 3D, ligados aos pontos correspondentes na superfície real. Pontos mal posicionados pioram a calibração; um erro acima de 100 indica problema sério."
  - q: "Em qual formato o conteúdo deve ser entregue para o Watchout?"
    a: "A Dataton recomenda ProRes 422 HQ para conteúdo opaco e ProRes 4444 Alpha quando há transparência, em MOV, com áudio WAV 48 kHz/24 bits separado. O Asset Manager converte para o codec de reprodução, como HAP ou NotchLC."
---

# Projeção mapeada: como fazer, passo a passo e equipamentos

Para fazer projeção mapeada, você levanta a geometria exata da superfície, produz o conteúdo sobre um modelo fiel dela, escolhe projetores com brilho e lente adequados ao local e usa um media server para alinhar (warping ou calibração 3D), mesclar e sincronizar as imagens. Projetor e software importam, mas o resultado depende principalmente da ordem e da precisão dessas etapas. Abaixo está o processo completo, com os equipamentos de cada fase.

## Resumo rápido

- **Sete etapas:** objetivo, levantamento da superfície, modelo e template, conteúdo, projetores, media server e calibração, testes e operação.
- **Superfície:** prefira materiais claros, foscos ou pouco texturizados; vidro, tinta acetinada e azulejo brilhante atrapalham.
- **Modelo 3D fiel:** no Watchout 7, o modelo precisa ter as mesmas proporções do objeto real, e a calibração exige no mínimo seis pontos.
- **Conteúdo:** entregue em ProRes 422 HQ (ou 4444 Alpha) e deixe o media server converter para HAP ou NotchLC.
- **Prazo:** a Christie usa um cronograma de referência de seis meses; o conteúdo costuma ser a parte mais demorada.

Se o seu projeto é uma exposição permanente, veja também o guia de [projeção mapeada para museus](https://blog.tyar.com.br/projecao-mapeada-para-museus-como-planejar/), que detalha o cálculo de lúmens por área e luz ambiente.

## Etapa 1: o que o projeto precisa entregar?

Antes de qualquer equipamento, defina o objetivo (evento de uma noite, instalação permanente, cenografia de palco), o público e de onde ele vai assistir. A HeavyM recomenda pensar no ponto de vista do público: com poucos projetores em uma área grande, defina um "ponto ideal" próximo ao eixo óptico e projete o conteúdo pensando nesse ponto de vista.

Essa decisão também define se a projeção mapeada é a tecnologia certa. A HeavyM desaconselha projetar à luz do dia e sugere considerar LED nesses casos. Se essa é a sua dúvida, compare em [painel de LED ou projeção](https://blog.tyar.com.br/painel-de-led-ou-projecao-qual-escolher/).

## Etapa 2: como levantar a superfície?

O levantamento define tudo o que vem depois. Segundo a HeavyM, posicione-se onde os projetores ficarão, fotografe a superfície com boa luz e anote o máximo de medidas: distâncias de projeção, alturas e dimensões. Para áreas externas, a ferramenta de medir distância do Google Maps ajuda na primeira estimativa.

Itens do levantamento:

| Item | O que registrar |
|---|---|
| Superfície | Dimensões, material, cor, textura, janelas e reentrâncias |
| Luz ambiente | Iluminação pública, vitrines, horário do evento |
| Montagem | Onde os projetores podem ficar, obstáculos (árvores, postes, pessoas) |
| Energia | Circuitos disponíveis; a HeavyM lembra que um circuito de 16 A/230 V suporta no máximo 3.600 W |
| Clima | Chuva, vento, calor e poeira em instalações externas |

Sobre a superfície, a Christie recomenda cores claras, porque superfícies escuras reduzem muito o brilho percebido. Em fachadas com janelas, existe película que deixa a luz do dia passar e funciona como superfície refletiva à noite. Em ambientes internos, a HeavyM sugere escurecimento parcial; se não for possível, reduza a área projetada para concentrar a luz.

## Etapa 3: modelo 3D e template de conteúdo

Para mapeamento simples (uma parede plana com recortes), plantas e medidas bastam. Para fachadas, cenários e objetos, o caminho é criar um modelo virtual da superfície. No cronograma da Christie, a fase de "mapear, escanear e fotografar a superfície" e criar o modelo virtual acontece cerca de quatro meses antes do evento.

O modelo cumpre duas funções:

1. **Template para os artistas:** o conteúdo é animado sobre a geometria real, respeitando janelas, colunas e bordas. A HeavyM recomenda prever máscaras e oclusões e animar apenas o que fica visível.
2. **Base para a calibração:** no Watchout 7, o modelo 3D importado é a referência para alinhar o projetor virtual ao real. A documentação é direta: o modelo precisa ter as proporções do objeto real.

## Etapa 4: como produzir o conteúdo?

A Christie alerta que poucos minutos de motion graphics podem exigir semanas ou meses de trabalho. Por isso, o conteúdo entra cedo no cronograma, com provas de conteúdo cerca de três meses antes e versão final um mês antes.

Para a renderização, a equipe de criação vai precisar de máquinas com GPU e memória compatíveis com cenas pesadas; os critérios estão em [workstation para renderização 3D](https://blog.tyar.com.br/workstation-para-renderizacao-3d-guia/).

O formato de entrega para o Watchout segue as recomendações da Dataton:

| Uso | Formato de entrega | Conversão no Asset Manager |
|---|---|---|
| Conteúdo opaco | ProRes 422 HQ, MOV, progressivo, pixel quadrado | NotchLC (padrão da tabela) ou HAP |
| Conteúdo com transparência | ProRes 4444 Alpha, MOV | NotchLC Alpha ou HAP Alpha |
| Conteúdo principal, close-ups | ProRes 422 HQ | HAP Q, de maior qualidade |
| Prioridade de espaço | HEVC (10 bits para HDR) | HEVC, exige decodificação por GPU |
| Áudio | WAV PCM, 48 kHz, 24 bits, arquivo separado | — |

O custo é espaço em disco: a documentação cita que um minuto em 4K com cerca de 2 GB em ProRes pode chegar a 8 GB em HAP. Para travamentos, a Dataton indica codec decodificado pela GPU e armazenamento em SSD. Ajuste também a taxa de quadros do conteúdo à do show, ou a um múltiplo exato dela.

## Etapa 5: quais projetores usar?

A escolha considera brilho, resolução, lente (throw ratio), cor, ângulo de montagem e consumo. Como referência da Christie, projetores RGB pure laser vão de 15.750 a 50.000 lúmens e são indicados para grandes projetos; projetores 1DLP a laser chegam a 23.750 lúmens e atendem projetos um pouco menores. Na outra ponta, a HeavyM dá o exemplo do que não funciona: um projetor comum de 1.500 lúmens diante de um prédio de 50 metros dificilmente entrega resultado.

Superfícies grandes pedem vários projetores lado a lado ou empilhados. Em telas planas e curvas, o media server faz o soft edge; o ajuste fino está em [edge blending de projetores](https://blog.tyar.com.br/edge-blending-projetores-como-fazer/). Em instalações externas permanentes, a Christie recomenda abrigos para os projetores.

## Etapa 6: como fazer o mapeamento no Watchout 7?

No Watchout 7, cada projetor 3D funciona como uma câmera virtual com um tronco de projeção (frustum), posicionada como o projetor real. O processo da documentação tem quatro passos: posicionar projetores e objetos reais, preparar a cena virtual no Producer, calibrar por pontos e reproduzir a mídia.

Na prática:

1. **Configure o projetor virtual:** posição (Eye), ponto de mira (Target), rotação (Roll), lens shift horizontal e vertical e a razão largura/distância da ficha técnica do projetor.
2. **Entre em modo de calibração** e marque pontos virtuais em locais fáceis de identificar no modelo, como cantos e arestas. O mínimo é seis.
3. **Ajuste os pontos de realidade:** mova cada ponto até coincidir com o canto correspondente na superfície física.
4. **Calibre:** o solver calcula parâmetros internos (distância focal, lens shift) e externos (posição, orientação). Comece no modo Manual e use o Continuous só no ajuste fino.
5. **Confira a precisão:** erro de reprojeção baixo indica bom alinhamento; acima de 100 há problema sério. Pontos mal posicionados pioram o resultado, então mais pontos nem sempre ajudam.
6. **Trave e salve:** se os dados da lente forem confiáveis, trave lens shift e razão largura/distância; depois da calibração, salve um snapshot do show.

Dois detalhes evitam retrabalho: projetores 3D não recebem edge blending automático no Watchout 7, então sobreposições pedem máscaras manuais; e o software aceita calibração por câmera via NDI e dados externos, como arquivos VIOSO e MPCDI, úteis em instalações com muitos projetores.

O media server precisa acompanhar o projeto: número de saídas, resolução total e codecs definem a configuração. Os requisitos estão em [Watchout 7: requisitos do media server](https://blog.tyar.com.br/watchout-7-requisitos-media-server/), e a comparação com outras plataformas em [Watchout, Resolume ou disguise](https://blog.tyar.com.br/watchout-resolume-ou-disguise-qual-media-server-escolher/). Para quem prefere hardware dimensionado sob encomenda, a Tyar monta um [media server ou workstation sob medida](https://workstations.tyar.com.br/) a partir das saídas e do conteúdo do projeto.

## Etapa 7: testes, ensaio e operação

O cronograma da Christie reserva os dois últimos dias para chegada dos equipamentos, montagem final, testes no local e ensaios. Em instalações permanentes, inclua monitoramento do estado dos projetores, rotina de liga/desliga e recalibração após qualquer mudança física.

## Erros comuns

- **Começar pelo conteúdo** sem levantamento e modelo fiel: a animação não encaixa nas bordas reais.
- **Escolher superfície ou horário errado:** vidro, tinta brilhante e luz do dia derrubam o contraste.
- **Subestimar energia e clima** em área externa: circuitos, cabos e abrigos precisam estar no projeto.
- **Marcar pontos de calibração em locais ambíguos**, o que aumenta o erro de reprojeção.
- **Entregar conteúdo em H.264** como formato final: decodificação pesada na CPU e navegação lenta na timeline.
- **Deixar o media server para o fim**, sem validar saídas, resolução total e armazenamento.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega media servers Watchout para projeção mapeada em eventos, cenografia e museus, com consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos, incluindo o Museu do Futebol.

Conheça o [MediaServer Watchout da Tyar](https://tyar.com.br/produtos/mediaserver-watchout) e veja projetos entregues em [Cases](https://tyar.com.br/cases).

---

**Fontes:**

- [Dataton – WATCHOUT 7: 3D Mapping Projectors](https://docs.dataton.com/watchout-7-new/watchout/displays-and-outputs/3d-mapping-projectors.html)
- [Dataton – WATCHOUT 7: Display Calibration](https://docs.dataton.com/watchout-7-new/watchout/displays-and-outputs/display-calibration.html)
- [Dataton – WATCHOUT 7: Formats & Codecs](https://docs.dataton.com/watchout-7-new/watchout/assets-asset-manager/formats-codecs.html)
- [Dataton – Video encoding best practices for WATCHOUT](https://knowledge.dataton.com/knowledge/video-encoding-best-practices-for-watchout)
- [Christie – What is projection mapping?](https://www.christiedigital.com/spotlight/projection-mapping-101/)
- [Christie – How to start a projection mapping project](https://www.christiedigital.com/spotlight/projection-mapping-201/)
- [HeavyM – How to prepare your projection mapping](https://www.heavym.net/how-to-prepare-your-projection-mapping-in-2026/)
