---
title: "GPU para RAG: quanta VRAM para embeddings, reranker e LLM"
slug: "gpu-para-rag-vram-embeddings-reranker-llm"
description: "GPU para RAG: como somar a VRAM do LLM, do KV cache, do modelo de embeddings e do reranker, com contas práticas e quando separar em outras GPUs."
date: "2026-12-15"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["GPU para RAG", "VRAM", "reranker", "modelo de embeddings", "Qwen3-Embedding", "bge-reranker-v2-m3", "KV cache"]
focus_keyword: "gpu para rag"
link_terms: ["GPU para RAG", "VRAM para RAG", "reranker na GPU", "modelo de embeddings na GPU"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanta VRAM é necessária para rodar um RAG?"
    a: "Some quatro parcelas: pesos do LLM, KV cache das requisições simultâneas, modelo de embeddings e reranker. Um RAG com LLM de 8B em BF16, 20 consultas simultâneas de 6 mil tokens e embeddings e reranker de 0,6B fica na faixa de 35 a 40 GB, o que cabe numa GPU de 48 GB."
  - q: "O modelo de embeddings precisa de uma GPU separada?"
    a: "Não necessariamente. Modelos de 0,6B parâmetros ocupam cerca de 1,2 GB em FP16 e podem dividir a GPU com o LLM. GPU separada ou fatia MIG faz sentido quando a ingestão de documentos é grande e frequente ou quando o LLM já ocupa toda a memória."
  - q: "O reranker pesa muito na GPU?"
    a: "Em memória, pouco: o bge-reranker-v2-m3 tem 0,6B parâmetros. Em processamento, mais do que parece: cada pergunta reavalia dezenas de pares pergunta-trecho. Reordenar 50 trechos de 512 tokens equivale a processar cerca de 25 mil tokens por consulta."
  - q: "Posso rodar LLM, embeddings e reranker no mesmo vLLM?"
    a: "Cada modelo roda em uma instância própria. Várias instâncias de vLLM na mesma GPU funcionam, mas o parâmetro gpu_memory_utilization é um limite por instância que não considera a memória já usada pelas outras, então é preciso calcular a fatia de cada uma e iniciar os serviços em sequência."
---

# GPU para RAG: quanta VRAM para embeddings, reranker e LLM

A GPU para RAG precisa comportar quatro coisas ao mesmo tempo: os pesos do LLM, o KV cache das consultas simultâneas (que cresce com os trechos injetados no prompt), o modelo de embeddings e o reranker. O LLM e o KV cache respondem pela maior parte da VRAM; embeddings e reranker de 0,6B parâmetros ocupam pouco mais de 1 GB cada em FP16. Por isso, um RAG departamental com LLM de 8B cabe numa GPU de 48 GB, e um RAG com LLM de 70B pede mais de 110 GB de VRAM.

Este artigo detalha um capítulo do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- VRAM do RAG = pesos do LLM + KV cache × usuários simultâneos + embeddings + reranker + folga.
- Embeddings e reranker pequenos (0,6B) custam ~1,2 GB cada em FP16; versões de 8B custam ~16 GB.
- O KV cache é o que mais varia: no LLM de 8B são 128 KiB por token, no de 70B, 320 KiB.
- O reranker pesa mais em processamento do que em memória: cada pergunta reavalia dezenas de pares.
- Separe embeddings e reranker em outra GPU ou fatia MIG quando a ingestão for grande ou o LLM ocupar toda a memória.

## O que ocupa a VRAM em um RAG?

Na arquitetura de [RAG na empresa](https://blog.tyar.com.br/rag-na-empresa-infraestrutura-necessaria/), três modelos rodam na GPU e um componente roda fora dela:

| Componente | Função | Exemplo | VRAM típica |
|---|---|---|---|
| LLM | Redige a resposta | Llama 3.1 8B ou 70B, Qwen3 | Pesos: ~2 bytes por parâmetro em BF16, ~1 byte em FP8 |
| KV cache | Guarda o contexto de cada consulta | Pergunta + trechos recuperados | Depende de tokens × usuários simultâneos |
| Modelo de embeddings | Converte documentos e perguntas em vetores | BGE-M3, Qwen3-Embedding | 0,6B: ~1,2 GB · 8B: ~16 GB (FP16) |
| Reranker | Reordena os trechos encontrados | bge-reranker-v2-m3, Qwen3-Reranker | 0,6B: ~1,2 GB · 8B: ~16 GB (FP16) |
| Banco vetorial | Busca por similaridade | Qdrant, Milvus, pgvector | Normalmente roda em CPU e RAM |

A conta dos pesos é direta: parâmetros × bytes por parâmetro. O banco vetorial fica fora da GPU na maioria dos projetos; o dimensionamento dele está em [banco de dados vetorial on-premise](https://blog.tyar.com.br/banco-de-dados-vetorial-on-premise-como-dimensionar/).

## Qual modelo de embeddings escolher e quanto ele custa em GPU?

O tamanho do modelo de embeddings afeta duas coisas: a VRAM e a dimensão dos vetores, que define a RAM do banco vetorial.

| Modelo | Parâmetros | Dimensão do vetor | Contexto máximo | Pesos em FP16 (cálculo) |
|---|---|---|---|---|
| BGE-M3 | ~0,6B (mesma base do bge-reranker-v2-m3) | 1.024 | 8.192 tokens | ~1,2 GB |
| Qwen3-Embedding-0.6B | 0,6B | 1.024 | 32K tokens | ~1,2 GB |
| Qwen3-Embedding-4B | 4B | 2.560 | 32K tokens | ~8 GB |
| Qwen3-Embedding-8B | 8B | 4.096 | 32K tokens | ~16 GB |

Os dois modelos trabalham com mais de 100 idiomas, inclusive português. Segundo a equipe Qwen, o Qwen3-Embedding-8B ficou em 1º lugar no ranking multilíngue do MTEB em junho de 2025, com 70,58 pontos. O ganho de qualidade tem custo duplo: 16 GB de VRAM em vez de 1,2 GB e vetores de 4.096 dimensões, que ocupam quatro vezes a RAM de vetores de 1.024 no banco vetorial. A família Qwen3-Embedding suporta MRL (Matryoshka), o que permite truncar a dimensão do vetor e reduzir esse efeito; teste o recall antes de decidir.

Na consulta, o embedding processa só a pergunta e é rápido. O peso real aparece na **ingestão**: indexar 1 milhão de trechos de 500 tokens significa passar 500 milhões de tokens pelo modelo. Essa carga pode rodar fora do horário de pico na mesma GPU do LLM ou em uma GPU menor dedicada.

## Quanto o reranker exige da GPU?

O reranker é um cross-encoder: recebe a pergunta junto com cada trecho candidato e devolve uma nota de relevância. Em memória, é leve; o bge-reranker-v2-m3 tem 0,6B parâmetros e é derivado do BGE-M3. Em processamento, a conta é outra.

Exemplo (cálculo nosso): o banco vetorial devolve 50 candidatos e o reranker avalia cada par com até 512 tokens. São cerca de 25,6 mil tokens processados por pergunta, mais do que o próprio prompt que vai para o LLM (pergunta + 8 trechos ≈ 4 a 6 mil tokens). Com 20 perguntas simultâneas, o reranker concorre com o LLM pela capacidade de computação da GPU, e isso aparece como aumento no tempo até o primeiro token.

Rerankers maiores melhoram a precisão. Na tabela publicada pela equipe Qwen (subconjunto de recuperação multilíngue MMTEB-R), o Qwen3-Reranker-0.6B marcou 66,36, o 4B 72,74 e o 8B 72,94, contra 58,36 do bge-reranker-v2-m3. A diferença entre 4B e 8B é pequena, e o 4B ocupa metade da memória. Duas formas de reduzir o custo: diminuir o número de candidatos (20 a 30 em vez de 50) e usar FP16, que a BAAI indica que acelera o cálculo com pequena perda de desempenho.

## Como calcular a VRAM total do RAG?

Use esta soma:

**VRAM ≈ pesos do LLM + (KV por token × tokens por consulta × consultas simultâneas) + embeddings + reranker + 10% a 20% de folga**

O KV por token depende da arquitetura do modelo; a fórmula completa está em [KV cache e contexto longo](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/). Para os modelos mais usados em BF16: Llama 3.1 8B ≈ 128 KiB por token e Llama 3.1 70B ≈ 320 KiB por token.

### Exemplo 1: RAG departamental

LLM de 8B em BF16, 20 consultas simultâneas de 6 mil tokens, embeddings e reranker de 0,6B.

| Parcela | Conta | VRAM |
|---|---|---|
| Pesos do LLM | 8B × 2 bytes | ~16 GB |
| KV cache | 128 KiB × 6.000 × 20 | ~15,7 GB |
| Embeddings | 0,6B × 2 bytes | ~1,2 GB |
| Reranker | 0,6B × 2 bytes | ~1,2 GB |
| Folga (15%) | | ~5 GB |
| **Total** | | **~39 GB** |

Cabe numa GPU de 48 GB, como a L40S, com margem para crescer o contexto ou o número de usuários.

### Exemplo 2: RAG corporativo com LLM de 70B

LLM de 70B em FP8, 20 consultas simultâneas de 6 mil tokens, KV cache em BF16, Qwen3-Embedding-4B e Qwen3-Reranker-4B.

| Parcela | Conta | VRAM |
|---|---|---|
| Pesos do LLM | 70B × 1 byte | ~70 GB |
| KV cache | 320 KiB × 6.000 × 20 | ~39 GB |
| Embeddings | 4B × 2 bytes | ~8 GB |
| Reranker | 4B × 2 bytes | ~8 GB |
| Folga (15%) | | ~19 GB |
| **Total** | | **~144 GB** |

Aqui a recomendação é separar: duas GPUs de 96 GB para o LLM (com tensor parallelism) e embeddings e reranker em uma terceira GPU menor. Com isso, a ingestão de documentos não disputa memória nem computação com as respostas aos usuários. Para quem vai começar com piloto em uma estação de trabalho antes do servidor, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 96 GB roda o exemplo 1 e permite medir carga real.

## Na mesma GPU ou em GPUs separadas?

| Situação | Recomendação |
|---|---|
| Piloto, até ~20 usuários simultâneos, LLM até 32B quantizado | Tudo na mesma GPU, com memória reservada por serviço |
| Ingestão grande ou contínua (milhões de documentos, reindexação frequente) | Embeddings em GPU dedicada ou fatia MIG |
| LLM de 70B ou mais ocupando a VRAM disponível | Embeddings e reranker em outra GPU |
| Vários departamentos com SLAs diferentes | GPUs com MIG para isolar desempenho |

Na mesma GPU, há um detalhe operacional no vLLM: o parâmetro `gpu_memory_utilization` é um limite por instância e, segundo o fórum do projeto, o cálculo não considera a memória já usada por outras instâncias na mesma GPU. Isso causa erros de "No available memory for the cache blocks" quando os serviços sobem juntos. A solução é definir a fatia de cada modelo com base na conta acima e iniciar os serviços em sequência. O Ray Serve oferece alocação fracionária de GPU para vários modelos, mas a própria documentação afirma que o recurso ainda não foi amplamente testado em produção.

Para isolamento de hardware em GPUs compatíveis, o [MIG da NVIDIA divide a GPU em instâncias independentes](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/), com memória e computação reservadas. Assim, um pico de ingestão não derruba a latência do chat.

## Erros comuns

- **Dimensionar só pelos pesos do LLM.** O KV cache de 20 consultas de RAG pode ocupar mais da metade da VRAM do modelo.
- **Escolher o maior modelo de embeddings sem medir.** Ele multiplica a VRAM e a RAM do banco vetorial; compare recall com seus documentos.
- **Reranquear candidatos demais.** Cada candidato extra adiciona centenas de tokens de processamento por pergunta.
- **Subir vários vLLM na mesma GPU sem planejar a memória.** O limite de cada instância não enxerga as outras.
- **Rodar a ingestão em massa no horário de pico.** Reindexar milhões de trechos concorre com os usuários pela GPU.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU para RAG, dimensionados a partir do volume de documentos, dos modelos escolhidos e do número de usuários simultâneos. São mais de 25 anos de experiência, mais de 3.600 projetos e consultoria desde o primeiro contato, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Qwen – Qwen3 Embedding: Advancing Text Embedding and Reranking Through Foundation Models](https://qwenlm.github.io/blog/qwen3-embedding)
- [Qwen3 Embedding (arXiv 2506.05176)](https://arxiv.org/abs/2506.05176v3)
- [BAAI – bge-reranker-v2-m3 (Hugging Face)](https://huggingface.co/BAAI/bge-reranker-v2-m3)
- [BAAI – BGE-M3 (Hugging Face)](https://huggingface.co/BAAI/bge-m3)
- [vLLM Forum – Multiple vLLM instances on one GPU](https://discuss.vllm.ai/t/does-vllm-support-deploy-multiple-docker-instance-on-one-gpu/657)
- [Ray Serve – Fractional GPU serving](https://docs.ray.io/en/latest/serve/llm/user-guides/fractional-gpu.html)
