---
title: "gpt-oss, Qwen3 e DeepSeek: requisitos de hardware na empresa"
slug: "gpt-oss-qwen3-deepseek-requisitos-de-hardware"
description: "Requisitos de hardware para rodar gpt-oss, Qwen3 e DeepSeek on-premise: por que modelos MoE pedem VRAM pelo total de parâmetros e quais GPUs atendem."
date: "2026-12-04"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["gpt-oss-120b", "Qwen3", "DeepSeek-V3", "Mixture of Experts", "MXFP4", "VRAM", "LLM open source"]
focus_keyword: "requisitos de hardware gpt-oss"
link_terms: ["modelos MoE", "gpt-oss-120b", "Mixture of Experts", "requisitos do DeepSeek"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual GPU é preciso para rodar o gpt-oss-120b?"
    a: "Segundo a OpenAI, o gpt-oss-120b cabe em uma única GPU de 80 GB, como a NVIDIA H100, graças à quantização MXFP4 dos pesos MoE. O checkpoint tem 60,8 GiB. Uma RTX PRO 6000 Blackwell (96 GB) ou uma H200 (141 GB) rodam o modelo com mais folga para o KV cache e para usuários simultâneos."
  - q: "O gpt-oss-20b roda em workstation?"
    a: "Sim. A OpenAI informa que o gpt-oss-20b roda em sistemas com 16 GB de memória. O checkpoint tem 12,8 GiB e o modelo ativa 3,6 bilhões de parâmetros por token, por isso responde rápido mesmo em GPUs de workstation."
  - q: "Por que um modelo MoE precisa de tanta VRAM se ativa poucos parâmetros?"
    a: "Porque todos os especialistas precisam estar carregados na memória: o roteador escolhe quais usar a cada token. A VRAM é dimensionada pelo total de parâmetros, enquanto a velocidade de geração acompanha os parâmetros ativos."
  - q: "Quantas GPUs são necessárias para rodar o DeepSeek-V3 completo?"
    a: "O DeepSeek-V3 tem 671 bilhões de parâmetros e é distribuído em FP8, o que dá cerca de 671 GB só de pesos. Na prática, isso exige um servidor com 8 GPUs de alta memória, como 8 H200 (1.128 GB no total), para ter espaço também para o KV cache."
---

# gpt-oss, Qwen3 e DeepSeek: requisitos de hardware na empresa

Os requisitos de hardware do gpt-oss, do Qwen3 e do DeepSeek dependem do **total** de parâmetros, não dos parâmetros ativos: todos são modelos Mixture of Experts (MoE) e precisam de todos os especialistas carregados na VRAM. Na prática, o gpt-oss-20b roda com 16 GB, o gpt-oss-120b cabe em uma GPU de 80 GB, o Qwen3-235B-A22B pede de 2 a 4 GPUs de alta memória e o DeepSeek-V3 completo exige um servidor com 8 GPUs. A vantagem do MoE aparece na velocidade, já que cada token usa só uma fração do modelo.

Este artigo aprofunda um dos pontos do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Memória segue o total de parâmetros; velocidade segue os ativos.** Um MoE de 117B com 5,1B ativos ocupa memória de modelo grande e gera tokens com custo de modelo pequeno.
- **gpt-oss-20b:** 21B parâmetros (3,6B ativos), checkpoint de 12,8 GiB, roda com 16 GB de memória.
- **gpt-oss-120b:** 117B parâmetros (5,1B ativos), checkpoint de 60,8 GiB, cabe em uma GPU de 80 GB.
- **Qwen3-235B-A22B:** cerca de 470 GB em BF16 e 235 GB em FP8; pede várias GPUs.
- **DeepSeek-V3:** 671B parâmetros em FP8 nativo, cerca de 671 GB só de pesos: território de servidor com 8 GPUs.

## O que muda no hardware quando o modelo é MoE?

Em um modelo denso, todos os parâmetros participam do cálculo de cada token. Em um modelo Mixture of Experts, as camadas de feed-forward são divididas em vários "especialistas", e um roteador escolhe poucos deles para cada token. O gpt-oss-120b, por exemplo, tem 128 especialistas por camada e usa os 4 melhores para cada token, segundo o model card publicado pela OpenAI.

Isso tem duas consequências diretas para quem vai comprar o servidor:

1. **A VRAM é dimensionada pelo modelo inteiro.** Como o roteador pode escolher qualquer especialista a qualquer momento, todos precisam estar na memória da GPU. Tirá-los da GPU (offload para RAM) é possível em ferramentas locais, mas derruba a velocidade.
2. **A geração de tokens fica mais leve.** A inferência de LLMs costuma ser limitada pela banda de memória: a cada token, a GPU lê os pesos usados. Com só 5,1B de 117B parâmetros ativos, o gpt-oss-120b lê uma fração dos pesos por token e responde com velocidade próxima à de um modelo denso pequeno.

Resumindo: MoE troca computação por memória. É por isso que a conta de VRAM, explicada em [como escolher a GPU pela VRAM](https://blog.tyar.com.br/melhor-gpu-para-treinar-ia-como-escolher-pela-vram/), continua sendo o primeiro passo.

## Quais são os requisitos de cada modelo?

A tabela reúne os dados oficiais dos fabricantes. A memória dos pesos segue a regra de bytes por parâmetro: 2 em BF16, 1 em FP8 e cerca de 0,5 em INT4.

| Modelo | Parâmetros totais | Ativos por token | Especialistas (total/ativos) | Contexto | Memória dos pesos |
|---|---|---|---|---|---|
| gpt-oss-20b | 20,9B | 3,6B | 32 / 4 | 131.072 tokens | 12,8 GiB (MXFP4) |
| gpt-oss-120b | 116,8B | 5,1B | 128 / 4 | 131.072 tokens | 60,8 GiB (MXFP4) |
| Qwen3-30B-A3B | 30B | 3B | 128 / 8 | 128K | ~60 GB BF16 · ~30 GB FP8 · ~15 GB INT4 |
| Qwen3-235B-A22B | 235B | 22B | 128 / 8 | 128K | ~470 GB BF16 · ~235 GB FP8 · ~118 GB INT4 |
| DeepSeek-V3 | 671B (+14B do módulo MTP) | 37B | MoE | 128K | ~671 GB FP8 (formato nativo) |

Os valores do Qwen3 e do DeepSeek são estimativas apenas dos pesos. KV cache, ativações e o próprio servidor de inferência somam memória por cima disso.

### gpt-oss: o MoE pensado para caber em uma GPU

A OpenAI já distribui o gpt-oss com os pesos dos especialistas quantizados em MXFP4, a cerca de 4,25 bits por parâmetro. Como esses pesos são mais de 90% do total, o modelo maior cabe em uma única GPU de 80 GB e o menor roda em sistemas com 16 GB. A licença é Apache 2.0, e o modelo é suportado por vLLM, SGLang, Transformers, Ollama e LM Studio. A diferença entre esses servidores de inferência está em [vLLM ou Ollama: qual usar para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

### Qwen3: da workstation ao servidor multi-GPU

A família Qwen3 tem dois MoE e seis modelos densos (de 0,6B a 32B), todos com pesos abertos sob Apache 2.0. O Qwen3-30B-A3B é a porta de entrada: em FP8 ou INT4 cabe em uma GPU de 48 GB ou menos. O Qwen3-235B-A22B já não cabe em uma placa, nem quantizado em 4 bits, e exige planejar várias GPUs. Formatos e perdas de qualidade de cada nível de bits estão detalhados em [quantização de LLM: FP8, INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

### DeepSeek-V3: o maior dos três

O DeepSeek-V3 tem 671B parâmetros, com 37B ativos por token, e é publicado apenas em FP8, porque foi treinado nativamente nesse formato. O pacote no Hugging Face soma 685B parâmetros, contando o módulo de predição de múltiplos tokens (MTP). O repositório indica SGLang, LMDeploy, TensorRT-LLM e vLLM para execução local, e informa que o modelo permite uso comercial.

## Exemplos de dimensionamento

Com as memórias publicadas pela NVIDIA (L40S com 48 GB, RTX PRO 6000 Blackwell com 96 GB e H200 com 141 GB):

| Cenário | Modelo e formato | Configuração possível | Observação |
|---|---|---|---|
| Piloto ou uso individual | gpt-oss-20b (MXFP4) | Workstation com GPU de 24 a 32 GB | Sobra memória para contexto longo |
| Chatbot interno de departamento | gpt-oss-120b (MXFP4) | 1× RTX PRO 6000 (96 GB) | ~30 GB livres para KV cache |
| Chatbot com muitos usuários | gpt-oss-120b (MXFP4) | 1× H200 (141 GB) | ~75 GB livres para KV cache |
| Modelo intermediário barato | Qwen3-30B-A3B (FP8) | 1× L40S (48 GB) | ~18 GB livres para KV cache |
| Modelo grande em 4 bits | Qwen3-235B-A22B (INT4) | 2× RTX PRO 6000 (192 GB) | ~74 GB livres |
| Modelo grande em 8 bits | Qwen3-235B-A22B (FP8) | 4× RTX PRO 6000 (384 GB) ou 2× H200 (282 GB, apertado) | Prefira 4 GPUs para concorrência |
| Modelo de fronteira completo | DeepSeek-V3 (FP8) | 8× H200 (1.128 GB) | ~450 GB livres para KV cache |

A memória "livre" é o que sobra depois dos pesos; ela define quantas conversas cabem ao mesmo tempo e de que tamanho. O KV cache cresce com o contexto: no gpt-oss-120b (36 camadas, 8 cabeças KV de dimensão 64), cada token de contexto ocupa até cerca de 72 KB em BF16, o que dá até ~9 GB por sessão com contexto cheio de 131 mil tokens. As camadas de atenção com janela curta do modelo reduzem esse número, mas a ordem de grandeza mostra por que a sobra de VRAM importa. A conta de usuários por GPU está em [chatbot interno com IA: quantos usuários por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).

Para validar qualidade e latência com dados reais antes de investir no servidor, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com RTX PRO 6000 roda o gpt-oss-120b ou o Qwen3-30B-A3B inteiro na GPU. Para modelos que pedem 4 a 8 placas, a escolha entre gerações está em [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).

## Como escolher o modelo pelo hardware (e vice-versa)

1. **Defina a tarefa e teste a qualidade primeiro.** Um modelo de 20B a 30B pode bastar para triagem de chamados e resumo de documentos; raciocínio complexo e código podem justificar 120B ou mais.
2. **Calcule os pesos pelo total de parâmetros.** Use o formato em que o modelo será servido (MXFP4, FP8 ou INT4), não o número de parâmetros ativos.
3. **Some o KV cache.** Multiplique o contexto médio pelo número de usuários simultâneos e reserve a memória correspondente.
4. **Verifique a compatibilidade do formato com a GPU.** FP8 exige arquiteturas Ada, Hopper ou Blackwell; GPUs Ampere ficam com INT8 ou INT4.
5. **Planeje a interconexão se passar de uma GPU.** Modelos divididos entre placas trocam dados a cada camada; NVLink ou PCIe 5.0 com boa topologia fazem diferença.

## Erros comuns

- **Dimensionar pelos parâmetros ativos.** "22B ativos" não significa que o Qwen3-235B-A22B cabe em uma GPU de 48 GB. Ele precisa de memória para os 235B.
- **Contar com offload para RAM em produção.** Ferramentas locais permitem deixar especialistas na memória do sistema, mas a banda da RAM é muito menor que a da VRAM e a latência sobe.
- **Escolher o maior modelo por padrão.** Um MoE de 120B bem servido em uma GPU costuma entregar mais valor que um modelo de 671B espremido em hardware insuficiente.
- **Esquecer a licença.** gpt-oss e Qwen3 usam Apache 2.0; o DeepSeek-V3 tem licença própria de modelo, que permite uso comercial. Vale a leitura pelo jurídico.
- **Ignorar energia e refrigeração.** Um servidor com 8 GPUs de data center exige projeto elétrico e térmico dedicado.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations para IA a partir do modelo escolhido, do formato de quantização, do contexto e do número de usuários de cada projeto. Com mais de 25 anos de experiência, mais de 3.600 projetos e marcas homologadas, nossa consultoria faz a conta de memória com você desde o primeiro contato e acompanha a operação com suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [OpenAI – gpt-oss-120b (Hugging Face)](https://huggingface.co/openai/gpt-oss-120b)
- [OpenAI – gpt-oss-120b & gpt-oss-20b Model Card (arXiv)](https://arxiv.org/html/2508.10925v1)
- [Qwen – Qwen3: Think Deeper, Act Faster](https://qwenlm.github.io/blog/qwen3/)
- [DeepSeek – DeepSeek-V3 (Hugging Face)](https://huggingface.co/deepseek-ai/DeepSeek-V3)
- [vLLM – Quantization: Supported Hardware](https://docs.vllm.ai/en/v0.10.0/features/quantization/supported_hardware.html)
- [NVIDIA H200](https://www.nvidia.com/en-us/data-center/h200/)
- [NVIDIA L40S](https://www.nvidia.com/en-us/data-center/l40s/)
- [NVIDIA RTX PRO 6000 Blackwell Series](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000-family/)
