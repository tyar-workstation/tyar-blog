---
title: "NPU ou GPU para IA: o que um PC com NPU realmente roda"
slug: "npu-ou-gpu-para-ia-o-que-um-pc-com-npu-roda"
description: "NPU ou GPU para IA local? Compare TOPS, memória e banda, veja o que um PC Copilot+ roda de fato e quando a empresa precisa de workstation com GPU."
date: "2026-12-10"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["NPU", "AI PC", "Copilot+ PC", "TOPS", "Ryzen AI Max", "RTX PRO 6000", "IA local"]
focus_keyword: "npu ou gpu para ia"
link_terms: ["NPU", "AI PC", "PC com NPU", "Copilot+ PC"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/workstations"
faq:
  - q: "Um notebook com NPU consegue rodar um LLM como o Llama ou o Qwen?"
    a: "Só modelos pequenos e com software específico. O Intel OpenVINO 2026 lista no NPU modelos de até 8 bilhões de parâmetros em INT4, como o Qwen3-8B. Ferramentas populares como Ollama e llama.cpp não usam o NPU e rodam esses modelos na GPU ou na CPU."
  - q: "Quantos TOPS são necessários para um PC ser Copilot+?"
    a: "A Microsoft exige um NPU com mais de 40 TOPS. Intel Core Ultra 200V (até 48 TOPS no NPU), AMD Ryzen AI 300 (50 TOPS) e Qualcomm Snapdragon X atendem esse requisito."
  - q: "TOPS de NPU e TOPS de GPU podem ser comparados diretamente?"
    a: "Só como ordem de grandeza. Fabricantes medem em precisões diferentes; a NVIDIA informa 4.000 AI TOPS na RTX PRO 6000 em FP4 com esparsidade. Para LLM, a quantidade de memória e a banda de memória pesam mais que o TOPS."
  - q: "Quando a empresa precisa de GPU em vez de NPU?"
    a: "Quando vai rodar LLMs acima de 8B, gerar imagens, treinar ou fazer fine-tuning, atender vários usuários ou usar Ollama, vLLM, PyTorch e similares. Nesses casos, uma workstation ou servidor com GPU dedicada é o caminho."
---

# NPU ou GPU para IA: o que um PC com NPU realmente roda

Para IA local na empresa, a GPU ainda é o processador que roda LLMs, geração de imagens e treinamento; o NPU dos chamados AI PCs serve para recursos leves e contínuos, como efeitos de vídeo, legendas e assistentes do Windows, com baixo consumo de bateria. Um NPU de 40 a 50 TOPS roda, no máximo, modelos de linguagem pequenos (até cerca de 8 bilhões de parâmetros em INT4) e com software específico. Se o objetivo é rodar modelos maiores, atender vários usuários ou treinar, a decisão é GPU dedicada.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Copilot+ PC exige NPU com mais de 40 TOPS; os chips atuais de Intel, AMD e Qualcomm ficam entre 40 e 50 TOPS no NPU.
- Uma GPU de workstation como a RTX PRO 6000 Blackwell informa 4.000 AI TOPS (FP4 com esparsidade), 96 GB de memória e 1.792 GB/s de banda.
- Ollama, LM Studio e llama.cpp não usam NPU de Intel ou AMD; rodam na GPU ou, mais devagar, na CPU.
- Para LLM, o que limita é a memória (o modelo inteiro precisa caber) e a banda de memória, não o TOPS.
- NPU é bom para IA embarcada no notebook do usuário; GPU é o recurso para desenvolvimento, inferência compartilhada e treinamento.

## O que é um NPU e para que ele foi criado?

O NPU (Neural Processing Unit) é um acelerador de baixo consumo integrado ao processador do notebook ou desktop. Ele foi pensado para executar inferências pequenas e constantes sem gastar bateria: desfoque de fundo em videochamada, legenda ao vivo, busca semântica em arquivos locais e os recursos do Windows nos Copilot+ PCs.

A Microsoft define o Copilot+ PC por um NPU capaz de mais de 40 trilhões de operações por segundo (TOPS). Os chips que atendem a esse requisito:

| Plataforma | NPU | Outras informações |
|---|---|---|
| Intel Core Ultra 200V (Lunar Lake) | Até 48 TOPS (40 TOPS no Core Ultra 226V) | GPU Xe2 integrada soma mais 67 TOPS; até 32 GB de memória no encapsulamento, sem upgrade |
| AMD Ryzen AI 300 | 50 TOPS | Ryzen 200 (16 TOPS no NPU) não é certificado Copilot+ |
| AMD Ryzen AI Max+ 395 | 50 TOPS | Até 126 TOPS somando CPU, GPU e NPU; até 128 GB LPDDR5X compartilhados |
| Qualcomm Snapdragon X | Acima de 40 TOPS | Único NPU com back-end no AnythingLLM |

Para referência histórica, os primeiros NPUs da AMD, em 2023, entregavam cerca de 10 TOPS, segundo o IEEE Spectrum.

## NPU ou GPU: qual a diferença real para IA?

A comparação de TOPS mostra a distância, mas não conta a história inteira:

| Critério | NPU de AI PC | GPU de workstation (RTX PRO 6000 Blackwell) |
|---|---|---|
| Desempenho de IA informado | 40 a 50 TOPS | 4.000 AI TOPS (FP4 com esparsidade) |
| Memória | Compartilhada com o sistema (16 a 32 GB típicos; até 128 GB no Ryzen AI Max) | 96 GB GDDR7 com ECC dedicados |
| Banda de memória | Até 256 GB/s no Ryzen AI Max (compartilhada) | 1.792 GB/s |
| Consumo | Poucos watts | Até 600 W |
| Suporte em Ollama, llama.cpp, vLLM, PyTorch | Não (Intel/AMD) | Sim |
| Uso ideal | Recursos de IA do sistema e apps otimizados | LLM, imagens, fine-tuning, ciência de dados |

Dois cuidados ao ler TOPS. Primeiro, cada fabricante mede em uma precisão: o número da NVIDIA é FP4 com esparsidade, e fabricantes de NPU usam suas próprias bases de medição. Segundo, para LLM o gargalo raramente é o cálculo. O IEEE Spectrum lembra que o modelo inteiro precisa estar carregado na memória, e um notebook comum com 16 GB de RAM roda pouquíssimos modelos úteis.

## O que um PC com NPU consegue rodar hoje?

Na prática, menos do que o marketing sugere. Em análise publicada em novembro de 2025 com o título "The great NPU failure", a PCWorld concluiu que a IA local evoluiu, mas "não tem nada a ver com NPUs": LM Studio roda em GPU com modo de CPU mais lento e não usa NPU; Ollama e llama.cpp não têm suporte a NPU. A exceção citada é o AnythingLLM, com back-end para o NPU Hexagon dos Snapdragon X.

Do lado da Intel, o OpenVINO 2026 abriu caminho para LLMs no NPU dos Core Ultra, mas com uma lista restrita. Modelos marcados como compatíveis com NPU incluem Qwen3-1.7B, Qwen3-4B e Qwen3-8B em INT4 e o Qwen3-Embedding-0.6B. Ficam de fora, no NPU, modelos como GPT-OSS-20B, Qwen3-30B-A3B e Llama3-8B-Instruct.

Resumindo o que funciona no NPU:

- **Funciona bem:** efeitos de câmera e áudio, transcrição e legenda, recursos do Windows Copilot+, modelos de embeddings pequenos.
- **Funciona com ressalvas:** LLMs de 1B a 8B em INT4 via OpenVINO ou apps específicos, para um usuário, com contexto curto.
- **Não é para NPU:** modelos de 20B+, geração de imagens em produção, fine-tuning, atendimento a vários usuários.

Quando o notebook tem GPU integrada forte e muita memória unificada, quem trabalha é a GPU, não o NPU. Nos testes divulgados pela AMD com o Ryzen AI Max+ 395 contra um Core Ultra 7 258V, o ganho de até 2,2x em tokens por segundo e de até 12,2x no tempo até o primeiro token foi atribuído à GPU integrada, e a AMD não apresentou resultados de NPU.

## Por que a banda de memória decide a velocidade do LLM?

Na geração de texto, cada token novo exige ler praticamente todos os pesos do modelo. Uma estimativa de teto teórico é dividir a banda de memória pelo tamanho do modelo carregado. Para um modelo de cerca de 5 GB (um 8B em INT4, aproximadamente):

| Hardware | Banda | Teto teórico aproximado |
|---|---|---|
| Ryzen AI Max+ 395 (memória compartilhada) | 256 GB/s | ~50 tokens/s |
| RTX PRO 6000 Blackwell | 1.792 GB/s | ~350 tokens/s |

São tetos, não medições: o resultado real fica abaixo e depende do software, do contexto e da quantização. Mas a proporção explica por que modelos maiores ficam lentos em memória de notebook. O efeito da precisão no tamanho do modelo está em [quantização de LLM: FP8, INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/), e a alternativa de rodar sem acelerador em [LLM em CPU sem GPU: quando vale a pena](https://blog.tyar.com.br/llm-em-cpu-sem-gpu-quando-vale-a-pena/).

## Como escolher: exemplos de dimensionamento

| Perfil | O que faz com IA | Recomendação |
|---|---|---|
| Usuário de escritório | Copilot, resumo de reunião, legenda, busca em arquivos | Notebook Copilot+ com NPU de 40+ TOPS e 16 a 32 GB de RAM |
| Analista que testa modelos pequenos | LLM de até 8B para uso pessoal, protótipos | AI PC com bastante memória unificada ou desktop com GPU de 16 a 24 GB |
| Cientista de dados / desenvolvedor de IA | PyTorch, fine-tuning leve, modelos de 30B a 70B quantizados | Workstation com GPU profissional de 48 a 96 GB |
| Equipe que compartilha um LLM | Chatbot interno, RAG, copiloto de código para vários usuários | Servidor com GPU e software de serviço como vLLM |

Para o perfil de desenvolvimento, a configuração detalhada está em [workstation para ciência de dados: como configurar](https://blog.tyar.com.br/workstation-para-ciencia-de-dados-como-configurar/). Quem quer um meio-termo compacto com muita memória unificada pode avaliar o [NVIDIA DGX Spark para empresas](https://blog.tyar.com.br/nvidia-dgx-spark-vale-a-pena-para-empresas/). E, quando a carga precisa sair do notebook mas ficar perto da operação, vale ler sobre [edge AI e hardware para inferência local](https://blog.tyar.com.br/edge-ai-hardware-para-inferencia-local/).

Se a equipe já sabe quais modelos vai rodar e com quantos usuários, a Tyar dimensiona uma [workstation para IA sob medida](https://workstations.tyar.com.br/) a partir da VRAM necessária, da banda de memória e do software de inferência.

## Erros comuns

- **Comprar AI PC esperando rodar o ChatGPT local.** O NPU atende recursos leves; LLMs úteis para a equipe pedem GPU e memória.
- **Comparar TOPS de fabricantes diferentes.** Precisão, esparsidade e método de medição mudam o número.
- **Ignorar a memória.** 16 GB de RAM compartilhada entre sistema, apps e modelo limitam o que cabe, por mais TOPS que o NPU tenha.
- **Não verificar o software.** Antes de comprar, confirme se a ferramenta que a equipe usa (Ollama, LM Studio, PyTorch) aproveita o NPU daquele fabricante.
- **Distribuir notebooks potentes em vez de centralizar.** Para vários usuários, um servidor ou workstation com GPU compartilhada costuma ser mais eficiente e mais fácil de governar.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a workstations e servidores com GPU para IA, partindo do uso real: modelos, tamanho da equipe, privacidade dos dados e orçamento. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas e consultoria desde o primeiro contato.

Conheça as [workstations da Tyar](https://tyar.com.br/produtos/workstations) e as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial).

---

**Fontes:**

- [Microsoft – Copilot+ PCs](https://www.microsoft.com/en-gb/windows/copilot-plus-pcs?r=1)
- [PCWorld – The great NPU failure: two years later, local AI is still all about GPUs](https://www.pcworld.com/article/2965927/the-great-npu-failure-two-years-later-local-ai-is-still-all-about-gpus.html)
- [IEEE Spectrum – Your Laptop Isn't Ready for LLMs. That's About to Change](https://spectrum.ieee.org/ai-models-locally)
- [Engadget – Intel's Core Ultra 200V chips aim for AI PC dominance](https://www.engadget.com/computing/laptops/intels-core-ultra-200v-chips-aim-for-ai-pc-dominance-160029852.html)
- [Tom's Hardware – AMD launches Ryzen AI 300 and 200 series chips for laptops](https://www.tomshardware.com/uk/pc-components/cpus/amd-launches-ryzen-ai-300-and-200-series-chips-for-laptops)
- [Tom's Hardware – AMD's Strix Halo Ryzen AI Max debuts](https://www.tomshardware.com/pc-components/cpus/amds-beastly-strix-halo-ryzen-ai-max-debuts-with-radical-new-memory-tech-to-feed-rdna-3-5-graphics-and-zen-5-cpu-cores)
- [Tom's Hardware – AMD boasts its Ryzen AI Max+ 395 is up to 12.2x faster than Lunar Lake in AI workloads](https://www.tomshardware.com/pc-components/cpus/amd-boasts-its-ryzen-ai-max-395-is-up-to-12-2x-faster-than-lunar-lake-in-ai-workloads)
- [AMD – Ryzen AI Max+ 395](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html)
- [NVIDIA – RTX PRO 6000 Blackwell Workstation Edition](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/)
- [DEV Community – Intel OpenVINO 2026.0: Run LLMs on NPU](https://dev.to/jangwook_kim_e31e7291ad98/intel-openvino-20260-run-llms-on-npu-for-free-2mae)
