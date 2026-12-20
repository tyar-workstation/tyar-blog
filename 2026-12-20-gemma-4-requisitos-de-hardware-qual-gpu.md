---
title: "Gemma 4: requisitos de hardware e qual GPU usar na empresa"
slug: "gemma-4-requisitos-de-hardware-qual-gpu"
description: "Requisitos de hardware do Gemma 4 (E2B, E4B, 12B, 26B A4B e 31B): memória por precisão, GPU indicada para cada versão e exemplos de dimensionamento."
date: "2026-12-20"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["Gemma 4", "Gemma 4 31B", "Gemma 4 26B A4B", "QAT", "SFP8", "VRAM", "LLM open source"]
focus_keyword: "requisitos de hardware gemma 4"
link_terms: ["Gemma 4", "requisitos do Gemma 4", "Gemma 4 26B A4B"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanta memória de GPU o Gemma 4 31B precisa?"
    a: "Segundo a tabela oficial do Google, o Gemma 4 31B precisa de cerca de 69,9 GB em BF16, 34,9 GB em SFP8 (8 bits) e 17,5 GB em Q4_0 (4 bits) só para carregar o modelo. O contexto e o software de inferência somam memória por cima disso."
  - q: "O Gemma 4 26B A4B é mais leve que o 31B por ativar só 4 bilhões de parâmetros?"
    a: "Na velocidade, sim; na memória, não muito. O Google informa que o 26B A4B ativa 4 bilhões de parâmetros por token, mas os 26 bilhões precisam estar carregados. Por isso ele ocupa 57,7 GB em BF16, contra 69,9 GB do 31B."
  - q: "O Gemma 4 roda em notebook?"
    a: "As versões pequenas, sim. Em 4 bits, o E2B ocupa cerca de 2,9 GB e o E4B cerca de 4,5 GB. O 12B em 4 bits pede 6,7 GB, e a heise relata que ele roda em notebooks com 16 GB de RAM, com respostas mais lentas sem GPU dedicada."
  - q: "Posso usar o Gemma 4 comercialmente?"
    a: "Sim. O Gemma 4 é distribuído sob a licença Apache 2.0, que permite uso comercial, e pode ser executado on-premise com vLLM, SGLang, llama.cpp, Ollama ou LM Studio."
---

# Gemma 4: requisitos de hardware e qual GPU usar na empresa

Os requisitos de hardware do Gemma 4 vão de menos de 3 GB, no E2B em 4 bits, a cerca de 70 GB, no 31B em BF16, segundo a tabela oficial do Google. Na prática, as versões E2B e E4B rodam em notebook ou dispositivo de borda, o 12B e o 26B A4B cabem em uma GPU de workstation, e o 31B em 16 bits pede uma GPU de 80 a 96 GB, ou uma placa de 48 GB se for servido em 8 bits.

Este artigo aprofunda um dos pontos do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Cinco tamanhos:** E2B, E4B, 12B, 26B A4B (Mixture of Experts) e 31B (denso), todos sob licença Apache 2.0.
- **Memória dos pesos (BF16 → 4 bits):** de 11,4 GB a 2,9 GB no E2B; de 69,9 GB a 17,5 GB no 31B. Os números do Google já incluem 20% de sobrecarga, mas não o contexto.
- **Contexto:** 128 mil tokens nos modelos pequenos e 256 mil nos médios, o que pode consumir muita memória extra.
- **26B A4B:** ativa só 4B parâmetros por token, mas carrega os 26B na memória. É rápido, não é leve.
- **QAT oficial em 4 bits:** o Google publica versões treinadas para quantização com qualidade próxima à do modelo em 16 bits, o que reduz a GPU necessária.

## Quais são as versões do Gemma 4?

O Gemma 4 foi lançado em 2 de abril de 2026, com suporte no vLLM desde o primeiro dia. A família tem cinco tamanhos, com perfis bem diferentes:

| Versão | Arquitetura | Contexto | Entradas | Uso típico |
|---|---|---|---|---|
| E2B | Densa, 2B "efetivos" | 128K | Texto, imagem, vídeo, áudio | Celular, navegador, borda |
| E4B | Densa, 4B "efetivos" | 128K | Texto, imagem, vídeo, áudio | Borda, notebook |
| 12B | Densa, sem encoders de visão e áudio | não informado separadamente | Texto, imagem, vídeo, áudio | Workstation, notebook com 16 GB |
| 26B A4B | Mixture of Experts, 4B ativos | 256K | Texto, imagem, vídeo | Servidor de inferência com boa vazão |
| 31B | Densa | 256K | Texto, imagem, vídeo | Maior qualidade da família |

Dois detalhes técnicos mexem no hardware. Nos modelos "E", o "efetivo" não é o tamanho em memória: o Google avisa que os Per-Layer Embeddings deixam a memória estática maior do que o número sugere (o E4B ocupa 17,9 GB em BF16). E todos os modelos trazem um modelo de rascunho para decodificação especulativa (Multi-Token Prediction), que acelera a geração à custa de um pouco mais de memória. A técnica está explicada em [decodificação especulativa: como acelerar a inferência de LLM](https://blog.tyar.com.br/decodificacao-especulativa-llm-acelerar-inferencia/).

## Quanta memória cada versão do Gemma 4 precisa?

A tabela abaixo reproduz os valores do Google. Eles são a memória aproximada de GPU para **carregar** o modelo, já com 20% de sobrecarga, mas sem o espaço do contexto (KV cache) e do software de inferência.

| Versão | BF16 (16 bits) | SFP8 (8 bits) | Q4_0 (4 bits) | Mobile |
|---|---|---|---|---|
| E2B | 11,4 GB | 5,7 GB | 2,9 GB | 1,1 GB |
| E4B | 17,9 GB | 8,9 GB | 4,5 GB | 2,5 GB |
| 12B | 26,7 GB | 13,4 GB | 6,7 GB | — |
| 26B A4B | 57,7 GB | 28,8 GB | 14,4 GB | — |
| 31B | 69,9 GB | 34,9 GB | 17,5 GB | — |

A regra que vale para todos os LLMs aparece aqui: cada metade de bits corta a memória pela metade. O impacto de cada formato na qualidade está em [quantização de LLM: FP8, INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

### Por que o 26B A4B não é "um modelo de 4B"?

Porque é um Mixture of Experts. O Google é explícito: o modelo ativa 4 bilhões de parâmetros por token, mas os 26 bilhões precisam estar na memória. O ganho é de velocidade, já que cada token lê só uma fração dos pesos; a VRAM é dimensionada pelo total. É a mesma lógica do gpt-oss e do Qwen3, comparada em [requisitos de hardware do gpt-oss, Qwen3 e DeepSeek](https://blog.tyar.com.br/gpt-oss-qwen3-deepseek-requisitos-de-hardware/).

### E o contexto de 256 mil tokens?

A janela longa é um recurso, não uma obrigação. Cada token de contexto ativo ocupa memória no KV cache, multiplicado pelo número de conversas simultâneas. Um modelo que carrega em 35 GB pode precisar do dobro para atender vários usuários com documentos longos. Limitar o contexto máximo no servidor de inferência é a forma mais simples de controlar isso. A conta completa está em [KV cache e contexto longo: quanta memória de GPU](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).

## Os modelos QAT mudam a escolha da GPU?

Mudam. O Google publica versões com Quantization-Aware Training (QAT), em que o modelo é treinado já prevendo os 4 bits. Segundo a documentação, elas resultam em modelos menores que "têm desempenho quase idêntico" ao da versão em alta precisão. Os formatos oficiais são:

- **GGUF Q4_0:** para llama.cpp, Ollama e LM Studio, em todos os cinco tamanhos.
- **W4A16 (compressed tensors):** para vLLM e SGLang, nas versões E2B, E4B, 12B e 31B. O 26B A4B não aparece nessa lista.
- **Mobile:** para E2B e E4B.

Para a empresa, isso significa que o 31B pode ir para produção em uma GPU de 24 a 32 GB com perda pequena de qualidade, em vez de exigir uma placa de data center. Vale testar a versão QAT com os seus próprios prompts antes de decidir.

## Exemplos de dimensionamento

Com as memórias publicadas pela NVIDIA (L40S com 48 GB, RTX PRO 6000 Blackwell com 96 GB e H200 com 141 GB) e a tabela do Google:

| Cenário | Versão e formato | Configuração possível | Memória livre após os pesos |
|---|---|---|---|
| Piloto em notebook ou borda | E4B (Q4_0) | Notebook ou dispositivo com 8 GB+ | ~3 GB em 8 GB |
| Assistente individual | 12B (SFP8) | Workstation com GPU de 24 GB | ~10 GB |
| Assistente de departamento | 26B A4B (SFP8) | 1× L40S (48 GB) | ~19 GB |
| Melhor qualidade, 8 bits | 31B (SFP8) | 1× L40S (48 GB) | ~13 GB |
| Melhor qualidade, 16 bits | 31B (BF16) | 1× RTX PRO 6000 (96 GB) | ~26 GB |
| Muitos usuários e contexto longo | 31B (BF16) | 1× H200 (141 GB) | ~71 GB |

A memória livre é o espaço para o KV cache, ou seja, para usuários simultâneos e contextos longos. Quando ela fica abaixo de 10 a 15 GB, o servidor atende poucas conversas longas ao mesmo tempo. A relação entre memória livre e usuários está em [chatbot interno com IA: quantos usuários por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).

Para validar o modelo com dados reais antes de comprar um servidor, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com RTX PRO 6000 roda qualquer versão do Gemma 4 em BF16 com folga. As versões E2B e E4B também atendem projetos de borda e inferência local, sem servidor dedicado.

## Qual software usar para rodar o Gemma 4?

O modelo tem suporte amplo desde o lançamento:

- **vLLM e SGLang:** para servir vários usuários com API compatível com OpenAI. O vLLM roda o Gemma 4 em GPUs NVIDIA, AMD e Intel e em TPUs.
- **llama.cpp, Ollama e LM Studio:** para pilotos, uso individual e formatos GGUF.
- **Transformers, MLX, Keras e Unsloth:** para desenvolvimento e ajuste fino.

Na AMD, a documentação informa que o SGLang suporta toda a família e que o Gemma 4 exige o backend de atenção Triton por causa da atenção bidirecional dos tokens de imagem. Para aumentar a vazão, o paralelismo de tensores pode subir para 2 GPUs (`--tp 2`).

## Erros comuns

- **Ler "E4B" como 4 GB de modelo.** Em BF16, o E4B ocupa 17,9 GB. Use a tabela por precisão, não o nome.
- **Dimensionar o 26B A4B pelos 4B ativos.** Ele precisa de memória para os 26B: 28,8 GB em 8 bits.
- **Esquecer o contexto.** A tabela do Google não inclui o KV cache. Com 256K tokens disponíveis, um único usuário pode ocupar vários gigabytes.
- **Ignorar as versões QAT.** Comprar uma GPU de 96 GB para rodar o 31B pode ser desnecessário se a versão de 4 bits atende à qualidade exigida.
- **Escolher pelo benchmark, não pela tarefa.** Para triagem, extração e resumo, o 12B pode bastar; teste antes de partir para o 31B.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega workstations e servidores para IA dimensionados pelo modelo, pelo formato de quantização, pelo contexto e pelo número de usuários de cada projeto. Com mais de 25 anos de experiência, mais de 3.600 projetos e marcas homologadas, nossa consultoria faz a conta de memória com você desde o primeiro contato e acompanha a operação com suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e as [workstations para IA e ciência de dados](https://tyar.com.br/produtos/workstations).

---

**Fontes:**

- [Google AI for Developers – Gemma 4 model overview](https://ai.google.dev/gemma/docs/core)
- [vLLM – Announcing Gemma 4 on vLLM](https://vllm.ai/blog/gemma4)
- [AMD – Day 0 Support for Gemma 4 on AMD Processors and GPUs](https://www.amd.com/en/developer/resources/technical-articles/2026/day-0-support-for-gemma-4-on-amd-processors-and-gpus.html)
- [heise – Google: New AI model also runs on laptops with only 16GB RAM](https://heise.de/-11321317)
- [NVIDIA H200](https://www.nvidia.com/en-us/data-center/h200/)
- [NVIDIA L40S](https://www.nvidia.com/en-us/data-center/l40s/)
- [NVIDIA RTX PRO 6000 Blackwell Series](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000-family/)
