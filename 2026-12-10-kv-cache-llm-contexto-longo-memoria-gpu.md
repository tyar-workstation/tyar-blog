---
title: "KV cache e contexto longo: quanta memória de GPU o LLM usa"
slug: "kv-cache-llm-contexto-longo-memoria-gpu"
description: "Como calcular o KV cache de um LLM, quanto o contexto longo consome de VRAM e quando usar KV cache em FP8 ou offload para RAM e NVMe no servidor de IA."
date: "2026-12-10"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["KV cache", "contexto longo", "memória de GPU", "KV cache FP8", "KV cache offloading", "LMCache", "PagedAttention"]
focus_keyword: "KV cache LLM"
link_terms: ["KV cache", "contexto longo", "KV cache offloading", "KV cache em FP8"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Como calcular o KV cache de um LLM?"
    a: "KV por token = 2 × camadas × cabeças KV × dimensão da cabeça × bytes por elemento. No Llama 3.1 70B em BF16 (80 camadas, 8 cabeças KV, dimensão 128) isso dá 320 KiB por token; multiplique pelo total de tokens em uso por todos os usuários simultâneos."
  - q: "Quanta VRAM ocupa um contexto de 128 mil tokens?"
    a: "No Llama 3.1 70B com KV cache em BF16, uma única requisição de 131.072 tokens ocupa cerca de 40 GiB só de KV cache, sem contar os pesos do modelo. No Qwen3-32B, a mesma janela ocuparia cerca de 32 GiB."
  - q: "Quantizar o modelo em FP8 reduz o KV cache?"
    a: "Não automaticamente. A quantização dos pesos e a do KV cache são configurações separadas. No vLLM, o KV cache em FP8 é ativado com kv_cache_dtype=fp8 e reduz pela metade a memória por token em relação a BF16."
  - q: "Vale a pena mover o KV cache para a RAM ou para SSD?"
    a: "Vale quando o KV cache não cabe na GPU e há reaproveitamento, como conversas longas com vários turnos ou prompts com o mesmo prefixo. Ferramentas como LMCache e o KVBM do NVIDIA Dynamo fazem esse offload para RAM, SSD local e storage em rede."
---

# KV cache e contexto longo: quanta memória de GPU o LLM usa

O KV cache é a memória que um LLM ocupa na GPU para guardar o estado de cada conversa enquanto gera a resposta, e cresce em linha reta com o número de tokens em uso. No Llama 3.1 70B em BF16, cada token custa 320 KiB: uma única requisição com 128 mil tokens de contexto ocupa cerca de 40 GiB, mais do que muitas GPUs têm livres depois de carregar os pesos. Por isso, em projetos com contexto longo ou muitos usuários, o KV cache pesa tanto quanto o modelo no dimensionamento.

Este artigo aprofunda um dos capítulos do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- KV por token = 2 × camadas × cabeças KV × dimensão da cabeça × bytes por elemento.
- Llama 3.1 70B: 320 KiB por token em BF16. Qwen3-32B: 256 KiB por token.
- O total é tokens por requisição × requisições simultâneas: 20 usuários com 8 mil tokens no 70B somam ~50 GiB.
- KV cache em FP8 corta essa memória pela metade; offload para RAM e NVMe estende a capacidade quando há reaproveitamento de contexto.
- Configure o contexto máximo pelo uso real, não pelo limite do modelo.

## O que é o KV cache e por que ele cresce tanto?

Durante a geração, o modelo calcula para cada token duas matrizes, *keys* e *values*, em todas as camadas de atenção. Em vez de recalculá-las a cada novo token, o servidor de inferência as guarda na memória da GPU: esse é o KV cache. Ele tem duas propriedades que complicam o dimensionamento:

1. **É proporcional aos tokens.** Prompt, documentos injetados, histórico da conversa e resposta gerada entram na conta.
2. **É por requisição.** Cada usuário simultâneo tem o seu, e eles se somam.

Os pesos do modelo são um custo fixo; o KV cache é o custo variável que define quantos usuários e quanto contexto o servidor aguenta.

## Como calcular o KV cache de um modelo?

A fórmula usa quatro valores do arquivo de configuração do modelo:

**KV por token = 2 (K e V) × camadas × cabeças KV × dimensão da cabeça × bytes por elemento**

| Modelo | Camadas | Cabeças KV | Dimensão | KV por token (BF16) | KV por token (FP8) |
|---|---|---|---|---|---|
| Llama 3.1 70B | 80 | 8 | 128 | 320 KiB | 160 KiB |
| Qwen3-32B | 64 | 8 | 128 | 256 KiB | 128 KiB |

Os dois modelos usam GQA (*grouped-query attention*): o Qwen3-32B, por exemplo, tem 64 cabeças de atenção, mas só 8 cabeças KV, o que já reduz o cache em 8 vezes frente a uma atenção completa. Arquiteturas mais recentes vão além: a *multi-head latent attention* (MLA) do DeepSeek-V2 reduziu o KV cache em 93,3% em relação ao DeepSeek 67B e elevou a vazão máxima de geração em 5,76 vezes. Antes de comparar GPUs, vale olhar a arquitetura de atenção do modelo escolhido.

## Quanta memória o contexto longo consome na prática?

Aplicando a fórmula com KV cache em BF16:

| Cenário | Tokens em uso | Llama 3.1 70B | Qwen3-32B |
|---|---|---|---|
| 1 usuário, 8 mil tokens | 8.192 | 2,5 GiB | 2,0 GiB |
| 1 usuário, 32 mil tokens | 32.768 | 10 GiB | 8 GiB |
| 1 usuário, 128 mil tokens | 131.072 | 40 GiB | 32 GiB |
| 20 usuários × 8 mil tokens | 163.840 | 50 GiB | 40 GiB |
| 50 usuários × 4 mil tokens | 204.800 | 62,5 GiB | 50 GiB |
| 5 usuários × 128 mil tokens | 655.360 | 200 GiB | 160 GiB |

Some a isso os pesos do modelo (cerca de 1 byte por parâmetro em FP8 e 2 bytes em BF16) e uma margem para ativações e overhead do software. O 70B em FP8 ocupa por volta de 70 GB de pesos; com 20 usuários de 8 mil tokens, o projeto já passa de 120 GB de VRAM. Já cinco analistas trabalhando ao mesmo tempo com contratos de 128 mil tokens exigem 200 GiB só de KV cache, o que leva a um servidor com várias GPUs.

Dois pontos práticos:

- **O limite de contexto do modelo não é meta de configuração.** O Llama 3.1 aceita 128 mil tokens, mas se o caso de uso tem respostas com 6 a 8 mil tokens, limitar o contexto libera memória para mais usuários. No Qwen3-32B, o arquivo de configuração traz `max_position_embeddings` de 40.960.
- **O software de serviço muda a conta real.** O vLLM aloca o KV cache em blocos (PagedAttention), com desperdício de memória próximo de zero, e os autores relatam vazão de 2 a 4 vezes maior que sistemas anteriores com a mesma latência. A comparação entre motores está em [vLLM, SGLang ou TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

Em projetos de RAG, os trechos recuperados entram no prompt e empurram cada requisição para milhares de tokens; os números desse cenário estão em [RAG na empresa: qual infraestrutura é necessária](https://blog.tyar.com.br/rag-na-empresa-infraestrutura-necessaria/).

## KV cache em FP8: quando usar?

Quantizar os pesos do modelo não reduz o KV cache por si só; são configurações separadas. No vLLM, o parâmetro `kv_cache_dtype` aceita `fp8`, `fp8_e4m3` e `fp8_e5m2`, e a documentação descreve o ganho como mais tokens em memória, maior vazão e suporte a janelas de contexto maiores. Em números, FP8 usa 1 byte por elemento contra 2 do BF16: o Llama 3.1 70B cai de 320 para 160 KiB por token, e o cenário de 20 usuários × 8 mil tokens cai de 50 para 25 GiB.

Cuidados indicados na própria documentação:

- Sem calibração, as escalas ficam em 1,0. Para máxima precisão, a recomendação é estimar escalas com um conjunto de calibração (por exemplo, com o llm-compressor).
- Algumas camadas, como as de atenção com janela deslizante, são mais sensíveis e podem ser mantidas em precisão nativa com `--kv-cache-dtype-skip-layers`.
- Meça a qualidade com perguntas reais da empresa antes de colocar em produção.

A relação entre quantização de pesos, de ativações e de KV cache está detalhada em [quantização de LLM: FP8, INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

## KV cache offloading: RAM e NVMe ajudam?

Quando o KV cache não cabe na GPU, ferramentas de *offloading* movem blocos para camadas mais baratas. O KVBM do NVIDIA Dynamo trabalha com GPU HBM, DRAM do host, DRAM remota e SSD local, além de sistemas de arquivos e object storage, e funciona com vLLM e TensorRT-LLM. O LMCache, integrado ao vLLM pela interface de conectores, oferece armazenamento em vários níveis (RAM, disco local, Redis, GPUDirect Storage).

A NVIDIA resume quando isso compensa: o offload é mais eficaz quando o KV cache excede a memória da GPU e o reaproveitamento do cache supera o custo de transferir os dados. Casos típicos:

- Conversas longas com muitos turnos, em que o histórico seria recalculado a cada pergunta.
- Muitos usuários com o mesmo prefixo (prompt de sistema longo, mesmo manual ou mesma base de código).
- Ambientes com memória de GPU ou orçamento limitados.

Em testes divulgados por parceiros da NVIDIA, um storage WEKA chegou a 270 GB/s de leitura em um DGX com oito H100, e uma solução VAST com GPUDirect Storage entregou 35 GB/s a uma única H100. São números de fornecedor, mas mostram o requisito: o offload só ajuda se RAM, NVMe e rede tiverem banda para devolver o cache mais rápido do que a GPU levaria para recalculá-lo. Isso muda a especificação do servidor, com mais RAM por GPU e SSDs NVMe enterprise; o tema está em [CPU e memória RAM para servidor de IA](https://blog.tyar.com.br/cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar/).

## Exemplos de dimensionamento

Pontos de partida, a validar com testes de carga:

| Caso | Modelo e contexto | KV cache estimado | Configuração inicial |
|---|---|---|---|
| Chatbot interno, 30 simultâneos, ~4 mil tokens | Qwen3-32B, KV em FP8 | ~15 GiB | 1 GPU de 96 GB com pesos em FP8 |
| Assistente com RAG, 20 simultâneos, ~8 mil tokens | Llama 3.1 70B FP8, KV em FP8 | ~25 GiB | 1 GPU de 141 GB ou 2 GPUs de 96 GB |
| Análise de contratos, 5 simultâneos, 128 mil tokens | Llama 3.1 70B FP8, KV em FP8 | ~100 GiB | 2 a 4 GPUs de 96 a 141 GB, RAM e NVMe para offload |

Para traduzir isso em usuários por GPU, veja [chatbot interno com IA: quantos usuários por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/). Para provas de conceito e equipes de ciência de dados que testam modelos localmente, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 48 ou 96 GB permite medir o consumo real de KV cache antes de comprar o servidor de produção.

## Erros comuns

- **Dimensionar só pelos pesos.** Um modelo que "cabe" na GPU pode atender só um ou dois usuários com contexto longo.
- **Deixar o contexto máximo no limite do modelo.** Reserva memória que o caso de uso nunca usa.
- **Achar que pesos em FP8 resolvem o KV cache.** É preciso ativar o KV cache em FP8 separadamente.
- **Ativar offload sem banda.** RAM insuficiente ou SSD lento transformam o offload em latência.
- **Ignorar a arquitetura de atenção.** GQA e MLA mudam o KV cache por token em várias vezes entre modelos do mesmo porte.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU para IA partindo da carga real: modelo, janela de contexto, usuários simultâneos e metas de latência. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA com múltiplas GPUs](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [vLLM – Quantized KV Cache](https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/)
- [Kwon et al. – Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
- [NVIDIA – How to Reduce KV Cache Bottlenecks with NVIDIA Dynamo](https://developer.nvidia.com/blog/how-to-reduce-kv-cache-bottlenecks-with-nvidia-dynamo)
- [NVIDIA Dynamo – KVBM Overview](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/kvbm/overview)
- [NVIDIA Dynamo – KV Cache Offloading (vLLM)](https://docs.nvidia.com/dynamo/knowledge-base/modular-components/backends/v-llm/kv-cache-offloading)
- [DeepSeek-AI – DeepSeek-V2 (arXiv 2405.04434)](https://arxiv.org/abs/2405.04434)
- [Qwen3-32B – config.json (Hugging Face)](https://huggingface.co/Qwen/Qwen3-32B/blob/main/config.json)
- [Meta – Llama 3.1 70B Instruct (Hugging Face)](https://huggingface.co/meta-llama/Llama-3.1-70B-Instruct)
- [Meta – The Llama 3 Herd of Models (arXiv 2407.21783)](https://arxiv.org/abs/2407.21783)
