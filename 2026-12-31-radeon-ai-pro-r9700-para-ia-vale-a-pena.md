---
title: "Radeon AI PRO R9700 para IA: vale a pena na empresa?"
slug: "radeon-ai-pro-r9700-para-ia-vale-a-pena"
description: "Radeon AI PRO R9700 para IA: 32 GB, 640 GB/s, ROCm e vLLM. Veja desempenho real em LLM, comparação com NVIDIA e quando a GPU da AMD faz sentido."
date: "2026-12-31"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["Radeon AI PRO R9700", "AMD", "ROCm", "GPU para IA", "vLLM", "LLM on-premise", "RDNA 4"]
focus_keyword: "radeon ai pro r9700"
link_terms: ["Radeon AI PRO R9700", "R9700", "GPU AMD para IA", "ROCm"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanta memória tem a Radeon AI PRO R9700?"
    a: "32 GB de GDDR6 em barramento de 256 bits, com 640 GB/s de banda e ECC disponível apenas no Linux, segundo a ficha da AMD."
  - q: "A Radeon AI PRO R9700 roda vLLM?"
    a: "Sim. A Puget Systems testou a imagem vllm/vllm-openai-rocm em uma e em duas GPUs (tensor parallel 2) em bare metal. O llama.cpp também funciona pelo backend ROCm ou Vulkan."
  - q: "A R9700 é mais rápida que a RTX 5090 para LLM?"
    a: "Não. Na análise da ServeTheHome, a RTX 5090 foi quase quatro vezes mais rápida no pico de throughput, e de 2 a 3 vezes em um modelo MoE. A vantagem da R9700 é o custo por GB de VRAM."
  - q: "Quantas R9700 cabem em uma máquina?"
    a: "As análises citam até 4 placas em um sistema, somando 128 GB de VRAM. Cada placa tem TBP de 300 W, então a fonte e o fluxo de ar precisam ser dimensionados para isso."
  - q: "Qual a diferença entre R9700 e R9700S?"
    a: "As especificações são as mesmas; a R9700S tem refrigeração passiva e depende do fluxo de ar do gabinete, enquanto a R9700 tem cooler ativo."
---

# Radeon AI PRO R9700 para IA: vale a pena na empresa?

A Radeon AI PRO R9700 vale a pena quando o objetivo é ter 32 GB de VRAM por placa com o menor custo possível, para rodar LLMs de até cerca de 30 bilhões de parâmetros quantizados em inferência local com poucos usuários. Ela não compete em desempenho com as GPUs NVIDIA da mesma faixa de memória: nos testes publicados, fica bem atrás em tokens por segundo e exige mais cuidado com software (ROCm). É uma escolha de orçamento, não de performance.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Ficha técnica:** 32 GB GDDR6, 640 GB/s, 64 CUs RDNA 4, 128 aceleradores de IA, 300 W de TBP, PCIe 5.0 x16, dois slots.
- **Software:** roda vLLM (imagem ROCm) e llama.cpp; tensor parallel com 2 GPUs funciona em bare metal.
- **Desempenho:** a ServeTheHome mediu a RTX 5090 quase 4 vezes mais rápida no pico; a R9700 é limitada pela banda de memória.
- **Preço de referência:** MSRP de US$ 1.299 segundo a Puget Systems; cerca de US$ 1.700 no varejo dos EUA em outubro de 2026, segundo a ServeTheHome.
- **Indicação:** laboratório, prova de conceito, chatbot interno pequeno e equipes que já trabalham com ROCm.

## O que é a Radeon AI PRO R9700?

É a placa de workstation da AMD para IA baseada na arquitetura RDNA 4, a mesma da linha de consumo Radeon RX 9000, com o dobro de memória. Foi anunciada na Computex 2025 com lançamento previsto para julho de 2025. A AMD também tem a variante R9700S, com as mesmas especificações e refrigeração passiva, pensada para gabinetes com fluxo de ar forçado.

### Especificações principais

| Item | Radeon AI PRO R9700 |
|---|---|
| Memória | 32 GB GDDR6, 256 bits |
| Banda de memória | 640 GB/s |
| Infinity Cache | 64 MB |
| ECC | Sim (somente Linux) |
| Compute units / aceleradores de IA | 64 / 128 |
| FP16 matricial (denso) | 191 TFLOPS |
| FP8 matricial (denso) | 383 TFLOPS |
| INT4 matricial (denso / esparso) | 766 / 1.531 TOPS |
| Potência (TBP) | 300 W, conector 12V-2x6 |
| Fonte mínima recomendada | 750 W |
| Interface | PCIe 5.0 x16, dois slots |
| Refrigeração | Ativa (R9700) ou passiva (R9700S) |

Repare que a AMD não lista FP4 entre os formatos suportados. Os números de 1.531 TOPS que aparecem em material de divulgação são os valores com esparsidade estruturada; o valor denso é metade.

## Como a R9700 se sai rodando LLM?

O fator que mais pesa em inferência de LLM é a banda de memória, porque cada token gerado exige ler os pesos do modelo. Por isso a própria Puget Systems resume que a geração de tokens com um usuário "é limitada pela banda de memória no RDNA 4". Explicamos esse efeito em detalhe no artigo sobre [banda de memória da GPU para LLM (HBM ou GDDR7)](https://blog.tyar.com.br/banda-de-memoria-gpu-para-llm-hbm-ou-gddr7/).

### Uma GPU, modelos pequenos (vLLM, FP16)

Testes da Puget Systems com vLLM em FP16, tokens de saída por segundo:

| Modelo | 1 usuário | 8 usuários |
|---|---|---|
| Qwen2.5 3B | 53,3 | 251 |
| Llama 3.1 8B | 29,1 | 153 |
| DeepSeek-R1-Distill-Llama-8B | 34,5 | 174 |
| Qwen3 8B (com raciocínio) | 27,7 | 157 |

### Duas GPUs, modelo de 27B (FP8, tensor parallel 2)

Com duas R9700 (64 GB no total) rodando o Qwen3.6-27B, a Puget mediu:

| Configuração | 1 usuário | 4 usuários | 8 usuários |
|---|---|---|---|
| vLLM padrão FP8, TP=2 | 15,9 | 69,3 | 156,2 |
| vLLM otimizado FP8, TP=2 | 32,0 | 110,6 | 198,8 |
| vLLM otimizado + MTP, TP=2 | 62,8 | 186,3 | 320,2 |
| llama.cpp Q4_K_M, divisão por camadas | 23,4 | 55,7 | 56,0 |

Dois pontos chamam atenção. Primeiro, a diferença entre o vLLM padrão e o otimizado chega a 2 vezes com um usuário: na AMD, o ajuste de software pesa mais do que no ecossistema CUDA. Segundo, a predição de múltiplos tokens (MTP), uma forma de [decodificação especulativa](https://blog.tyar.com.br/decodificacao-especulativa-llm-acelerar-inferencia/), praticamente dobrou o resultado.

A ServeTheHome, testando modelos quantizados em 4 bits, encontrou de 20 a 30 tokens/s por usuário em um modelo denso de 27B e pelo menos 75 tokens/s em um modelo MoE de 35B com 3B ativos (Qwen3.6-35B-A3B). Para essa placa, a análise considera 4 usuários simultâneos o ponto de equilíbrio entre throughput e tempo até o primeiro token.

## R9700 × NVIDIA × Intel: como comparar?

| GPU | Memória | Banda | Potência | Observação |
|---|---|---|---|---|
| AMD Radeon AI PRO R9700 | 32 GB GDDR6 | 640 GB/s | 300 W | Sem FP4; ROCm |
| NVIDIA RTX PRO 4500 Blackwell | 32 GB GDDR7 ECC | 896 GB/s | 200 W | Suporte a FP4; CUDA |

A RTX 5090, placa de consumo também com 32 GB, foi quase 4 vezes mais rápida que a R9700 no pico de throughput nos testes da ServeTheHome, mas custa várias vezes mais. Com a mesma capacidade de memória, a RTX PRO 4500 Blackwell tem 40% mais banda e consome 100 W a menos por placa, além de suporte a FP4 e ao ecossistema CUDA. Comparamos as opções da NVIDIA nessa faixa no artigo [RTX PRO 4000, 4500 ou 5000 Blackwell: qual GPU para IA](https://blog.tyar.com.br/rtx-pro-4000-4500-ou-5000-blackwell-qual-gpu-para-ia/). Já a alternativa de baixo custo da Intel está em [GPU Intel para IA: Gaudi 3, Arc Pro B60 e B70](https://blog.tyar.com.br/gpu-intel-para-ia-gaudi-3-arc-pro-b60-b70/).

A ServeTheHome resume a posição da R9700: é uma "aposta de orçamento" que não alcança nem o desempenho nem a capacidade de memória das RTX PRO. Se a necessidade é escalar para data center, a conversa com a AMD é outra linha de produto, a Instinct, que analisamos em [AMD Instinct ou NVIDIA para IA](https://blog.tyar.com.br/amd-instinct-ou-nvidia-para-ia-mi355x/). Vale notar que a AMD informa que as Radeon AI PRO não são projetadas nem validadas para uso em data center.

## Exemplos de dimensionamento

- **Assistente interno com modelo de 8B, até 8 usuários:** 1× R9700 em FP16 já entrega mais de 150 tokens/s agregados nos testes da Puget. Workstation com fonte de 750 W ou mais.
- **Modelo de 27B a 32B para equipe técnica:** 2× R9700 (64 GB) em FP8 com tensor parallel. Com vLLM ajustado e MTP, a Puget passou de 300 tokens/s agregados com 8 usuários. Considere 600 W só nas GPUs.
- **Modelo MoE de ~35B com 3B ativos:** 1× R9700 em 4 bits, com bom tempo de resposta até cerca de 8 usuários, segundo a ServeTheHome.
- **Até 128 GB de VRAM em uma máquina:** 4× R9700. São 1.200 W de TBP só em GPUs; exige fonte, gabinete e circuito elétrico dimensionados, e a R9700S passiva só funciona com fluxo de ar forçado.

Na hora de fechar a configuração (CPU, RAM, fonte e refrigeração adequadas ao número de placas), uma [workstation para IA sob medida](https://workstations.tyar.com.br/) evita gargalos de PCIe e de energia que aparecem em máquinas montadas sem projeto.

## Erros comuns ao escolher a R9700

1. **Comparar TOPS esparsos com densos.** O valor de 1.531 TOPS é INT4 com esparsidade; para comparar com outra GPU, use o mesmo formato e o mesmo critério.
2. **Ignorar o tempo de ajuste de software.** Os próprios resultados da Puget mostram 2× de diferença entre vLLM padrão e otimizado. A Puget também registrou travamentos de comunicação entre GPUs (RCCL) em máquinas virtuais com passthrough: prefira bare metal.
3. **Esperar desempenho de RTX 5090 ou RTX PRO.** A vantagem é custo por GB de VRAM, não velocidade.
4. **Usar llama.cpp para muitos usuários.** No teste com duas GPUs, o llama.cpp com divisão por camadas estabilizou em 56 tokens/s a partir de 4 usuários. Para concorrência, vLLM é o caminho.
5. **Planejar FP4.** A ficha da AMD não lista FP4; se o plano depende de NVFP4, a R9700 não atende.
6. **Colocar em rack de data center.** A AMD não valida a linha Radeon AI PRO para esse uso.

## Como escolher: R9700 ou NVIDIA?

Escolha a R9700 se o orçamento por GB de VRAM é a restrição principal, se o uso é inferência com poucos usuários ou laboratório e se a equipe aceita trabalhar com ROCm e ajustar o vLLM. Prefira NVIDIA (RTX PRO 4500, 5000 ou 6000) se precisa de mais desempenho por placa, de menor consumo, de FP4, de compatibilidade ampla com ferramentas de mercado ou de suporte em servidor de data center.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega workstations e servidores para IA desde o primeiro contato, com marcas homologadas e suporte pós-venda. Com mais de 25 anos de experiência e mais de 18.700 máquinas entregues, ajudamos a decidir entre AMD e NVIDIA pelo modelo que você vai rodar, pelo número de usuários e pela infraestrutura disponível. Conheça nossas soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [Workstations](https://tyar.com.br/produtos/workstations).

---

**Fontes:**

- [AMD — Radeon AI PRO R9700 (especificações)](https://www.amd.com/en/products/graphics/workstations/radeon-ai-pro/ai-9000-series/amd-radeon-ai-pro-r9700.html)
- [AMD — Radeon AI PRO R9700S (especificações)](https://www.amd.com/en/products/graphics/workstations/radeon-ai-pro/ai-9000-series/amd-radeon-ai-pro-r9700s.html)
- [Tom's Hardware — AMD launches Radeon AI Pro R9700](https://www.tomshardware.com/pc-components/gpus/amd-launches-radeon-ai-pro-r9700-to-challenge-nvidias-ai-market-dominance)
- [Puget Systems — AMD Radeon AI PRO R9700 Dual GPU AI Inference Performance](https://www.pugetsystems.com/labs/articles/amd-radeon-ai-pro-r9700-dual-gpu-ai-inference-performance/)
- [ServeTheHome — ASRock Creator Radeon AI Pro R9700 Review](https://www.servethehome.com/asrock-creator-radeon-ai-pro-r9700-review-workstation-inference-amd-style/2/)
- [NVIDIA — RTX PRO 4500 Blackwell (especificações)](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-4500)
