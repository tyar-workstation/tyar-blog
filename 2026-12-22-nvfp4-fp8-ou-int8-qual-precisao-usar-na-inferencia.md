---
title: "NVFP4, FP8 ou INT8: qual precisão usar na inferência de IA"
slug: "nvfp4-fp8-ou-int8-qual-precisao-usar-na-inferencia"
description: "NVFP4, FP8 ou INT8 na inferência de IA: desempenho por GPU (B300, B200, H200, L40S), suporte no vLLM, perda de qualidade e qual formato escolher."
date: "2026-12-22"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["NVFP4", "FP8", "INT8", "MXFP4", "precisão numérica", "Blackwell Ultra", "Tensor Cores"]
focus_keyword: "NVFP4 vs FP8"
link_terms: ["NVFP4 vs FP8", "MXFP4", "INT8 no Blackwell", "precisão de inferência"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "NVFP4 é melhor que FP8 para inferência?"
    a: "Em GPUs Blackwell, o NVFP4 ocupa de 1,5 a 1,8 vez menos memória que o FP8 e roda em Tensor Cores com o dobro (B200) ou o triplo (B300) do desempenho denso de FP8. A perda medida pela Red Hat é de cerca de 1% em modelos de 70B ou mais, mas chega a 2% a 5% em modelos de 7B a 14B. Para modelos pequenos ou tarefas críticas, FP8 é o padrão mais seguro."
  - q: "Ainda vale usar INT8 em servidor de IA novo?"
    a: "Só em GPUs Ampere, Ada ou Hopper. No HGX B300, a NVIDIA lista 3 POPS de INT8 com esparsidade, contra 72 POPS no HGX B200, e a Red Hat informa que INT8 W8A8 não é suportado no vLLM em Blackwell. Em hardware novo, FP8 e NVFP4 substituem o INT8."
  - q: "Qual a diferença entre NVFP4 e MXFP4?"
    a: "Os dois guardam valores em FP4 (E2M1). O NVFP4 usa uma escala FP8 (E4M3) a cada 16 valores e um fator FP32 por tensor; o MXFP4, padrão OCP, usa uma escala de potência de 2 (E8M0) a cada 32 valores. Segundo a NVIDIA, a escala mais fina do NVFP4 reduz o erro de quantização."
  - q: "Uma H200 ou L40S roda modelos em NVFP4?"
    a: "Não nativamente. NVFP4 depende dos Tensor Cores de quinta geração da arquitetura Blackwell. Em Hopper (H100, H200) e Ada (L40S), o caminho de alto desempenho é FP8; em Ampere (A100), INT8 ou INT4 só nos pesos."
---

# NVFP4, FP8 ou INT8: qual precisão usar na inferência de IA

Em servidores Blackwell novos, a escolha é entre FP8 (padrão seguro, perda quase nula) e NVFP4 (metade da memória e até o triplo do desempenho, com perda de cerca de 1% em modelos grandes). INT8 só faz sentido em GPUs Ampere, Ada ou Hopper: no HGX B300, a NVIDIA cortou o INT8 de 72 POPS para 3 POPS. A precisão certa depende, portanto, da geração da GPU, do tamanho do modelo e de quanto erro a aplicação tolera.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/) e complementa o texto sobre [quantização de LLM e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/), que explica a conta de memória por formato. Aqui o foco é outro: quanto cada GPU entrega em cada precisão e qual formato escolher na hora de comprar.

## Resumo rápido

- Por GPU, o B300 entrega cerca de 13,5 PFLOPS densos em FP4 contra 9 PFLOPS no B200; em FP8, os dois ficam em cerca de 4,5 PFLOPS densos (especificações do HGX divididas por 8).
- INT8 perdeu espaço: 3 POPS (com esparsidade) no HGX B300 contra 72 POPS no HGX B200, e o vLLM não suporta INT8 W8A8 em Blackwell, segundo a Red Hat.
- NVFP4 só roda nativamente em Blackwell; Hopper e Ada (H200, L40S) ficam no FP8; Ampere (A100) fica no INT8 e no INT4 só nos pesos.
- A Red Hat mediu recuperação de cerca de 99% da precisão com NVFP4 em modelos de 70B a 235B, e de 95% a 98% em modelos de 7B a 14B.
- Regra prática: FP8 como padrão; NVFP4 para modelos grandes e MoE em Blackwell quando memória ou vazão apertam; INT8 só para aproveitar GPUs de gerações anteriores.

## O que muda entre NVFP4, FP8 e INT8?

Os três formatos representam pesos e ativações com menos bits que o BF16 usado no treino, mas de jeitos diferentes:

| Formato | Bits | Como representa | Onde é nativo |
|---|---|---|---|
| INT8 | 8 | Inteiro com escala por tensor ou canal | Turing, Ampere, Ada, Hopper |
| FP8 (E4M3/E5M2) | 8 | Ponto flutuante, faixa dinâmica maior que INT8 | Ada, Hopper, Blackwell |
| MXFP4 | ~4,25 efetivos | FP4 (E2M1) com escala potência de 2 (E8M0) a cada 32 valores; padrão OCP | Blackwell; AMD MI355X |
| NVFP4 | ~4,5 efetivos | FP4 (E2M1) com escala FP8 (E4M3) a cada 16 valores + fator FP32 por tensor | Blackwell |

