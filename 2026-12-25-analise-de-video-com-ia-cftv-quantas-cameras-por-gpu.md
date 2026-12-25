---
title: "Análise de vídeo com IA (CFTV): quantas câmeras por GPU?"
slug: "analise-de-video-com-ia-cftv-quantas-cameras-por-gpu"
description: "Quantas câmeras 1080p uma GPU analisa com IA? Veja benchmarks DeepStream (L4, L40, H100, Jetson), o peso do modelo e como dimensionar o servidor de CFTV."
date: "2026-12-25"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["análise de vídeo com IA", "CFTV inteligente", "DeepStream", "NVIDIA L4", "video analytics", "NVDEC", "Jetson Orin"]
focus_keyword: "análise de vídeo com IA"
link_terms: ["análise de vídeo com IA", "câmeras por GPU", "video analytics", "DeepStream"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quantas câmeras uma NVIDIA L4 consegue analisar com IA?"
    a: "No benchmark oficial do DeepStream 7.1, com um detector leve (TrafficCamNet ResNet18) e dois classificadores, a L4 sustentou 81 streams 1080p a 30 fps em H.265 e 68 em H.264. Com modelos mais pesados o número cai bastante, então é preciso testar com o modelo real."
  - q: "O que limita o número de câmeras por GPU?"
    a: "Três fatores: a decodificação de vídeo (motores NVDEC), o custo do modelo de IA por quadro (resolução de entrada, arquitetura, precisão INT8 ou FP16) e o rastreador de objetos. O gargalo costuma ser o modelo quando se usa detectores grandes como transformers."
  - q: "Preciso analisar todos os quadros de cada câmera?"
    a: "Nem sempre. O DeepStream permite um intervalo de inferência (por exemplo, inferir um quadro sim, outro não) com o rastreador preenchendo os intervalos. Isso aumenta o número de câmeras por GPU, com algum custo em precisão para objetos rápidos."
  - q: "Vale usar Jetson em vez de servidor com GPU?"
    a: "Jetson faz sentido para poucas câmeras por ponto (no benchmark, o AGX Orin sustentou 37 streams H.265 com o modelo leve) ou onde não há link para centralizar o vídeo. Para dezenas ou centenas de câmeras num mesmo local, um servidor com GPUs de data center centraliza a gestão."
---

# Análise de vídeo com IA (CFTV): quantas câmeras por GPU?

Uma GPU de data center como a NVIDIA L4 analisa de algumas dezenas a pouco mais de 80 câmeras 1080p a 30 fps com IA, dependendo do modelo: no benchmark oficial do DeepStream 7.1, com detector leve, foram 81 streams H.265 e 68 H.264. Com detectores pesados (transformers como RT-DETR ou Grounding DINO), o número cai para a faixa de unidades a poucas dezenas por GPU. Por isso, o dimensionamento correto parte do modelo que você vai rodar, não só da GPU.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O número de câmeras por GPU depende de três coisas: decodificação de vídeo (NVDEC), custo do modelo por quadro e rastreador.
- Benchmark NVIDIA DeepStream 7.1 (1080p30, modelo leve): L4 = 81 streams H.265; L40 = 166; H100 = 229; Jetson AGX Orin = 37.
- Com modelos maiores, a própria NVIDIA documenta quedas fortes: 50 streams com RT-DETR ResNet50 e 6 com Grounding DINO na configuração de referência do RT-CV.
- Reserve 10 a 15% de folga abaixo do máximo medido, como recomenda a documentação da NVIDIA.
- Faça uma prova de conceito com suas câmeras, codec e modelo antes de fechar a quantidade de GPUs.

## Por que não existe um número fixo de câmeras por GPU?

Um pipeline de análise de vídeo com IA tem várias etapas, e cada uma pode virar gargalo. A NVIDIA descreve o desempenho do DeepStream como "ponta a ponta": captura e decodificação do vídeo, pré-processamento, agrupamento em lotes (batching), inferência e pós-processamento para gerar metadados.

Na prática, três fatores definem o teto:

1. **Decodificação.** Cada câmera chega comprimida (H.264 ou H.265) e precisa ser decodificada antes da IA. Isso é feito pelos motores NVDEC da GPU, separados dos núcleos de IA. A L4, por exemplo, tem 4 NVDEC e 4 decodificadores JPEG, segundo a ficha técnica da NVIDIA.
2. **Modelo de IA.** Um detector leve como ResNet18 a 960×544 em INT8 custa uma fração do que custa um transformer de detecção em FP16. A diferença chega a uma ordem de grandeza no número de streams.
3. **Rastreador e modelos secundários.** Rastrear objetos (IOU, NvDCF) e rodar classificadores em cima de cada detecção (tipo de veículo, marca, atributos de pessoa) soma carga.

É a mesma lógica que separa treino de inferência, que detalhamos em [o que muda na GPU para inferência de IA](https://blog.tyar.com.br/gpu-para-inferencia-de-ia-o-que-muda-do-treino/): em vídeo, o que importa é a vazão sustentada, quadro após quadro, por câmera.

## Quantas câmeras cada GPU sustenta? (benchmark oficial)

A tabela abaixo vem da documentação de desempenho do DeepStream 7.1. O teste usa N streams 1080p a 30 fps, o detector TrafficCamNet (ResNet18, podado), rastreador IOU e dois classificadores secundários ResNet18 (tipo e marca de veículo), com renderização desligada.

| GPU | Streams 1080p30 (H.265) | Streams 1080p30 (H.264) |
|---|---|---|
| H100 | 229 | 148 |
| A100 PCIe 40 GB | 180 | 93 |
| L40 | 166 | 75 |
| A30 | 150 | 98 |
| RTX A6000 | 101 | 49 |
| L4 | 81 | 68 |
| A10 | 79 | 43 |
| T4 | 45 | 31 |
| A2 | 31 | 31 |
| Jetson AGX Orin | 37 | 15 |
| Jetson Orin NX | 16 | 13 |
| Jetson Orin Nano | 13 | 8 |

Dois cuidados ao ler esses números. Primeiro, o modelo é deliberadamente leve; é um teto, não uma promessa. Segundo, os resultados variam com o codec e o arquivo de teste: na mesma L4, H.265 rendeu 81 streams com a GPU em 100% de uso, enquanto H.264 rendeu 68 com 75,7%. Suas câmeras, com seu bitrate e seu GOP, vão se comportar de forma própria.

## E com modelos mais pesados?

A mesma documentação traz o desempenho de modelos pré-treinados do NVIDIA TAO em quadros por segundo agregados (vídeo 1080p H.265). Dividindo por 30 fps, dá para estimar o equivalente em câmeras, só para comparar:

| Modelo (L4) | Precisão | FPS total, sem rastreador | Equivalente aproximado a 30 fps |
|---|---|---|---|
| PeopleNet ResNet34 (960×544) | INT8 | 1.580 | ~52 câmeras |
| YOLOv8s (640×640) | INT8 | 1.123 | ~37 câmeras |
| YOLOv9t (640×640) | FP16 | 1.019 | ~34 câmeras |
| PeopleNet ViT (960×544) | INT8 | 119 | ~4 câmeras |

A troca de uma rede convolucional (ResNet34) por um transformer (ViT) no mesmo PeopleNet derruba o desempenho em mais de 13 vezes. No microserviço RT-CV da NVIDIA (detecção e rastreamento em streams RTSP 1080p30 H.264, FP16), a configuração de referência documentada chega a 50 streams com RT-DETR ResNet50, 11 com RT-DETR EfficientViT/L2 e 6 com Grounding DINO, um modelo de detecção por texto livre.

Resumo prático: se o projeto pede detecção por descrição em linguagem natural ou modelos de grande porte, conte com poucas câmeras por GPU e planeje GPUs maiores, como as discutidas em [L40S ou RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/).

## Exemplos de dimensionamento

Os cenários abaixo usam os números oficiais acima e a folga de 10 a 15% recomendada pela NVIDIA. São pontos de partida para uma prova de conceito, não substituem o teste.

**Condomínio logístico, 60 câmeras, contagem de veículos e pessoas com detector leve.**
Com um modelo da família TrafficCamNet/PeopleNet ResNet em INT8, uma L4 tem teto de 68 a 81 streams. Com 15% de folga, fica em ~58 a 69. Uma L4 atende no limite; duas dão margem para crescer e para redundância.

**Indústria, 120 câmeras, detecção de EPI com YOLOv8s.**
A L4 rende ~37 câmeras equivalentes sem rastreador. Com rastreador NvDCF são 984 FPS (~32 câmeras) e, com folga, ~28 por GPU: cinco L4 para 120 câmeras com margem. Uma alternativa é uma L40-class com teto bem maior por placa. Para escolher o chassi, veja [servidor GPU com 1 a 8 GPUs](https://blog.tyar.com.br/servidor-gpu-configuracoes-de-1-a-8-gpus/).

**Varejo, 8 câmeras por loja, 40 lojas.**
Centralizar 320 streams exige link de dados robusto em cada loja. Aqui um Jetson Orin NX por loja (16 streams H.265 no modelo leve) costuma ser mais racional, com só metadados indo para a sede. O tema está em [edge AI: hardware para inferência local](https://blog.tyar.com.br/edge-ai-hardware-para-inferencia-local/).

**Busca semântica em vídeo (“pessoa de mochila vermelha”).**
Com Grounding DINO, a referência é de 6 streams por GPU. Para 30 câmeras ao vivo, são 5 ou mais GPUs, ou uma estratégia mista: detector leve em tempo real e o modelo pesado só sob demanda.

## O resto do servidor também importa

- **CPU e rede.** No benchmark, a CPU chegou a 46% com 81 streams H.265 na L4. Ingestão RTSP de dezenas de câmeras exige CPU e placa de rede proporcionais.
- **Armazenamento.** Se o servidor também grava, o storage precisa absorver escrita contínua de todas as câmeras. Os critérios estão em [storage para IA: como dimensionar](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).
- **Energia.** A L4 tem TDP de 72 W em formato low-profile de um slot, o que permite várias por servidor sem refrigeração especial. GPUs maiores pedem atenção a fontes e kW por rack.
- **Privacidade.** Imagens de pessoas são dados pessoais. Processar no próprio ambiente ajuda no controle; veja [LLM on-premise e LGPD](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/), cujos princípios valem para vídeo.

Para aplicações de linha de produção (inspeção de qualidade, defeitos), o dimensionamento muda porque as câmeras costumam ser de alta resolução e alta taxa de quadros; tratamos isso em [visão computacional na indústria](https://blog.tyar.com.br/visao-computacional-na-industria-hardware/).

## Erros comuns

- **Dimensionar pelo número de câmeras sem fixar o modelo.** O mesmo servidor pode atender 80 ou 4 câmeras por GPU, conforme a rede neural.
- **Usar o máximo do benchmark como meta.** O benchmark desliga renderização e OSD. Em produção, deixe 10 a 15% de folga.
- **Esquecer o codec.** H.264 e H.265 rendem diferente na mesma GPU. Confirme o que as câmeras entregam.
- **Analisar todos os quadros sem necessidade.** Usar intervalo de inferência com rastreador entre quadros aumenta a capacidade; a própria NVIDIA usa esse recurso (interval=1) para atingir algumas contagens publicadas.
- **Pular a prova de conceito.** Teste com gravações reais das suas câmeras, à noite e de dia.

Para dimensionar o hardware a partir do seu modelo e da sua quantidade de câmeras, incluindo a estação de desenvolvimento onde a equipe treina e testa os modelos, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) acelera a fase de prova de conceito antes de ir para o servidor.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores com GPU para análise de vídeo com IA, da prova de conceito à produção, com marcas homologadas e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos. Veja as opções em [infraestrutura para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e em [servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA DeepStream 7.1 – DS Performance](https://docs.nvidia.com/metropolis/deepstream/7.1/text/DS_Performance.html)
- [NVIDIA VSS – RT-CV Performance](https://docs.nvidia.com/vss/3.2.1/performance-rt-cv.html)
- [NVIDIA L4 Tensor Core GPU – especificações](https://www.nvidia.com/en-us/data-center/l4/)
