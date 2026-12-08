---
title: "Treinar LLM do zero: quantas GPUs e GPU-horas são necessárias"
slug: "treinar-llm-do-zero-quantas-gpus-e-gpu-horas"
description: "Como calcular GPUs e GPU-horas para treinar um LLM do zero: fórmula 6ND, MFU, exemplos de 1B a 70B e o que os dados do Llama 3 e TinyLlama mostram."
date: "2026-12-08"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["treinar LLM do zero", "pré-treinamento de LLM", "GPU-horas", "MFU", "Chinchilla", "H200", "HGX B200"]
focus_keyword: "treinar LLM do zero"
link_terms: ["treinar LLM do zero", "GPU-horas de treinamento", "pré-treinamento de LLM", "fórmula 6ND"]
reading_time: 8
cta_product: "https://tyar.com.br/produtos/cluster"
faq:
  - q: "Como calcular quantas GPU-horas são necessárias para treinar um LLM?"
    a: "Use a aproximação de 6 FLOPs por parâmetro por token: compute = 6 × parâmetros × tokens. Divida pelo desempenho efetivo de uma GPU (pico denso em BF16 × MFU) e por 3.600 para obter GPU-horas. Para o Llama 3 405B, 6 × 405 bilhões × 15,6 trilhões dá cerca de 3,8 × 10^25 FLOPs, o mesmo valor informado pela Meta."
  - q: "Quantas GPUs são necessárias para treinar um modelo de 7B do zero?"
    a: "Depende dos tokens. Com cerca de 140 bilhões de tokens (20 por parâmetro), a estimativa é de aproximadamente 4.100 GPU-horas em H100 ou H200 com 40% de MFU, cerca de 3 semanas em 8 GPUs. Com 2 trilhões de tokens, sobe para perto de 59 mil GPU-horas, cerca de 38 dias em 64 GPUs, antes da margem para falhas e experimentos."
  - q: "Quanto tempo levou para treinar o TinyLlama?"
    a: "O TinyLlama, de 1,1 bilhão de parâmetros, foi treinado com 3 trilhões de tokens em 16 GPUs A100-40G em cerca de 90 dias, com vazão de 24 mil tokens por segundo por GPU e 56% de MFU, segundo os autores."
  - q: "Vale a pena treinar um LLM do zero ou fazer fine-tuning?"
    a: "Para a maioria das empresas, fine-tuning ou RAG sobre um modelo aberto resolve com uma fração do custo. Treinar do zero faz sentido para modelos pequenos e especializados, pesquisa acadêmica ou quando é preciso controlar todo o conjunto de dados de treino."
---

# Treinar LLM do zero: quantas GPUs e GPU-horas são necessárias

Para treinar um LLM do zero, o custo computacional é de aproximadamente 6 × parâmetros × tokens em FLOPs; dividindo esse total pelo desempenho efetivo de cada GPU, você obtém as GPU-horas. Na prática, um modelo de 1B a 7B treinado com algumas centenas de bilhões de tokens cabe em um servidor de 8 GPUs em semanas, enquanto modelos de 70B com trilhões de tokens exigem centenas a milhares de GPUs em cluster.

Este artigo aprofunda um dos pontos do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Compute de treino ≈ 6 × N (parâmetros) × D (tokens). Para o Llama 3 405B, a conta dá 3,8 × 10^25 FLOPs, o mesmo valor publicado pela Meta.
- GPU-horas = compute ÷ (pico denso em BF16 × MFU × 3.600). Em clusters grandes, a Meta mediu MFU de 38% a 43% em H100.
- A referência "compute-ótima" do Chinchilla escala parâmetros e tokens na mesma proporção; o TinyLlama usou 22B tokens para 1,1B parâmetros (20 por parâmetro).
- Os números reais do Llama 3.1 ficaram de 1,2 a 3 vezes acima da fórmula: reserve margem para falhas, reinícios e experimentos.
- Infraestrutura de treino não é só GPU: rede entre nós, storage para checkpoints e energia pesam tanto quanto.

## Como calcular o compute de treino de um LLM?

A regra prática mais usada em pré-treinamento é que cada token processado custa cerca de 6 operações de ponto flutuante por parâmetro (2 no forward e 4 no backward). Assim:

**Compute (FLOPs) ≈ 6 × N × D**

A Meta é um bom teste para a fórmula. O artigo do Llama 3 informa que o modelo de 405 bilhões de parâmetros foi pré-treinado com 15,6 trilhões de tokens usando 3,8 × 10^25 FLOPs. A conta 6 × 405 × 10^9 × 15,6 × 10^12 resulta em 3,79 × 10^25. Bate.

### E quantos tokens usar?

