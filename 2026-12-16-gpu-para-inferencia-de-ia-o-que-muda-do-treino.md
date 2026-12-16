---
title: "GPU para inferência de IA: o que muda em relação ao treino"
slug: "gpu-para-inferencia-de-ia-o-que-muda-do-treino"
description: "GPU para inferência de IA: por que banda de memória pesa mais que TFLOPS, quanta VRAM usar e como comparar L4, L40S, RTX PRO 6000 e H200 para servir LLMs."
date: "2026-12-16"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["inferência de IA", "GPU para inferência", "servidor para inferência", "banda de memória", "RTX PRO 6000 Blackwell", "NVIDIA L4", "H200"]
focus_keyword: "gpu para inferência de ia"
link_terms: ["GPU para inferência de IA", "servidor para inferência", "inferência × treino"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual a principal diferença entre GPU para inferência e GPU para treino?"
    a: "No treino, a memória precisa guardar pesos, gradientes e estados do otimizador (cerca de 16 bytes por parâmetro em Adam com precisão mista). Na inferência ficam só os pesos e o KV cache, e a velocidade de geração depende mais da banda de memória do que dos TFLOPS."
  - q: "Por que a banda de memória importa tanto na inferência de LLM?"
    a: "Na fase de decode, cada token gerado exige ler todos os pesos do modelo da memória. O teto teórico de tokens por segundo de uma requisição é aproximadamente a banda da GPU dividida pelo tamanho do modelo em bytes."
  - q: "Preciso de NVLink ou GPU SXM para inferência?"
    a: "Não necessariamente. Se o modelo quantizado cabe em uma GPU, placas PCIe atendem bem. NVLink passa a fazer diferença quando o modelo precisa ser dividido entre várias GPUs com paralelismo de tensor."
  - q: "Uma GPU de 24 GB serve para inferência de LLM?"
    a: "Serve para modelos pequenos. Um modelo de 8 bilhões de parâmetros em FP8 ocupa cerca de 8 GB de pesos, sobrando espaço para KV cache. Modelos de 70B exigem GPUs de 96 GB ou mais, ou várias GPUs."
---

# GPU para inferência de IA: o que muda em relação ao treino

A GPU para inferência de IA é escolhida principalmente por **capacidade e banda de memória**, não por TFLOPS: na geração de texto, cada token exige ler todos os pesos do modelo, então a velocidade fica limitada pela banda da VRAM. Já o treino precisa de muito mais memória por parâmetro (gradientes e otimizador) e de interconexão rápida entre GPUs. Por isso a GPU ideal para servir um modelo raramente é a mesma usada para treiná-lo.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Inferência é limitada pela banda de memória** na fase de decode; treino é limitado por computação e por memória para gradientes e otimizador.
- **Treino com Adam em precisão mista consome cerca de 16 bytes por parâmetro**; inferência em FP8 consome cerca de 1 byte por parâmetro de peso, mais o KV cache.
- **Teto de velocidade por usuário ≈ banda ÷ tamanho do modelo**: 70 GB de pesos em uma GPU de 1,6 TB/s ficam perto de 23 tokens/s por requisição.
- **GPUs PCIe atendem a maioria dos casos de inferência**; NVLink e SXM só se justificam quando o modelo precisa ser dividido entre GPUs.
- **Para várias equipes**, uma GPU com MIG (como a RTX PRO 6000 Server Edition, até 4 instâncias) aumenta a utilização.

## Por que inferência e treino pedem hardware diferente?

### Treino: memória para tudo e muita computação

No treino, a GPU guarda bem mais do que os pesos. O artigo do ZeRO (Microsoft) calcula que o treino com Adam em precisão mista exige 2 bytes por parâmetro para os pesos em FP16, 2 bytes para os gradientes e 12 bytes para os estados do otimizador: **16 bytes por parâmetro** no total, antes das ativações. O próprio artigo dá o exemplo de um GPT-2 de 1,5 bilhão de parâmetros, que precisa de pelo menos 24 GB só para esses estados.

Além disso, o treino repete forward e backward bilhões de vezes, com lotes grandes. É uma carga dominada por computação e que, em várias GPUs, sincroniza gradientes o tempo todo, o que valoriza NVLink e redes rápidas. Detalhamos esse lado em [como escolher a GPU para treinar IA pela VRAM](https://blog.tyar.com.br/melhor-gpu-para-treinar-ia-como-escolher-pela-vram/) e no [servidor para fine-tuning de LLM](https://blog.tyar.com.br/servidor-para-fine-tuning-de-llm-gpu-vram-e-ram/).

### Inferência: prefill e decode

A inferência de um LLM tem duas fases:

- **Prefill**: o prompt inteiro é processado de uma vez, como multiplicação de matrizes. Essa fase é limitada por computação e define o tempo até o primeiro token.
- **Decode**: cada novo token é uma multiplicação matriz-vetor que lê todos os pesos para fazer pouca conta. A intensidade aritmética fica perto de 1 FLOP por byte, muito abaixo do que a GPU consegue processar, então o gargalo é a banda de memória.

A consequência prática é uma conta simples: **tempo mínimo por token ≈ tamanho do modelo em bytes ÷ banda de memória**. Lotes maiores aumentam o throughput total do servidor, mas não a velocidade de cada usuário. E mesmo com lotes grandes o problema persiste: um estudo de 2025 (Recasens et al.) concluiu que a inferência com lotes grandes continua limitada por memória, com boa parte da capacidade de computação da GPU ociosa.

## Comparativo: o que olhar em uma GPU para inferência

| GPU | VRAM | Banda de memória | Potência máx. | Observação |
|---|---|---|---|---|
| NVIDIA L4 | 24 GB GDDR6 | 300 GB/s | 72 W | 1 slot, low profile; boa para modelos pequenos e visão |
| NVIDIA L40S | 48 GB GDDR6 | 864 GB/s | 350 W | Sem MIG |
| RTX PRO 6000 Blackwell Server Edition | 96 GB GDDR7 | 1.597 GB/s | até 600 W | FP4, MIG com até 4 instâncias |
| NVIDIA H200 (SXM / NVL) | 141 GB HBM3e | 4,8 TB/s | até 700 W / 600 W | NVLink 900 GB/s |

Dados das páginas oficiais da NVIDIA. Os TFLOPS ficam de fora de propósito: para servir LLMs, VRAM e banda dizem mais sobre o resultado. A comparação direta entre as duas opções PCIe mais comuns está em [L40S ou RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/), e a diferença entre HBM e GDDR7 em [banda de memória da GPU para LLM](https://blog.tyar.com.br/banda-de-memoria-gpu-para-llm-hbm-ou-gddr7/).

## Exemplos de dimensionamento

Os números abaixo são **tetos teóricos por requisição** (banda ÷ pesos), sem contar KV cache e overhead. Na prática o valor fica abaixo, mas a proporção entre as GPUs se mantém.

**Modelo de 8B parâmetros em FP8 (~8 GB de pesos)**
- L4: 300 ÷ 8 ≈ 37 tokens/s por requisição. Cabe com folga de 16 GB para KV cache.
- RTX PRO 6000: 1.597 ÷ 8 ≈ 200 tokens/s por requisição, com muito espaço para atender usuários simultâneos.

**Modelo de 70B parâmetros em FP8 (~70 GB de pesos)**
- L4 e L40S: não cabe em uma GPU.
- RTX PRO 6000 (96 GB): cabe, com cerca de 26 GB para KV cache; teto ≈ 23 tokens/s por requisição.
- H200 (141 GB): cabe com folga; teto ≈ 69 tokens/s por requisição.

**Mesmo modelo de 70B no treino completo**
- 70 bilhões × 16 bytes ≈ 1,1 TB só de estados do modelo: são necessárias muitas GPUs, mesmo com técnicas como ZeRO. A mesma rede neural que roda em uma única GPU na inferência exige um cluster para ser treinada do zero.

A conta muda quando o contexto é longo ou há muitos usuários: o KV cache cresce com o número de tokens em memória e pode ocupar mais que os próprios pesos. Veja como calcular em [KV cache e contexto longo](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/). A [quantização em FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/) é o recurso que mais reduz o tamanho dos pesos e, portanto, aumenta a velocidade de decode.

Se o projeto começa com um único desenvolvedor ou uma prova de conceito, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 96 GB já roda modelos de 70B quantizados antes de partir para um servidor.

## Como escolher a GPU para inferência

1. **Defina o modelo e a precisão.** Tamanho em bilhões de parâmetros × bytes por parâmetro (2 em FP16/BF16, 1 em FP8, ~0,5 em INT4/FP4) dá a VRAM mínima de pesos.
2. **Some o KV cache.** Calcule pelo contexto máximo e pelo número de requisições simultâneas esperado.
3. **Escolha pela banda.** Com a VRAM resolvida, compare banda de memória: ela define tokens por segundo por usuário.
4. **Avalie se precisa de várias GPUs.** Se o modelo não cabe em uma, divida por paralelismo de tensor; aí NVLink ou SXM passam a pesar.
5. **Pense em compartilhamento.** Para vários times com modelos menores, MIG divide uma GPU grande em instâncias isoladas.
6. **Considere energia e espaço.** Uma L4 de 72 W cabe em servidores comuns; GPUs de 600 a 700 W exigem fontes, refrigeração e rack preparados.

## Erros comuns

- **Comprar pela tabela de TFLOPS.** Para decode de LLM, uma GPU com mais computação e menos banda pode gerar menos tokens por segundo.
- **Usar a régua do treino para a inferência.** Dimensionar o servidor de inferência como se fosse treinar superdimensiona VRAM, interconexão e custo.
- **Esquecer o KV cache.** O modelo "cabe", mas com 20 usuários e contexto longo a memória acaba e as requisições entram em fila.
- **Pagar por SXM sem necessidade.** Se o modelo quantizado cabe em uma GPU PCIe, o ganho do NVLink é pequeno na inferência.
- **Rodar em FP16 por padrão.** FP8 reduz os pesos pela metade e, como o decode é limitado por banda, tende a quase dobrar o teto de velocidade.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations para inferência de IA desde a consultoria inicial: partimos do modelo, do número de usuários e do contexto para chegar à GPU, à VRAM e à infraestrutura de energia certas. São mais de 25 anos de experiência e mais de 3.600 projetos, com marcas homologadas e suporte pós-venda. Conheça as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA L4 Tensor Core GPU](https://www.nvidia.com/en-us/data-center/l4/)
- [NVIDIA L40S](https://www.nvidia.com/en-us/data-center/l40s/)
- [NVIDIA RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
- [NVIDIA H200](https://www.nvidia.com/en-us/data-center/h200/)
- [Rajbhandari et al. — ZeRO: Memory Optimizations Toward Training Trillion Parameter Models](https://arxiv.org/abs/1910.02054)
- [Recasens et al. — Mind the Memory Gap: Unveiling GPU Bottlenecks in Large-Batch LLM Inference](https://arxiv.org/abs/2503.08311)
- [Why LLM decoding is memory-bound: prefill vs decode roofline](https://dev.to/ji_ai/why-llm-decoding-is-memory-bound-prefill-vs-decode-roofline-223f)
