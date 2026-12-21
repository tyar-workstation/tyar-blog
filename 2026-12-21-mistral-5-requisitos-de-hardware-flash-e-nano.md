---
title: "Mistral 5 requisitos de hardware: Flash e Nano"
slug: "mistral-5-requisitos-de-hardware-flash-e-nano"
description: "Requisitos de hardware do Mistral 5 Flash e Nano: GPUs, VRAM, tamanho dos pesos MXFP4, contexto de 1M tokens e o que a licença exige da empresa on-premise."
date: "2026-12-21"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["Mistral 5", "Mistral 5 Flash", "Mistral 5 Nano", "MXFP4", "LLM on-premise", "requisitos de hardware", "H200"]
focus_keyword: "mistral 5 requisitos de hardware"
link_terms: ["Mistral 5", "Mistral 5 Nano", "Mistral 5 Flash"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quantas GPUs são necessárias para rodar o Mistral 5 Nano?"
    a: "Uma. O README oficial lista uma H100 ou uma H200 (e uma GPU Blackwell em paralelismo TP=1). Os pesos em MXFP4 ocupam cerca de 63 GB, então em placas de 80 GB é preciso reduzir o contexto máximo."
  - q: "Quantas GPUs são necessárias para rodar o Mistral 5 Flash?"
    a: "A configuração publicada é 8x H100, 4x H200 ou 2x B200/B300. O checkpoint tem cerca de 258 GB; a documentação recomenda 4 GPUs Blackwell para ter folga de KV cache."
  - q: "O Mistral 5 é gratuito para uso comercial?"
    a: "Depende. A licença Mistral 5 Ecosystem Open-Weight (MIT modificada) exige acordo comercial com a Mistral para empresas com receita anual acima de US$ 1 bilhão e para quem oferece o modelo como serviço (MaaS). Abaixo disso, o uso interno é permitido."
  - q: "Dá para rodar o Mistral 5 Nano em uma RTX PRO 6000?"
    a: "Os 96 GB comportam os pesos, mas a placa não está na lista oficial da versão preview. Há relatos de quantizações da comunidade rodando em máquinas de 96 a 128 GB, sem suporte oficial ainda."
---

# Mistral 5 requisitos de hardware: Flash e Nano

O Mistral 5 Nano (95,2 bilhões de parâmetros, 6,7 bilhões ativos) roda em uma única GPU de data center de 80 GB ou mais, como H100 ou H200. O Mistral 5 Flash (422,1 bilhões, 24,1 bilhões ativos) precisa de 8x H100, 4x H200 ou 2 a 4 GPUs Blackwell (B200/B300). Antes de comprar, confira a licença: empresas com receita anual acima de US$ 1 bilhão precisam de acordo comercial com a Mistral.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Lançamento:** pesos "preview" publicados em 17/12/2026, com contexto de **1 milhão de tokens** e entrada de texto e imagem.
- **Nano:** ~63 GB de pesos em MXFP4; 1x H100, 1x H200 ou 1x GPU Blackwell.
- **Flash:** ~258 GB de pesos em MXFP4; 8x H100, 4x H200 ou 2x B200/B300 (4 recomendadas em Blackwell).
- **Software:** o caminho oficial é um fork do vLLM mantido pela Mistral; versões GGUF (llama.cpp/Ollama) por enquanto são só da comunidade.
- **Licença:** MIT modificada, com acordo obrigatório acima de US$ 1 bi de receita anual ou para quem vende o modelo como serviço.

## O que é o Mistral 5?

O Mistral 5 é a nova família de modelos de pesos abertos da Mistral AI, pré-treinada em parceria com a NVIDIA (Nemotron Coalition) e pós-treinada pela Mistral. Saíram dois modelos em versão preview: **Flash** e **Nano**. Os dois são Mixture-of-Experts (MoE) com 512 especialistas roteados, 10 ativos por token mais 1 especialista compartilhado, atenção híbrida linear e previsão de múltiplos tokens (3 tokens), usada para decodificação especulativa.

Na prática, isso significa que o modelo carrega muitos parâmetros na memória, mas calcula com poucos a cada token. É o mesmo padrão de outros modelos recentes que já analisamos em [requisitos de hardware do gpt-oss, Qwen3 e DeepSeek](https://blog.tyar.com.br/gpt-oss-qwen3-deepseek-requisitos-de-hardware/): **a VRAM é dimensionada pelo total de parâmetros, e a velocidade pelo número de ativos.**

Segundo o Artificial Analysis Intelligence Index, o Flash marca 40 pontos e o Nano 36, ambos acima do Mistral Large 4 (26). Em um teste interno da Mistral com 200 pull requests reais, o Flash acertou 77%, contra 60% do Large 4.

## Quais são os requisitos de hardware do Mistral 5?

| Item | Mistral 5 Nano | Mistral 5 Flash |
|---|---|---|
| Parâmetros totais | 95,2 bi | 422,1 bi |
| Parâmetros ativos por token | 6,7 bi | 24,1 bi |
| Formato dos pesos | MXFP4 | MXFP4 |
| Tamanho do checkpoint | ~63,3 GB | ~258,3 GB |
| Contexto máximo | 1M tokens | 1M tokens |
| GPUs Hopper (oficial) | 1x H100 ou 1x H200 | 8x H100 (TP=8) ou 4x H200 (TP=4) |
| GPUs Blackwell (oficial) | 1x (TP=1) | 2 mínimo, 4 recomendadas (TP=4) |
| Velocidade medida (AA, modo max) | 372 tokens/s | 259 tokens/s |

Fontes: model cards citados por MarkTechPost, Digital Applied e VentureBeat (veja a lista ao final).

### Por que o Nano cabe em uma GPU só?

Porque a Mistral já publicou os pesos em **MXFP4**, um formato de 4 bits. Sem quantização adicional, 95 bilhões de parâmetros viram cerca de 63 GB. Uma H100 de 80 GB comporta os pesos e sobram poucos GB para KV cache, ativações e o runtime; por isso a própria documentação orienta reduzir o contexto máximo em placas de 80 GB. Na H200, com 141 GB de HBM3e, sobra espaço para contexto longo e mais usuários simultâneos.

Se quiser entender a conta por trás disso, veja nosso artigo sobre [quantização FP8 e INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

### E o contexto de 1 milhão de tokens?

O peso não é o único consumidor de memória. Cada requisição com contexto longo guarda o KV cache na GPU. Pelos números do README citados pela Digital Applied, **uma GB300 comporta cerca de 27 requisições do Nano com contexto cheio de 1M tokens**, e **quatro GB300 comportam cerca de 19 requisições do Flash** nessa condição. Em H100, o número cai muito. Se o seu caso de uso não precisa de 1M de contexto (a maioria dos chatbots internos não precisa), limitar o `--max-model-len` é a forma mais barata de ganhar concorrência. Detalhamos isso em [KV cache e contexto longo na memória da GPU](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).

## Como dimensionar um servidor para o Mistral 5

Três cenários típicos de empresa:

**1. Piloto ou departamento (até algumas dezenas de usuários): Nano em 1 GPU.**
Um servidor com uma H200 roda o Nano com folga para contexto de dezenas de milhares de tokens. Uma H100 de 80 GB também atende, com contexto reduzido. É o ponto de partida para copiloto de código, análise de documentos e chatbot interno.

**2. Produção com vários times: Nano em 2 a 4 GPUs com réplicas.**
Em vez de dividir um modelo pequeno entre GPUs, é mais eficiente subir **uma réplica do Nano por GPU** e balancear as requisições. Isso aumenta usuários simultâneos e dá redundância se uma placa falhar.

**3. Qualidade máxima: Flash em 4x H200 ou 4x B200/B300.**
O Flash exige servidor multi-GPU com interconexão rápida, porque o modelo é fatiado com paralelismo de tensor (TP=4 ou TP=8). Nesse porte, plataformas HGX com NVLink fazem diferença; veja [GPU PCIe ou SXM para servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/) e a comparação [H200, B200 ou B300](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/). Conte também com energia e refrigeração de servidor de 8 GPUs.

E para quem quer testar em uma estação de trabalho? A documentação oficial não lista GPUs de workstation. A VentureBeat relata quantizações da comunidade rodando em máquinas com 96 a 128 GB de memória, mas sem suporte oficial nesta fase preview. Para desenvolvimento e testes com modelos menores, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 96 GB resolve; para servir o Mistral 5 em produção, o caminho é servidor com GPU de data center.

## Qual software usar para rodar o Mistral 5?

O caminho recomendado pela Mistral é um **fork do vLLM** (repositório Mistral5-NemoChonk-Preview), que expõe uma API compatível com OpenAI. O comando base é `vllm serve` com `--max-model-len 1048576` e os parsers de raciocínio e de chamada de ferramentas da Mistral. Parâmetros de amostragem recomendados: temperature 1.0, top_p 1.0, min_p 0.005. O modelo aceita três níveis de esforço de raciocínio (low, high e max) por requisição.

Pontos de atenção na versão preview:

- Em GPUs Blackwell (SM100), a MarkTechPost informa que é preciso compilar a partir do código-fonte para usar os kernels FlashMLA.
- SGLang, TensorRT-LLM, llama.cpp e Ollama não aparecem na documentação oficial; GGUF existe só da comunidade.
- Como o modelo é preview, espere atualizações de pesos e do motor de inferência. Valide antes de colocar em produção.

Se você ainda está escolhendo o motor de inferência para o ambiente, nosso comparativo [vLLM, SGLang ou TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/) ajuda.

## A licença do Mistral 5 permite uso na minha empresa?

Este é o ponto que mais muda em relação a modelos anteriores com licença Apache 2.0. Os pesos usam a **Mistral 5 Ecosystem Open-Weight License**, uma MIT modificada. Pelos model cards e pela leitura da Digital Applied e da InfoWorld:

| Situação | Precisa de acordo com a Mistral? |
|---|---|
| Empresa com receita anual (com afiliadas) até US$ 1 bi, uso interno | Não |
| Empresa com receita anual acima de US$ 1 bi, mesmo uso interno on-premise | Sim |
| Vender acesso ao modelo como serviço (MaaS), de qualquer porte | Sim |
| Testes e benchmarks internos temporários | Não |
| Produto final em que o modelo é uma funcionalidade embutida | Não (exceção prevista) |

Um analista ouvido pela InfoWorld aponta que termos como "receita", "afiliada" e "obra derivada" não estão definidos com precisão. Grupos econômicos grandes devem passar a licença pelo jurídico antes do projeto. Para dados sensíveis, lembre que rodar on-premise continua sendo a forma de manter os dados sob seu controle; veja [LLM on-premise e LGPD](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

## Erros comuns ao planejar o Mistral 5 on-premise

- **Dimensionar só pelos pesos.** Os 63 GB do Nano cabem em 80 GB, mas o contexto de 1M tokens não. Defina o contexto máximo real do caso de uso antes de escolher a GPU.
- **Usar parâmetros ativos para calcular VRAM.** 6,7 bi ativos definem velocidade, não memória. Todos os 95,2 bi precisam estar carregados.
- **Assumir que funciona em qualquer GPU.** A preview é oficialmente suportada em Hopper e Blackwell de data center. Placas de workstation e consumo dependem da comunidade.
- **Ignorar a licença.** Uma subsidiária pequena de um grupo grande pode cair na regra de US$ 1 bi por causa das afiliadas.
- **Tratar preview como versão final.** Planeje uma janela de validação e mantenha outro modelo como alternativa.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores com GPU para IA on-premise, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. Podemos dimensionar desde um servidor com uma GPU para rodar o Mistral 5 Nano até plataformas multi-GPU para o Flash, já com driver, CUDA e motor de inferência configurados. Conheça nossas soluções de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e a linha de [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [MarkTechPost: Mistral AI Releases Mistral 5 Flash and Nano Open-Weight MoE Models](https://www.marktechpost.com/2026/12/18/mistral-5-flash-nano-open-weight-moe/)
- [Digital Applied: Mistral 5 Flash and Nano, open weights and hardware](https://www.digitalapplied.com/blog/mistral-5-flash-nano-open-weights-hardware)
- [VentureBeat: Mistral 5 surprises with Nano and Flash models](https://venturebeat.com/ai/mistral-5-surprises-with-nano-and-flash-models-that-outperform-its-prior-flagship-at-1-11-to-2-5-the-size-and-nano-runs-on-a-single-gpu)
- [InfoWorld: Mistral 5 open-weight models put a $1B revenue gate on enterprise use](https://www.infoworld.com/article/4263203/mistral-5-open-weight-models-put-a-1b-revenue-gate-on-enterprise-use.html)
- [gHacks: Mistral 5 Nano and Flash, specs, prices, license](https://www.ghacks.net/2026/12/19/mistral-5-nano-and-flash-open-weight/)
- [NVIDIA H200 Tensor Core GPU](https://www.nvidia.com/en-us/data-center/h200/)