O estudo Chinchilla, da DeepMind, concluiu que, para um treino compute-ótimo, "o tamanho do modelo e o número de tokens de treino devem ser escalados igualmente": dobrou o modelo, dobre os dados. Na prática, o ponto de referência é próximo de 20 tokens por parâmetro; o próprio projeto TinyLlama cita uma versão "chinchilla-ótima" de 1,1B parâmetros com 22B tokens.

Modelos modernos treinam muito além disso, porque o objetivo é um modelo pequeno e barato de servir: o TinyLlama foi a 3 trilhões de tokens (cerca de 2.700 por parâmetro) e o Llama 3.1 8B a mais de 15 trilhões.

## Como transformar FLOPs em GPU-horas?

**GPU-horas = compute ÷ (pico denso BF16 da GPU × MFU × 3.600)**

Dois cuidados:

1. **Use o pico denso, não o com esparsidade.** As fichas da NVIDIA para H100 SXM e H200 SXM informam 1.979 TFLOPS em BF16 "com esparsidade"; o pré-treino usa matrizes densas, então o valor de referência é metade, cerca de 989 TFLOPS. No HGX B200 e no HGX B300, a NVIDIA informa 36 PFLOPS em BF16 por sistema de 8 GPUs, também com esparsidade, e indica que o denso é metade: 18 PFLOPS, ou 2,25 PFLOPS por GPU.
2. **MFU (Model FLOPs Utilization)** é a fração do pico que o treino realmente aproveita. A Meta reporta 38% a 43% no Llama 3 com 8 mil a 16 mil H100. Em escala pequena, otimizado, o TinyLlama chegou a 56% em A100-40G. Para planejamento, 35% a 45% é uma faixa conservadora.

| GPU | BF16 denso por GPU | Memória | Efetivo a 40% de MFU |
|---|---|---|---|
| H100 SXM | ~989 TFLOPS | 80 GB | ~396 TFLOPS |
| H200 SXM | ~989 TFLOPS | 141 GB | ~396 TFLOPS |
| B200 (HGX B200) | ~2,25 PFLOPS | 1,4 TB por sistema de 8 | ~900 TFLOPS |
| B300 (HGX B300) | ~2,25 PFLOPS | 2,1 TB por sistema de 8 | ~900 TFLOPS |

A H200 tem o mesmo pico de cálculo da H100, mas 141 GB de memória e 4,8 TB/s de banda, o que permite lotes maiores ou menos divisão do modelo entre GPUs.

## Quantas GPUs para cada tamanho de modelo?

Estimativas com H100 ou H200, BF16 e 40% de MFU, sem margem para falhas:

| Modelo | Tokens | Compute | GPU-horas | 8 GPUs | 64 GPUs | 512 GPUs |
|---|---|---|---|---|---|---|
| 1B | 20B (Chinchilla) | 1,2 × 10^20 | ~84 | ~11 h | — | — |
| 1B | 1T | 6,0 × 10^21 | ~4.200 | ~22 dias | ~2,7 dias | — |
| 7B | 140B (Chinchilla) | 5,9 × 10^21 | ~4.100 | ~22 dias | ~2,7 dias | — |
| 7B | 2T | 8,4 × 10^22 | ~59.000 | ~10 meses | ~38 dias | ~5 dias |
| 70B | 1,4T (Chinchilla) | 5,9 × 10^23 | ~413.000 | inviável | ~9 meses | ~34 dias |

A leitura prática: um modelo pequeno e especializado (1B a 7B, até algumas centenas de bilhões de tokens) cabe em um único servidor de 8 GPUs ou em poucos nós. Acima disso, o projeto vira cluster. Com GPUs Blackwell, o tempo cai para cerca de 44% dos valores da tabela, se o MFU se mantiver, o que precisa ser validado com o framework usado.

Para quem quer validar o pipeline de dados e o código antes de comprar o cluster, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma ou duas GPUs de 96 GB permite treinar modelos de dezenas a centenas de milhões de parâmetros e medir tokens por segundo reais.

## A fórmula bate com a realidade?

Compare a estimativa (H100, 40% de MFU) com as GPU-horas que a Meta publicou para o Llama 3.1, treinado com mais de 15 trilhões de tokens:

| Modelo | Estimativa pela fórmula | GPU-horas reportadas | Relação |
|---|---|---|---|
| 8B | ~0,51 milhão | 1,46 milhão | ~2,9× |
| 70B | ~4,4 milhões | 7,0 milhões | ~1,6× |
| 405B | ~26,6 milhões | 30,84 milhões | ~1,2× |

Modelos menores tendem a ter MFU mais baixo, e o número reportado inclui o processo completo, não só o forward e backward ideais. Já o TinyLlama confirma a conta pelo lado da vazão: 3 trilhões de tokens ÷ (24 mil tokens/s × 16 GPUs) dá cerca de 90 dias, exatamente o prazo informado pelos autores.