O FP4 em E2M1 tem só 15 valores distintos (0, ±0,5, ±1, ±1,5, ±2, ±3, ±4 e ±6). O que torna o formato utilizável é a escala por bloco. A NVIDIA argumenta que blocos menores (16 valores) com escala em FP8, em vez de potência de 2, reduzem bastante o erro de quantização frente ao MXFP4; em pré-treino, o MXFP4 precisou de 36% mais tokens que o NVFP4 para chegar à mesma perda, segundo a NVIDIA Research.

## Quanto desempenho cada GPU entrega em cada precisão?

As especificações oficiais da NVIDIA misturam valores densos e com esparsidade (2:4). Para comparar de forma justa, a tabela abaixo usa valores densos por GPU. No HGX, a NVIDIA informa que o valor denso é metade do esparso em FP8, BF16 e INT8; os números do HGX foram divididos por 8 GPUs.

| GPU | Memória | FP4 denso | FP8 denso | INT8 denso | BF16 denso |
|---|---|---|---|---|---|
| B300 (HGX) | 288 GB HBM3e | ~13,5 PFLOPS | ~4,5 PFLOPS | ~0,19 POPS | ~2,25 PFLOPS |
| B200 (HGX) | 180 GB HBM3e | ~9 PFLOPS | ~4,5 PFLOPS | ~4,5 POPS | ~2,25 PFLOPS |
| H200 SXM | 141 GB HBM3e | não suporta | ~1,98 PFLOPS | ~1,98 POPS | ~0,99 PFLOPS |
| L40S | 48 GB GDDR6 | não suporta | 733 TFLOPS | 733 TOPS | 362 TFLOPS |

Três leituras para quem está comprando:

1. **No Blackwell Ultra, o ganho está todo no FP4.** O B300 tem 50% mais FP4 denso que o B200, mas o mesmo FP8 e o mesmo BF16. Quem vai rodar tudo em FP8 não ganha computação ao trocar B200 por B300; ganha memória (288 GB contra 180 GB) e a aceleração de atenção 2× que a NVIDIA anuncia para o Blackwell Ultra. A comparação completa está em [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).
2. **INT8 foi praticamente abandonado no B300.** A página do HGX lista 3 POPS (esparso) para o HGX B300, contra 72 POPS no HGX B200; a Tom's Hardware também registrou que o NVFP4 maior veio "ao custo" do INT8 e do FP64. Modelos já quantizados em INT8 precisam ser convertidos para FP8 ou NVFP4.
3. **FP8 é o denominador comum.** É o único formato de alto desempenho que roda nativamente em Ada, Hopper e Blackwell, o que facilita misturar gerações no mesmo cluster.

