---
title: "Videowall LCD: como montar e qual media server usar"
slug: "videowall-lcd-como-montar-media-server"
description: "Como montar um videowall LCD: bezel, brilho, resolução, daisy chain ou media server, sincronismo com RTX PRO Sync e WATCHOUT, energia e peso por tela."
date: "2026-12-30"
author: "Equipe Tyar"
category: "MediaServer Watchout"
tags: ["videowall", "videowall LCD", "media server", "WATCHOUT 7", "RTX PRO Sync", "NVIDIA Mosaic", "bezel"]
focus_keyword: "videowall LCD como montar"
link_terms: ["videowall LCD", "monitor de videowall", "sincronismo de videowall"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/mediaserver-watchout"
faq:
  - q: "Qual a diferença entre bezel de 0,88 mm e 3,5 mm em um videowall?"
    a: "É a soma das bordas de duas telas vizinhas. Na linha Samsung VMB, o modelo VMB-R tem 0,88 mm entre telas e o VMB-U tem 3,5 mm. Quanto menor, menos visível é a linha entre os monitores, o que importa para textos e imagens que cruzam várias telas."
  - q: "Preciso de um media server para montar um videowall LCD?"
    a: "Não para conteúdo simples. Monitores de videowall aceitam daisy chain por DisplayPort ou HDMI e dividem uma única imagem entre as telas. Para várias camadas, conteúdo em resolução nativa por tela, interatividade ou shows programados, um media server como o WATCHOUT 7 é o caminho."
  - q: "Quantas telas um único computador consegue alimentar?"
    a: "Depende da placa de vídeo. O guia do WATCHOUT cita até seis displays em um computador montado sob medida e até 12 saídas nos media servers da Dataton. Com placas RTX PRO Sync, um sistema chega a 8 GPUs sincronizadas e 32 displays."
  - q: "Quando o videowall precisa de sincronismo por hardware?"
    a: "Quando o conteúdo atravessa saídas de computadores diferentes. Sem sincronismo, cada GPU segue seu próprio relógio e os quadros se desalinham com o tempo. A Dataton indica placas Quadro Sync II para sincronismo em nível de quadro em videowalls com vários servidores."
---

# Videowall LCD: como montar e qual media server usar

Para montar um videowall LCD você precisa definir quatro coisas: o monitor de videowall (bezel, brilho e operação 24/7), a matriz de telas e a resolução total, a forma de alimentar as telas (daisy chain, processador ou media server) e o sincronismo entre as saídas. Em projetos com conteúdo em resolução nativa e várias telas, um media server com GPU profissional e sincronismo por hardware é o que evita linhas desalinhadas e quadros atrasados.

Este artigo complementa o que já mostramos sobre [painel de LED ou projeção](https://blog.tyar.com.br/painel-de-led-ou-projecao-qual-escolher/): aqui o foco é o videowall de monitores LCD, comum em salas de controle, recepções corporativas, museus e varejo.

## Resumo rápido

- Use monitores próprios para videowall, com operação 24/7 e bordas finas: na linha Samsung VMB de 55", o espaço entre telas vai de 0,88 mm (VMB-R) a 3,5 mm (VMB-U).
- Uma matriz 3x3 de telas Full HD soma 5.760 x 3.240 pixels; o conteúdo precisa ser produzido nessa resolução para aproveitar o painel.
- Daisy chain resolve conteúdo simples; media server (como o WATCHOUT 7) é o caminho para várias camadas, programação e resolução nativa por tela.
- Se o conteúdo cruza saídas de computadores diferentes, planeje sincronismo por hardware (Quadro Sync II / RTX PRO Sync).
- Some energia e peso: um 3x3 de VMB-U consome cerca de 1,98 kW típicos e pesa cerca de 190 kg só em telas.

## Que monitor usar em um videowall LCD?

TVs comerciais não foram feitas para ficar ligadas o dia todo lado a lado. Monitores de videowall têm bordas finas, operação contínua e entradas e saídas para encadear as telas. Como referência, veja três modelos de 55" da Samsung, todos Full HD, 500 nits e certificados para uso 24/7:

| Modelo (55") | Espaço entre telas | Contraste | Consumo típico | Peso |
|---|---|---|---|---|
| VMB-R (LH55VMBRBGBXEN) | 0,88 mm | 1.100:1 | 270 W | 16,8 kg |
| VMB-E (LH55VMBEBGBXXP) | 1,74 mm | 1.000:1 | 220 W | 19,5 kg |
| VMB-U (LH55VMBUBGBXEN) | 3,5 mm | 1.200:1 | 220 W | 21,2 kg |

O espaço entre telas é o que o público mais percebe. Em painéis com textos pequenos, planilhas de sala de controle ou rostos cruzando a junção, a diferença entre 0,88 mm e 3,5 mm é visível a poucos metros. Em conteúdo decorativo visto de longe, a borda maior costuma ser aceitável e reduz custo.

O brilho de 500 nits atende ambientes internos com iluminação controlada. Em vitrines com sol direto, avalie outra categoria de produto ou LED, como discutimos no artigo sobre [painel de LED para museus](https://blog.tyar.com.br/painel-de-led-para-museus-como-especificar/).

## Como calcular a resolução e o tamanho do videowall?

Multiplique a resolução de cada tela pelo número de colunas e linhas:

| Matriz | Telas | Resolução total (telas Full HD) |
|---|---|---|
| 2x2 | 4 | 3.840 x 2.160 |
| 3x3 | 9 | 5.760 x 3.240 |
| 4x4 | 16 | 7.680 x 4.320 |
| 5x5 | 25 | 9.600 x 5.400 |

Duas consequências práticas:

1. **O conteúdo precisa nascer nessa resolução.** Um vídeo 4K esticado num 3x3 perde nitidez. Peça à produtora o arquivo no tamanho exato da parede, já descontando (ou não) as bordas, conforme o efeito desejado.
2. **Mais pixels exigem mais do hardware de reprodução.** Decodificar vários fluxos de alta resolução ao mesmo tempo pesa na GPU, no armazenamento e na rede, o que leva ao próximo ponto.

## Daisy chain, processador ou media server: como alimentar as telas?

### Daisy chain

Os monitores da linha VMB permitem encadear as telas por DisplayPort 1.2 ou HDMI. A Samsung informa que o VMB-R consegue distribuir conteúdo UHD em até 5x5 telas sem placa de vídeo externa. Você liga uma fonte (player, notebook, receptor) na primeira tela e cada monitor exibe o seu pedaço da imagem.

É a solução mais simples e barata, mas tem limites: uma única imagem de entrada é ampliada para a parede inteira, então a resolução efetiva é a da fonte, não a soma das telas. Não há camadas independentes nem programação de show.

### Processador de videowall

Um processador dedicado recebe várias entradas (câmeras, computadores, sinais de sala de controle) e posiciona janelas sobre a parede. É comum em centros de operação que precisam exibir fontes ao vivo.

### Media server

O media server entrega uma saída por tela (ou por grupo de telas) em resolução nativa, com linha do tempo, camadas, transições e controle remoto. É a escolha para museus, exposições, eventos e ambientes corporativos com conteúdo produzido sob medida. No [comparativo entre WATCHOUT, Resolume e disguise](https://blog.tyar.com.br/watchout-resolume-ou-disguise-qual-media-server-escolher/) explicamos qual software combina com cada tipo de projeto.

| Critério | Daisy chain | Processador | Media server |
|---|---|---|---|
| Resolução efetiva | A da fonte | A das entradas | Nativa por tela |
| Camadas e programação | Não | Janelas de fontes ao vivo | Sim, linha do tempo completa |
| Uso típico | Sinalização simples | Sala de controle | Museu, exposição, evento, recepção |
| Complexidade | Baixa | Média | Média a alta |

## Quantas telas um media server alimenta?

No WATCHOUT 7, a documentação da Dataton diz que um único servidor de exibição pode controlar várias saídas, desde que tenha várias saídas de GPU, placas SDI ou fluxos NDI configurados, e que a GPU é o principal fator de desempenho. O guia de uso da Dataton cita até seis displays em um computador montado sob medida (conforme a placa de vídeo) e até 12 saídas simultâneas nos media servers da própria Dataton. O mesmo guia alerta que mais telas por máquina aumentam a carga e pedem CPU multinúcleo e SSD rápido.

Para a rede entre servidores, a Dataton indica Gigabit Ethernet como mínimo e 10GbE para instalações com muitos arquivos grandes ou trocas frequentes de conteúdo. Os detalhes de CPU, GPU e disco estão no nosso artigo sobre [requisitos do WATCHOUT 7 para media server](https://blog.tyar.com.br/watchout-7-requisitos-media-server/).

**Exemplo de dimensionamento:** um videowall 4x4 (16 telas Full HD) com conteúdo nativo não cabe em uma única máquina de seis saídas. As opções são dividir entre três servidores de exibição ou usar uma configuração com mais GPUs e sincronismo por hardware. Na hora de definir GPU, saídas e armazenamento de cada máquina, vale partir de um [media server ou workstation configurado sob medida](https://workstations.tyar.com.br/) para o número exato de telas.

## Quando o videowall precisa de sincronismo por hardware?

Por padrão, o WATCHOUT sincroniza a linha do tempo por NTP, com precisão na casa do milissegundo, o que a Dataton considera suficiente para a maioria das montagens. O problema aparece quando a imagem cruza saídas de GPUs ou computadores diferentes: segundo a documentação do WATCHPAX 64, sem sincronismo por hardware cada GPU segue seu próprio relógio e os quadros se desalinham com o tempo, criando emendas visíveis. A Dataton classifica esse sincronismo como essencial em videowalls com vários servidores e indica placas Quadro Sync II.

A geração atual da NVIDIA se chama RTX PRO Sync. Pelos dados da fabricante:

| RTX PRO Sync | Limite |
|---|---|
| GPUs por placa Sync | 4 |
| Placas Sync por sistema | 2 |
| GPUs sincronizadas por sistema | 8 |
| Displays ou projetores por sistema (inclusive com NVIDIA Mosaic) | 32 |

A placa funciona apenas com GPUs profissionais compatíveis, como as RTX PRO Blackwell (4000, 4500, 5000, 5500 e 6000), as RTX Ada, a linha RTX A e as L40/L40S. GPUs GeForce não entram na lista. O mesmo cuidado vale para [edge blending de projetores](https://blog.tyar.com.br/edge-blending-projetores-como-fazer/), em que a Dataton também exige sincronismo em nível de quadro.

Dois cuidados de instalação citados pela Dataton: os cabos de sincronismo (CAT6 ou superior) não podem ser ligados a switch ou ponto de rede, e a cadeia deve ser linear, com uma única saída definida como fonte de tempo.

## Erros comuns ao montar um videowall LCD

- **Usar TV comercial em vez de monitor de videowall:** sem operação 24/7 e com bordas largas, a parede envelhece rápido e as emendas ficam evidentes.
- **Produzir conteúdo na resolução errada:** vídeo 1080p ampliado para um 3x3 fica borrado.
- **Ignorar energia e peso:** nove VMB-U somam cerca de 1.980 W típicos e 190 kg só de telas, sem contar suportes. A parede e o circuito elétrico precisam ser avaliados antes.
- **Misturar GPUs sem sincronismo:** o desalinhamento entre servidores aparece em movimentos rápidos e letreiros que atravessam telas.
- **Esquecer a manutenção:** prefira suportes que permitam retirar uma tela do meio da matriz sem desmontar a parede.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega media servers e workstations para videowalls, projeção mapeada e instalações multimídia, com +25 anos de experiência, +3.600 projetos e casos como o Museu do Futebol. Definimos com você número de saídas, GPU profissional, sincronismo e armazenamento para o conteúdo do projeto. Veja a linha de [MediaServer WATCHOUT](https://tyar.com.br/produtos/mediaserver-watchout) e os [cases da Tyar](https://tyar.com.br/cases).

---

**Fontes:**

- [Samsung VMB-R 55" (LH55VMBRBGBXEN) — especificações](https://www.samsung.com/ie/business/smart-signage/video-wall/vmb-r-fhd-1080p-500nit-ip5x-088mm-lh55vmbrbgbxen/)
- [Samsung VMB-U 55" (LH55VMBUBGBXEN) — especificações](https://www.samsung.com/uk/business/smart-signage/video-wall/vmb-u-fhd-1080p-500nit-ip5x-35mm-lh55vmbubgbxen/)
- [Samsung VMB-E 55" (LH55VMBEBGBXXP) — especificações](https://www.samsung.com/ph/business/smart-signage/video-wall/vmb-e-fhd-1080p-500nit-ip5x-1-74mm-lh55vmbebgbxxp/)
- [Dataton — WATCHOUT 7: Display Servers](https://docs.dataton.com/watchout-7-new/watchout/network-setup/display-servers.html)
- [Dataton — Using Multiple Display Outputs](https://dataton.com/watchout-users-guide/displays-and-projectors/using-multiple-display-outputs)
- [Dataton — Achieving frame accurate sync between display servers](https://knowledge.dataton.com/knowledge/achieving-frame-accurate-sync-between-display-servers)
- [Dataton — WATCHPAX 64: Hardware Sync](https://docs.dataton.com/guide/wp64/synchronization/hardware-sync.html)
- [NVIDIA RTX PRO Sync](https://www.nvidia.com/en-us/design-visualization/solutions/rtx-pro-sync/)