**Regra de planejamento:** multiplique a estimativa por 1,5 a 3, conforme o tamanho do modelo e a maturidade da equipe com o framework de treino.

## Por que falhas de hardware entram na conta?

Em 54 dias de pré-treino do Llama 3, a Meta registrou 419 interrupções inesperadas, cerca de 78% atribuídas a problemas de hardware confirmados ou suspeitos, com GPUs respondendo por 58,7% delas. Mesmo assim, o tempo efetivo de treino ficou acima de 90%, graças a checkpoints frequentes e automação de reinício.

Em escala menor vale o mesmo raciocínio. Três medidas reduzem a perda:

- **Burn-in antes de colocar em produção**, para eliminar GPUs e memórias com defeito de fábrica; veja o [teste de aceitação com burn-in de GPU](https://blog.tyar.com.br/teste-de-aceitacao-servidor-de-ia-burn-in-gpu/).
- **Checkpoints frequentes em storage rápido.** Um checkpoint inclui pesos e estados do otimizador, várias vezes o tamanho do modelo final; para 7B, são dezenas de gigabytes a cada gravação. O [dimensionamento de storage para IA](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/) mostra como calcular a banda necessária.
- **Agendador com reinício automático**, como Slurm, para retomar o job sem intervenção.

## Quando a rede passa a ser o gargalo?

Dentro de um servidor HGX, as GPUs conversam por NVLink. A partir de dois nós, cada passo de treino sincroniza gradientes pela rede, e uma rede subdimensionada derruba o MFU. Por isso, servidores de treino costumam ter uma NIC de alta velocidade dedicada por GPU, em InfiniBand ou Ethernet com RoCE; a comparação está em [InfiniBand ou Ethernet para cluster HPC e IA](https://blog.tyar.com.br/infiniband-ou-ethernet-para-cluster-hpc-e-ia/).

## Treinar do zero ou partir de um modelo aberto?

Pré-treinar faz sentido em três situações: pesquisa acadêmica sobre o próprio processo de treino, modelos pequenos muito especializados (domínio, idioma ou formato de dado próprio) e casos em que a organização precisa controlar 100% dos dados de treino. Fora disso, ajustar um modelo aberto custa uma fração: o [servidor para fine-tuning de LLM](https://blog.tyar.com.br/servidor-para-fine-tuning-de-llm-gpu-vram-e-ram/) é um projeto de um nó, enquanto o pré-treino de um 7B com trilhões de tokens já pede dezenas de GPUs por mais de um mês.

Para um treino pontual, alugar GPU pode compensar; para uso contínuo, veja [GPU na nuvem ou servidor próprio para IA: TCO](https://blog.tyar.com.br/gpu-na-nuvem-ou-servidor-proprio-para-ia-tco/).

## Erros comuns ao dimensionar um treino

- **Usar o pico com esparsidade.** Dobra o desempenho esperado e corta o prazo estimado pela metade.
- **Assumir MFU de 60% ou mais em cluster.** Mesmo a Meta, com 16 mil H100, ficou entre 38% e 43%.
- **Comprar GPUs sem prever a rede.** Vários nós ligados por 25G ou 100G derrubam a utilização.
- **Ignorar o storage de checkpoint.** Gravações lentas param todas as GPUs enquanto salvam.
- **Não contar energia.** Cada H100 ou H200 SXM chega a 700 W; um servidor de 8 GPUs exige planejamento de kW por rack.

## Como a Tyar pode ajudar

A Tyar projeta servidores com GPU e clusters para treino de IA a partir do tamanho do modelo, do volume de tokens e do prazo desejado, incluindo rede, storage e energia, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos.

Conheça as soluções de [Cluster](https://tyar.com.br/produtos/cluster) e de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) da Tyar.

---

**Fontes:**

- [Meta – The Llama 3 Herd of Models (arXiv 2407.21783)](https://ar5iv.labs.arxiv.org/html/2407.21783)
- [Hugging Face – Llama 3.1: 405B, 70B & 8B](https://huggingface.co/blog/llama31)
- [Hoffmann et al. – Training Compute-Optimal Large Language Models (Chinchilla)](https://arxiv.org/abs/2203.15556)
- [TinyLlama: An Open-Source Small Language Model (arXiv 2401.02385)](https://arxiv.org/html/2401.02385v2)
- [TinyLlama – repositório no GitHub](https://github.com/jzhang38/TinyLlama)
- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100.html)
- [NVIDIA H200](https://www.nvidia.com/en-us/data-center/h200/)
- [NVIDIA HGX Platform (B200 e B300)](https://www.nvidia.com/en-us/data-center/hgx/)
