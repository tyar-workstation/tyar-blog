---
title: "Manutenção preditiva com IA: qual hardware é necessário"
slug: "manutencao-preditiva-com-ia-hardware-necessario"
description: "Hardware para manutenção preditiva com IA: volume dos sensores, XGBoost em GPU, Chronos-Bolt e TimesFM, quando a CPU basta e exemplos de dimensionamento."
date: "2026-12-20"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["manutenção preditiva com IA", "séries temporais", "análise de vibração", "XGBoost GPU", "Chronos-Bolt", "TimesFM", "indústria 4.0"]
focus_keyword: "manutenção preditiva com IA"
link_terms: ["manutenção preditiva com IA", "modelos de séries temporais", "análise de vibração com IA"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Manutenção preditiva com IA precisa de GPU?"
    a: "Nem sempre. Modelos de previsão como o Chronos-Bolt rodam em CPU, segundo a própria documentação, e modelos de árvore como o XGBoost treinam bem em CPU com bases moderadas. A GPU passa a compensar com muitos ativos, sinais de vibração brutos em alta frequência, redes neurais profundas e ajuste fino de modelos de base."
  - q: "Quanto dado um sensor de vibração gera?"
    a: "No conjunto de rolamentos do IMS (Universidade de Cincinnati), cada canal foi amostrado a 20.480 Hz. Gravado continuamente em ponto flutuante de 4 bytes, um único canal geraria cerca de 82 KB por segundo, ou aproximadamente 7 GB por dia. Por isso a prática é capturar janelas periódicas ou extrair características na borda."
  - q: "O que são modelos de base para séries temporais?"
    a: "São modelos pré-treinados em grandes volumes de séries que fazem previsão sem treino específico (zero-shot). Exemplos abertos são o Chronos-Bolt, da Amazon, com versões de 9M a 205M de parâmetros, e o TimesFM 2.5, do Google, com 200M de parâmetros e contexto de até 16 mil pontos."
  - q: "XGBoost em GPU é muito mais rápido que em CPU?"
    a: "Em bases grandes, sim. A NVIDIA relatou treino até 8 vezes mais rápido em um GH200 do que em um servidor com 112 núcleos Xeon 8480CL, em um conjunto de 1 TB. Para ativar, basta definir device='cuda' com tree_method='hist'."
---

# Manutenção preditiva com IA: qual hardware é necessário

A manutenção preditiva com IA usa dados de sensores (vibração, temperatura, corrente, pressão) para prever falhas antes que elas parem a linha, e boa parte dela roda em CPU. O hardware é definido pelo volume de dados dos sensores, pelo número de ativos monitorados e pelo tipo de modelo: árvores como o XGBoost e modelos de previsão compactos como o Chronos-Bolt cabem em servidores comuns, enquanto sinais brutos de alta frequência, redes neurais profundas e ajuste fino de modelos de base justificam GPU.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Comece pelos sensores: taxa de amostragem, número de canais e se o sinal é guardado bruto ou como características. Isso define rede, storage e onde processar.
- Um canal de vibração a 20.480 Hz gravado continuamente gera cerca de 7 GB por dia; capturar janelas ou extrair características na borda reduz isso drasticamente.
- XGBoost treina em GPU com um único parâmetro (`device="cuda"`) e a NVIDIA mediu até 8 vezes mais velocidade que 112 núcleos de CPU em 1 TB de dados.
- Modelos de base para séries temporais são pequenos: Chronos-Bolt vai de 9M a 205M de parâmetros e roda em CPU; o TimesFM 2.5 tem 200M.
- A GPU vale mais no treino e no retreino do que na inferência diária, que costuma ser leve.

## Quais dados a manutenção preditiva usa?

Os projetos industriais combinam sinais de naturezas muito diferentes, e cada um pesa de um jeito no hardware:

| Sinal | Frequência típica de coleta | O que pesa |
|---|---|---|
| Vibração (acelerômetros) | Milhares de amostras por segundo por canal | Volume bruto, rede, storage, pré-processamento (FFT, espectro) |
| Temperatura, pressão, vazão | De segundos a minutos (via CLP, SCADA, historiador) | Número de tags, retenção histórica |
| Corrente e tensão do motor | Alta frequência para análise de assinatura elétrica | Volume, extração de características |
| Ordens de serviço e falhas registradas | Eventos | Qualidade dos rótulos, integração com ERP/CMMS |

Para ter uma referência concreta: no conjunto público de rolamentos do Center for Intelligent Maintenance Systems (IMS), da Universidade de Cincinnati, cada arquivo é um trecho de 1 segundo com 20.480 pontos, amostrado a 20 kHz, com até 8 canais por ensaio. Os três ensaios de rolamento até a falha somam cerca de 6,1 GB descompactados, mesmo gravando apenas janelas periódicas.

Fazendo a conta para gravação contínua: 20.480 amostras por segundo × 4 bytes (ponto flutuante de 32 bits) = cerca de 82 KB/s por canal, ou aproximadamente 7 GB por dia. Com 4 canais por máquina e 50 máquinas, seriam cerca de 1,4 TB por dia. É por isso que quase todo projeto captura janelas em intervalos definidos ou calcula características (RMS, curtose, bandas do espectro) perto da máquina e envia só o resultado.

## Que tipo de modelo cada problema pede?

| Abordagem | Exemplos | Onde treina bem | Observação |
|---|---|---|---|
| Regras e limiares | Alarmes por nível de vibração (RMS) | Não treina | Base de qualquer projeto; não antecipa falhas novas |
| Árvores de decisão em características | XGBoost, LightGBM | CPU em bases moderadas; GPU em bases grandes | Ótima relação custo/resultado para dados tabulares |
| Detecção de anomalias | Autoencoders, isolation forest | CPU ou GPU leve | Útil quando há poucas falhas registradas |
| Redes profundas no sinal bruto | CNN 1D, LSTM, transformers | GPU | Dispensa engenharia de características, mas exige mais dados e GPU |
| Modelos de base para previsão | Chronos-Bolt, TimesFM | Inferência em CPU ou GPU; ajuste fino em GPU | Prevê tendência sem treino específico (zero-shot) |

Na maioria das fábricas, o caminho mais curto é extrair características dos sinais e treinar um modelo de árvore; redes profundas e modelos de base entram quando o volume cresce ou as características manuais não capturam a falha.

## XGBoost em GPU: quando compensa?

A documentação do XGBoost informa que treino, predição e avaliação podem ser acelerados em GPUs CUDA, e que basta definir `device="cuda"` com `tree_method="hist"`. Os dados ficam na GPU em formato comprimido, que costuma ocupar cerca de 1/4 do espaço de uma matriz esparsa em ponto flutuante. A documentação atual pede CUDA 12.9 ou superior.

O limite é a memória da GPU. Para bases maiores que a VRAM, o XGBoost 3.0 trouxe o modo de memória externa, em que os dados ficam na RAM do servidor e são transmitidos à GPU a cada iteração. Em teste publicado pela NVIDIA, um único GH200 (80 GB de HBM3 e 480 GB de LPDDR5X ligados por NVLink-C2C de 900 GB/s) treinou um modelo com 1 TB de dados em minutos, até 8 vezes mais rápido que um servidor com dois Xeon 8480CL (112 núcleos), em conjuntos de dados largos. A própria NVIDIA compara: a alternativa seria um servidor CPU com cerca de 2 TB de RAM ou um pequeno cluster de 8 a 16 GPUs H100.

Para bases de alguns gigabytes, uma boa CPU basta; a GPU faz diferença com retreino frequente, busca de hiperparâmetros ou histórico de muitas plantas. O mesmo raciocínio vale para o pré-processamento em massa com Spark, detalhado em [Spark com GPU (RAPIDS): como dimensionar](https://blog.tyar.com.br/spark-com-gpu-rapids-como-dimensionar/).

## Modelos de base para séries temporais pedem muito hardware?

Não, e esse é um ponto que muda o orçamento. Ao contrário dos LLMs, os modelos de base para séries temporais são pequenos:

| Modelo | Parâmetros | Contexto | Licença dos pesos | Observação |
|---|---|---|---|---|
| Chronos-Bolt Tiny / Mini / Small / Base (Amazon) | 9M / 21M / 48M / 205M | — | Apache-2.0 | Roda em CPU e GPU; aceita covariáveis |
| TimesFM 2.5 (Google) | 200M (+ cabeça de quantis opcional de 30M) | Até 16 mil pontos | Apache-2.0 | Quantis até 1 mil passos à frente; covariáveis via XReg |
| TimesFM 3.0 (Google) | 330M | — | Não comercial | O repositório proíbe uso comercial ou em produção dos pesos |

A Amazon informa que o Chronos-Bolt é até 250 vezes mais rápido e 20 vezes mais eficiente em memória que o Chronos original do mesmo tamanho, e que a versão Base supera a precisão do Chronos Large sendo mais de 600 vezes mais rápida. A documentação diz que os modelos podem ser implantados em instâncias com CPU ou GPU, e o exemplo de implantação usa uma instância só de CPU. Para ajuste fino, a recomendação da AWS é usar uma instância com GPU, como a g5.2xlarge.

Na prática, prever a tendência de centenas de ativos com um modelo de 200M de parâmetros cabe em um servidor convencional; uma GPU de entrada acelera lotes grandes e o ajuste fino. Em uso comercial, prefira versões com pesos Apache-2.0.

## Na borda ou no servidor central?

A decisão segue a mesma lógica da [visão computacional na indústria](https://blog.tyar.com.br/visao-computacional-na-industria-hardware/): o que precisa de latência baixa ou geraria tráfego enorme fica perto da máquina; o que precisa de histórico e de muitos ativos fica no servidor.

- **Na borda (gateway ou PC industrial, módulo com GPU embarcada):** aquisição do sinal bruto, FFT, características e anomalias simples, reduzindo o tráfego. Os critérios de escolha estão em [edge AI e hardware para inferência local](https://blog.tyar.com.br/edge-ai-hardware-para-inferencia-local/).
- **No servidor central:** histórico consolidado, treino e retreino, previsão de vida útil remanescente, painéis e integração com o sistema de manutenção.
- **Storage:** planeje retenção por tipo de dado e NVMe para a área de treino; veja [storage para IA: como dimensionar](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).

## Exemplos de dimensionamento

Pontos de partida para validar em piloto:

| Cenário | Dados | Configuração inicial |
|---|---|---|
| Piloto em 5 a 10 máquinas críticas | Vibração em janelas + tags do historiador | Gateway na borda para características; [workstation para IA sob medida](https://workstations.tyar.com.br/) com CPU de muitos núcleos, 64 a 128 GB de RAM e GPU de 16 a 24 GB para testes com redes profundas |
| Uma planta, 100 a 300 ativos | Características de vibração + dezenas de milhares de tags | Servidor com 32 a 64 núcleos, 256 GB de RAM, NVMe para o histórico e 1 GPU para treino de XGBoost e ajuste fino de modelos de base |
| Várias plantas, retreino semanal, sinal bruto | Terabytes de histórico consolidado | Servidor com 2 a 4 GPUs de 48 GB ou mais, muita RAM para memória externa do XGBoost, storage dedicado e processamento na borda em cada planta |

Para o time de dados que vai explorar os sinais e montar os primeiros modelos, a configuração de CPU, RAM e disco está em [workstation para ciência de dados: como configurar](https://blog.tyar.com.br/workstation-para-ciencia-de-dados-como-configurar/).

## Erros comuns

- **Comprar GPU antes de ter dados rotulados.** Sem registro confiável de falhas e ordens de serviço, nenhum hardware resolve. Comece organizando o histórico.
- **Gravar todo o sinal bruto no servidor.** Um canal a 20 kHz gera cerca de 7 GB por dia; multiplique por canais e máquinas antes de definir rede e storage.
- **Ignorar a CPU e a RAM.** Extração de características e treino de árvores dependem muito delas.
- **Usar pesos com licença não comercial em produção.** Confira a licença de cada versão do modelo de base antes de colocá-lo na linha.
- **Não prever retreino.** Troca de peça ou de regime de operação muda o comportamento normal da máquina.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, de workstations para o time de dados a servidores com GPU que consolidam o histórico de várias plantas. Com mais de 25 anos de experiência e mais de 3.600 projetos, partimos do volume dos seus sensores, do número de ativos e da frequência de retreino para definir CPU, GPU, memória e storage, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA e análise de dados](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [XGBoost – GPU Support (documentação oficial)](https://xgboost.readthedocs.io/en/stable/gpu/)
- [NVIDIA Technical Blog – Train with Terabyte-Scale Datasets on a Single NVIDIA Grace Hopper Superchip Using XGBoost 3.0](https://developer.nvidia.com/blog/train-with-terabyte-scale-datasets-on-a-single-nvidia-grace-hopper-superchip-using-xgboost-3-0)
- [AWS Machine Learning Blog – Fast and accurate zero-shot forecasting with Chronos-Bolt and AutoGluon](https://aws.amazon.com/blogs/machine-learning/fast-and-accurate-zero-shot-forecasting-with-chronos-bolt-and-autogluon/)
- [Hugging Face – Chronos-Bolt Base (model card)](https://huggingface.co/autogluon/chronos-bolt-base)
- [Google Research – TimesFM (GitHub)](https://github.com/google-research/timesfm)
- [dpmhm – IMS Bearing Dataset (descrição do conjunto de dados)](https://yanncalec.github.io/dpmhm/datasets/ims)
