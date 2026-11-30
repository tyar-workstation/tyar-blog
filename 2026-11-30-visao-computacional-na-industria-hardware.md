---
title: "Visão computacional na indústria: como dimensionar o hardware"
slug: "visao-computacional-na-industria-hardware"
description: "Como dimensionar o hardware de visão computacional na indústria: banda das câmeras, fluxos por GPU, servidor de treino e storage para inspeção com IA."
date: "2026-11-30"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["visão computacional", "inspeção visual com IA", "DeepStream", "GigE Vision", "NVIDIA L4", "YOLO", "indústria 4.0"]
focus_keyword: "visão computacional na indústria"
link_terms: ["visão computacional na indústria", "inspeção visual com IA", "câmeras por GPU", "GigE Vision"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quantas câmeras uma GPU consegue analisar com visão computacional?"
    a: "Depende do modelo, do codec e da resolução. No benchmark oficial do DeepStream 7.1, com fluxos 1080p a 30 fps, detector TrafficCamNet, rastreador e dois classificadores secundários, a NVIDIA L4 processou 81 fluxos H.265 e 68 fluxos H.264. Com modelos mais pesados, como transformers de visão, esse número cai várias vezes."
  - q: "Preciso de servidor com GPU ou um Jetson basta para inspeção visual?"
    a: "Para uma a poucas câmeras junto à máquina, um Jetson Orin costuma bastar. Quando a planta tem dezenas de câmeras ou vários modelos rodando ao mesmo tempo, um servidor com GPUs centraliza a inferência. O treino e o retreino dos modelos normalmente ficam em uma workstation ou servidor com GPU no datacenter."
  - q: "Como calcular a banda de rede de uma câmera industrial?"
    a: "Multiplique resolução em pixels por bytes por pixel e por quadros por segundo. Uma câmera de 1920 × 1200 em Mono8 a 30 fps gera 69,12 MB/s; três delas (207,36 MB/s) não cabem em um link de 1 Gbit/s, que tem 125 MB/s brutos."
  - q: "Quantas imagens são necessárias para treinar um modelo de inspeção visual?"
    a: "Varia muito com o problema. No exemplo da NVIDIA para placas de circuito, um classificador OK/defeito foi ajustado com cerca de 600 imagens rotuladas, depois de adaptar o modelo base com cerca de 700 mil imagens sem rótulo, chegando a 98,5% de acurácia."
---

# Visão computacional na indústria: como dimensionar o hardware

Para dimensionar o hardware de visão computacional na indústria, comece pelas câmeras: quantas são, em que resolução, codec e taxa de quadros. Esses números definem a banda de rede, quantas GPUs são necessárias para decodificar e inferir em tempo real e quanto storage o dataset de treino vai exigir. Como referência, no benchmark oficial do DeepStream uma única NVIDIA L4 analisou 81 fluxos 1080p a 30 fps em H.265 com detector, rastreador e dois classificadores.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O projeto tem duas cargas diferentes: **inferência** contínua na linha (latência, muitos fluxos) e **treino/retreino** dos modelos (memória de GPU, dataset, storage).
- A banda de cada câmera é resolução × bytes por pixel × fps: uma câmera 1920 × 1200 Mono8 a 30 fps já consome 69,12 MB/s.
- Quantas câmeras cabem por GPU depende mais do modelo do que da GPU: na L4, o YOLOv8s em INT8 chega a 1.123 quadros/s, enquanto um PeopleNet baseado em ViT fica em 119 quadros/s.
- Decodificação de vídeo e rede costumam virar gargalo antes da inferência; conte decodificadores e portas.
- Valide sempre com o seu modelo e o seu vídeo: benchmarks de fabricante são ponto de partida, não garantia.

## Quais aplicações de visão computacional a indústria mais usa?

As mais comuns em chão de fábrica e logística são inspeção de qualidade (riscos, trincas, solda, peças faltando), verificação de montagem, leitura de códigos e caracteres, contagem e rastreamento de itens em esteira, segurança do trabalho (EPI, zonas proibidas) e monitoramento de pátios e docas. Cada uma tem um perfil de carga diferente:

| Aplicação | Câmeras típicas | O que pesa no hardware |
|---|---|---|
| Inspeção de qualidade na linha | Industriais (GigE Vision), alta resolução, disparo por peça | Latência baixa, banda de rede, modelo preciso |
| Segurança do trabalho / EPI | Câmeras IP (H.264/H.265), muitas por planta | Número de fluxos, decodificação de vídeo |
| Logística e pátio | Câmeras IP, cobertura ampla | Fluxos, rastreamento de objetos, armazenamento de eventos |
| Verificação de montagem | Poucas câmeras por posto | Modelo customizado, retreino frequente |

Quando a análise precisa ficar dentro da própria máquina, o caminho é a inferência na borda, tema que detalhamos em [edge AI e hardware para inferência local](https://blog.tyar.com.br/edge-ai-hardware-para-inferencia-local/). Aqui o foco é o projeto completo: rede, servidor de inferência centralizado, treino e dados.

## Como calcular a banda de rede das câmeras?

Câmeras industriais GigE Vision costumam enviar imagem sem compressão. A Beckhoff, na documentação do TwinCAT Vision, usa a fórmula simplificada:

**Taxa de dados (bytes/s) = resolução (pixels) × bytes por pixel × fps**

No exemplo da própria documentação:

| Cenário | Cálculo | Taxa |
|---|---|---|
| 1 câmera 1920 × 1200, Mono8, 30 fps | 1920 × 1200 × 1 × 30 | 69,12 MB/s |
| 3 câmeras iguais, 30 fps | 3 × 69,12 MB/s | 207,36 MB/s |
| 3 câmeras iguais, 15 fps | 3 × 1920 × 1200 × 1 × 15 | 103,68 MB/s |

Um link de 1 Gbit/s tem 125 MB/s brutos, e a documentação considera algo entre 110 e 115 MB/s utilizáveis nesse exemplo, valor que precisa ser testado na operação real. Ou seja: três câmeras a 30 fps não cabem em uma porta de 1 GbE compartilhada. As saídas são porta dedicada por câmera, câmeras 10GigE, redução de fps ou disparo escalonado. Imagem colorida (3 bytes por pixel) triplica a conta.

Câmeras IP de segurança, por outro lado, enviam vídeo comprimido em H.264 ou H.265. A rede pesa menos, mas o servidor precisa decodificar cada fluxo antes de inferir, e é aí que entram os decodificadores de hardware da GPU.

## Quantas câmeras uma GPU consegue processar?

A NVIDIA publica no guia de desempenho do DeepStream 7.1 quantos fluxos 1080p a 30 fps cada GPU sustenta em um pipeline de referência: decodificação, detector TrafficCamNet (ResNet18), rastreador IOU e dois classificadores secundários.

| GPU | Fluxos H.265 @ 30 fps | Fluxos H.264 @ 30 fps |
|---|---|---|
| NVIDIA L4 | 81 | 68 |
| NVIDIA A2 | 31 | 31 |
| NVIDIA T4 | 45 | 31 |
| NVIDIA L40 | 166 | 75 |
| NVIDIA H100 | 229 | 148 |
| Jetson AGX Orin | 37 | 15 |
| Jetson Orin NX | 16 | 13 |

Dois detalhes importam. Primeiro, o codec muda o resultado: na L40, H.265 rende mais que o dobro de fluxos de H.264. Segundo, esse é um modelo leve e otimizado. O mesmo guia mostra quanto o modelo pesa, em quadros por segundo totais por GPU:

| Modelo (precisão) | L4 | L40 | H100 |
|---|---|---|---|
| PeopleNet ResNet34 (INT8) | 1.580 | 4.571 | 6.831 |
| YOLOv8s (INT8) | 1.123 | 2.213 | 2.993 |
| YOLOv9t (FP16) | 1.019 | 2.260 | 2.688 |
| PeopleNet ViT (INT8) | 119 | 362 | 495 |

Trocar uma CNN por um transformer de visão reduziu a vazão da L4 em mais de dez vezes. Na prática, quatro câmeras a 30 fps com um modelo ViT já consomem toda a L4; com YOLOv8s em INT8, a mesma placa tem folga de inferência para dezenas de câmeras, e o limite passa a ser a decodificação. Precisão reduzida (INT8, FP8) faz diferença direta nesse cálculo, como explicamos em [quantização FP8 e INT4 e o efeito na memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

Para a regra geral de como escolher GPU por memória e carga, veja [como dimensionar GPU em um servidor para IA on-premise](https://blog.tyar.com.br/servidor-para-ia-on-premise-como-dimensionar-gpu/).

## E o hardware para treinar os modelos?

Modelos de inspeção quase sempre precisam ser ajustados ao produto da fábrica, e retreinados quando muda a peça, a iluminação ou o fornecedor. A boa notícia é que o volume de dados rotulados pode ser pequeno. No exemplo publicado pela NVIDIA com TAO 6 e DeepStream 8 para placas de circuito impresso:

- o modelo base NV-DINOv2 foi adaptado ao domínio com cerca de 700 mil imagens de PCB **sem rótulo** (aprendizado autossupervisionado);
- o classificador OK/defeito foi ajustado com cerca de 600 imagens rotuladas para treino e 400 para teste;
- a acurácia subiu de 93,8% (modelo genérico) para 98,5% (modelo adaptado);
- com destilação, um modelo menor (aluno ResNet34 a partir de um ConvNeXt) ganhou 3% de acurácia e ficou 81% menor, o que facilita rodar em hardware de borda.

Isso define o perfil do ambiente de treino: GPU com memória suficiente para modelos de visão de base, CPU e RAM para o pré-processamento das imagens e storage rápido para centenas de milhares de arquivos. Em projetos de uma linha ou de um time pequeno, uma workstation com GPU profissional resolve; para várias plantas e retreinos frequentes, um servidor de GPUs compartilhado faz mais sentido. Uma [workstation para IA sob medida](https://workstations.tyar.com.br/) costuma ser o ponto de partida do time de visão. A configuração de CPU, RAM e disco para esse perfil está detalhada em [workstation para ciência de dados: como configurar](https://blog.tyar.com.br/workstation-para-ciencia-de-dados-como-configurar/).

## Quanto storage um projeto de visão computacional precisa?

Duas frentes geram dados: o dataset de treino (imagens brutas, rótulos, versões) e o histórico de produção (eventos, recortes de defeitos, eventualmente vídeo). Com a mesma fórmula da banda, uma única câmera Mono8 1920 × 1200 a 30 fps gravando tudo produziria 69,12 MB/s, cerca de 6 TB por dia. Por isso a prática é guardar só eventos e amostras relevantes, e manter o vídeo contínuo apenas quando há exigência de auditoria. O dimensionamento de capacidade e desempenho está em [storage para IA: como dimensionar](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).

## Exemplos de dimensionamento

Pontos de partida para validar em prova de conceito:

| Cenário | Arquitetura inicial |
|---|---|
| 1 posto de inspeção, 2 câmeras GigE, defeitos simples | Jetson Orin junto à máquina, uma porta de rede por câmera; treino em workstation com GPU |
| 30 câmeras IP de segurança do trabalho (EPI) em uma planta | Servidor com 1 L4 (referência de 68 a 81 fluxos 1080p30 no modelo leve), com folga para crescer |
| 80 câmeras IP com detecção + rastreamento + classificação | Servidor com 2 L4 ou 1 GPU maior, separando a carga por planta ou por modelo |
| Várias plantas, modelos customizados por linha, retreino semanal | Servidor de GPUs central para treino + inferência local por planta + storage dedicado |

## Erros comuns

- **Dimensionar pela câmera, não pelo modelo.** O mesmo número de câmeras pode exigir uma ou dez GPUs, dependendo da arquitetura do modelo.
- **Ignorar a rede.** Câmeras GigE sem compressão saturam 1 GbE rapidamente; perda de pacotes vira imagem descartada.
- **Esquecer a decodificação.** Com câmeras IP, os decodificadores de vídeo da GPU podem limitar antes dos Tensor Cores.
- **Não prever retreino.** Mudou a peça ou a luz, a acurácia cai. Sem ambiente de treino, o projeto para.
- **Gravar tudo.** Vídeo contínuo de muitas câmeras multiplica o storage sem melhorar o modelo.
- **Não monitorar as GPUs em produção.** Utilização e temperatura indicam quando a planta está no limite; veja [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, das workstations em que o time treina os modelos aos servidores com GPU que analisam as câmeras em produção. Com mais de 25 anos de experiência e mais de 3.600 projetos, partimos dos números reais da sua planta (câmeras, codecs, modelos e latência) para definir GPU, rede e storage, com marcas homologadas e suporte pós-venda.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para inferência de visão computacional](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – DeepStream 7.1 Performance](https://docs.nvidia.com/metropolis/deepstream/7.1/text/DS_Performance.html)
- [NVIDIA Technical Blog – Build a Real-Time Visual Inspection Pipeline with NVIDIA TAO 6 and NVIDIA DeepStream 8](https://developer.nvidia.com/blog/build-a-real-time-visual-inspection-pipeline-with-nvidia-tao-6-and-nvidia-deepstream-8)
- [Beckhoff – Bandwidth management for GigE Vision (TwinCAT 3 Vision)](https://infosys.beckhoff.com/content/1033/tf7xxx_tc3_vision/22185723659.html)
- [NVIDIA – L4 Tensor Core GPU](https://www.nvidia.com/en-us/data-center/l4/)