Lembre que FLOPS de pico pesam mais na fase de prefill (processar o prompt). Na geração de tokens, quem manda é a banda de memória, e aí o ganho dos formatos menores vem de ler menos bytes por token; o tema é aprofundado em [banda de memória de GPU para LLM: HBM ou GDDR7](https://blog.tyar.com.br/banda-de-memoria-gpu-para-llm-hbm-ou-gddr7/).

## Quais formatos o vLLM suporta em cada geração?

O hardware suportar não basta: o motor de inferência precisa ter kernels otimizados. A matriz da Red Hat AI 3 (baseada no vLLM) resume:

| Formato | Ampere (A100) | Ada (L40S) | Hopper (H100/H200) | Blackwell (B200/B300) |
|---|---|---|---|---|
| INT8 W8A8 | Sim | Sim | Sim | Não (limitação de kernel) |
| FP8 W8A8 | Não (só pesos, via Marlin) | Sim | Sim | Sim |
| INT4 W4A16 | Sim | Sim | Sim | Sim |
| NVFP4 | Não | Não | Não | Sim |

Isso pesa em decisões de reaproveitamento. Quem avalia [GPUs usadas como A100 e H100](https://blog.tyar.com.br/gpu-usada-para-ia-a100-h100-vale-a-pena/) precisa saber que a A100 não roda FP8 W8A8 e nenhuma das duas roda NVFP4 nativamente.

## Quanta qualidade se perde em cada formato?

- **FP8:** nas avaliações da Red Hat com Llama 3.1, os formatos de 8 bits recuperaram mais de 99% da precisão original e 99,9% no HumanEval.
- **NVFP4:** em B200, modelos de 70B a 235B recuperaram cerca de 99%; modelos de ~30B, de 97% a 99%; e de 7B a 14B, de 95% a 98%. No DeepSeek-R1, a NVIDIA mediu NVFP4 a cerca de 1% do FP8 (MMLU-Pro 85 → 84, GPQA 81 → 80, AIME 2024 89 → 91).
- **KV cache em NVFP4:** a NVIDIA relata redução de até cerca de 50% da memória do KV cache frente ao FP8, com perda abaixo de 1%. Em contextos longos, isso pode valer mais que o ganho nos pesos; veja [KV cache e contexto longo na memória da GPU](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).

O padrão é claro: quanto maior o modelo, menor a perda em 4 bits. Modelos pequenos em 4 bits precisam de calibração cuidadosa e teste com dados reais.

## Exemplo de dimensionamento: modelo MoE de 235B

Tomando como exemplo o Qwen3-235B-A22B, usado pela Red Hat, e a conta de pesos (parâmetros × bytes):

| Formato | Pesos (aprox.) | Opção de GPU | Observação |
|---|---|---|---|
| BF16 | ~470 GB | 4× B300 (1,15 TB) | Muita sobra para KV cache, custo alto |
| FP8 | ~235 GB | 2× B200 (360 GB) ou 1× B300 (288 GB) | Em 1× B300 sobra pouco para contexto |
| NVFP4 | ~130–155 GB | 1× B300 ou 1× B200 | Sobra memória para usuários simultâneos |

A Red Hat mediu o checkpoint NVFP4 desse modelo entre 1,5 e 1,8 vez menor que o FP8. Em NVFP4, o modelo inteiro cabe com folga em uma única GPU B300, o que elimina comunicação entre GPUs na inferência. O número de usuários simultâneos e o tamanho do contexto decidem se essa folga basta.

Para testar o formato antes de fechar o servidor, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU Blackwell permite validar NVFP4 e FP8 com as perguntas reais da empresa, já que a linha RTX PRO Blackwell também tem Tensor Cores de quinta geração com suporte a FP4.

## Como escolher a precisão

- **GPU Blackwell, modelo de 70B ou mais, ou MoE grande:** comece por NVFP4 nos pesos e avalie NVFP4 ou FP8 no KV cache.
- **GPU Blackwell, modelo pequeno ou tarefa crítica (jurídico, saúde, código):** use FP8 e só desça para NVFP4 após medir.
- **H100, H200 ou L40S:** FP8 W8A8 é o formato de alto desempenho; INT4 W4A16 quando a VRAM é o gargalo.
- **A100 e anteriores:** INT8 W8A8 ou INT4 W4A16.
- **Cluster misto:** padronize em FP8 para manter um único checkpoint em todas as gerações.

## Erros comuns

- **Comparar FLOPS esparsos com densos.** A NVIDIA publica valores com esparsidade 2:4 em destaque; quase nenhum LLM em produção usa esparsidade estruturada.
- **Comprar B300 para rodar INT8.** O INT8 do Blackwell Ultra é uma fração do B200.
- **Esperar ganho de FP8 trocando B200 por B300.** O FP8 denso é o mesmo; o ganho está no FP4 e na memória.
- **Confundir NVFP4 com MXFP4.** São formatos diferentes, com escalas e blocos distintos; o checkpoint precisa casar com o kernel disponível.
- **Validar só com benchmark público.** Recuperação média de 99% não garante o mesmo resultado em português técnico.

## Como a Tyar pode ajudar

A Tyar dimensiona servidores com GPU a partir do modelo, da precisão de inferência, do contexto e do número de usuários, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos entregues.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – HGX Platform (especificações HGX B300 e B200)](https://www.nvidia.com/en-us/data-center/hgx/)
- [NVIDIA – H200](https://www.nvidia.com/en-us/data-center/h200/)
- [NVIDIA – L40S](https://www.nvidia.com/en-us/data-center/l40s/)
- [NVIDIA Technical Blog – Blackwell Ultra for the Era of AI Reasoning](https://developer.nvidia.com/blog/nvidia-blackwell-ultra-for-the-era-of-ai-reasoning)
- [NVIDIA Technical Blog – Introducing NVFP4](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/)
- [NVIDIA Research – Pushing Intelligence to 4-bit](https://research.nvidia.com/labs/eai/blogs/pushing-intelligence-to-4-bit/)
- [Red Hat AI 3 – Supported AI accelerator quantization formats](https://docs.redhat.com/en/documentation/red_hat_ai/3/html/supported_product_and_hardware_configurations/rhaiis-gpu-quantization-support_supported-configurations)
- [Red Hat Developer – Accelerating LLMs with NVFP4 quantization](https://developers.redhat.com/articles/2026/02/04/accelerating-large-language-models-nvfp4-quantization)
- [Red Hat Developer – Half a million evaluations on quantized LLMs](https://developers.redhat.com/articles/2024/10/17/we-ran-over-half-million-evaluations-quantized-llms)
- [vLLM – Quantization](https://docs.vllm.ai/en/latest/features/quantization/)
- [Tom's Hardware – Blackwell Ultra NVFP4 boost detailed](https://www.tomshardware.com/pc-components/gpus/nvidia-shares-blackwell-ultras-secrets-nvfp4-boost-detailed-and-pcie-6-0-support)
- [NVIDIA RTX PRO 6000 Blackwell Series](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000-family/)
