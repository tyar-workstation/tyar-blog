---
title: "LLM em português on-premise: modelos e hardware necessário"
slug: "llm-em-portugues-on-premise-modelos-e-hardware"
description: "Quais LLMs abertos funcionam bem em português (GAIA, Tucano 2, Amadeus-Verbo, Qwen3, Gemma 3) e quanta VRAM e GPU cada um exige para rodar na empresa."
date: "2026-12-30"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["LLM em português", "GAIA", "Tucano 2", "Amadeus-Verbo", "Qwen3", "Gemma 3", "VRAM"]
focus_keyword: "llm em português"
link_terms: ["LLM em português", "modelo brasileiro de IA", "GAIA Gemma 3"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Existe LLM brasileiro de código aberto para rodar on-premise?"
    a: "Sim. GAIA (4B, baseado no Gemma 3, CEIA-UFG e parceiros), a família Tucano 2 (0,5B a 3,7B, Apache 2.0) e a família Amadeus-Verbo (0,5B a 72B, baseada em Qwen2.5) têm pesos publicados no Hugging Face e rodam em servidor próprio."
  - q: "Preciso de um modelo treinado em português ou um modelo multilíngue resolve?"
    a: "Para a maioria dos usos corporativos, um modelo multilíngue grande (Qwen3, Gemma 3) já atende bem. Modelos adaptados ao português fazem mais sentido em modelos pequenos, em hardware limitado ou quando o texto tem muito vocabulário e contexto brasileiro."
  - q: "Quanta VRAM um LLM em português de 4B parâmetros precisa?"
    a: "Os pesos de um modelo de 4B em BF16 ocupam cerca de 8 GB (4 bilhões x 2 bytes), mais a memória do KV cache, que cresce com contexto e usuários simultâneos. Uma GPU de 16 a 24 GB costuma ser suficiente para um piloto."
  - q: "Como avaliar se o modelo responde bem em português?"
    a: "Use benchmarks em português, como ENEM, BLUEX e OAB, e principalmente um conjunto de perguntas reais da própria empresa, comparando dois ou três modelos no mesmo hardware antes de comprar."
---

# LLM em português on-premise: quais modelos rodar e que hardware usar

Para rodar um LLM em português dentro da empresa, há dois caminhos: usar um modelo multilíngue grande e aberto (Qwen3, Gemma 3), que já entende bem o português, ou um modelo adaptado ao português brasileiro, como GAIA, Tucano 2 ou Amadeus-Verbo. O hardware depende do tamanho do modelo: de uma GPU de 16 a 24 GB para modelos de 4B até servidores com várias GPUs para modelos acima de 30B.

Este artigo faz parte do [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Modelos brasileiros abertos existem e são pequenos:** GAIA tem 4B parâmetros; Tucano 2 vai de 0,5B a 3,7B; Amadeus-Verbo vai de 0,5B a 72B.
- **Multilíngues grandes são o ponto de partida:** Qwen3 foi treinado em 119 idiomas e dialetos (português incluído) e o Gemma 3 tem suporte pré-treinado a mais de 140 idiomas.
- **A VRAM segue o tamanho do modelo:** pesos em BF16 ocupam cerca de 2 bytes por parâmetro; em INT4, cerca de 0,5 byte.
- **Teste antes de comprar:** compare modelos com perguntas reais da empresa e benchmarks em português (ENEM, BLUEX, OAB).

## Por que se preocupar com o idioma do modelo?

A maior parte dos LLMs abertos é treinada com predominância de inglês. Isso aparece em três pontos práticos: respostas com construções traduzidas, erros em termos jurídicos, fiscais ou regionais e maior consumo de tokens, porque o tokenizador foi feito para outro idioma. O Tucano 2, por exemplo, troca o vocabulário do Qwen3 por um tokenizador de 49 mil tokens feito para o português justamente para representar o texto com mais eficiência.

Para quem roda o modelo no próprio servidor, isso vira custo de hardware: mais tokens por resposta significa mais tempo de GPU e mais memória de KV cache por usuário.

## Quais LLMs em português existem com pesos abertos?

O levantamento do grupo KEML da USP lista dezenas de modelos com pelo menos 1B de parâmetros para português brasileiro e europeu. Os mais relevantes para uso corporativo hoje:

| Modelo | Tamanho | Base | Licença | Quem desenvolveu |
|---|---|---|---|---|
| GAIA (Gemma-3-Gaia-PT-BR-4b-it) | 4B | Gemma 3 4B | Gemma | ABRIA, CEIA-UFG, Nama, Amadeus AI, com Google DeepMind |
| Tucano 2 (Base, Instruct, Think) | 0,5B a 3,7B | do zero (0,6B) e Qwen3 | Apache 2.0 | Polygl0t |
| Amadeus-Verbo | 0,5B a 72B | Qwen2.5 | Apache 2.0 (variantes FI) | Amadeus AI |
| Sabiá-7B | 7B | Llama 1 | Licença LLaMA | Maritaca AI |
| Bode | 7B e 13B | Llama 2 | MIT | Recogna |

Alguns nomes conhecidos não são opção on-premise: Sabiá-3 e Sabiá-3.1 (Maritaca) e Amazônia IA são proprietários, sem pesos publicados, acessíveis só por API ou chat.

Antes de colocar qualquer um deles em produção, confira os termos de uso; os detalhes estão no artigo sobre [licença de LLM open source para uso comercial](https://blog.tyar.com.br/licenca-de-llm-open-source-uso-comercial/).

### GAIA

O GAIA partiu do Gemma 3 4B e passou por pré-treinamento contínuo com cerca de 13 bilhões de tokens em português, em GPUs H100. A capacidade de seguir instruções foi recuperada por mescla de pesos, sem ajuste supervisionado. No cartão do modelo, ele marca 0,700 no ENEM 2024 contra 0,656 do Gemma 3 4B original, mas fica ligeiramente atrás no BLUEX (0,658 contra 0,663) e na OAB (0,442 contra 0,450). Ou seja: ganho real em conteúdo brasileiro geral, sem milagre em tarefas especializadas.

### Tucano 2

Família lançada em março de 2026, com versões Base, Instruct e Think (que raciocina em português). O modelo de 0,6B foi treinado do zero com cerca de 408 bilhões de tokens; os maiores são Qwen3 adaptados com 50 a 100 bilhões de tokens do corpus GigaVerbo-v2. Pelas avaliações dos autores, o Tucano2-qwen-3.7-Base supera o Qwen3-4B-Base e o Qwen2.5-7B no agregado de benchmarks em português.

### Amadeus-Verbo

É a família que cobre os tamanhos maiores: de 0,5B a 72B, sobre o Qwen2.5. A versão de 14B (14,7B parâmetros) foi ajustada com um conjunto de 600 mil instruções e aceita contexto de 131.072 tokens.

## Modelo brasileiro ou multilíngue grande: qual escolher?

Os modelos adaptados ao português são, em sua maioria, pequenos. Um modelo multilíngue maior costuma superar um modelo menor especializado em raciocínio e em tarefas complexas, mesmo em português. A regra prática:

| Situação | Melhor ponto de partida |
|---|---|
| Chatbot interno, RAG em documentos, resumos | Multilíngue de 14B a 32B (Qwen3, Gemma 3 27B) ou Amadeus-Verbo 14B/32B |
| Hardware limitado, edge, notebook ou estação | GAIA 4B ou Tucano 2 (até 3,7B) |
| Classificação e extração em alto volume | Modelo pequeno em português, ajustado com dados da empresa |
| Raciocínio complexo, código, agentes | Multilíngue grande (Qwen3-235B-A22B, 32B) |

Os requisitos dos multilíngues mais usados estão em [requisitos de hardware de gpt-oss, Qwen3 e DeepSeek](https://blog.tyar.com.br/gpt-oss-qwen3-deepseek-requisitos-de-hardware/). Para quem vai ficar na faixa de até ~4B, vale ler sobre [small language models na empresa](https://blog.tyar.com.br/small-language-model-slm-na-empresa-hardware/).

## Quanta VRAM cada LLM em português precisa?

A conta básica dos pesos é número de parâmetros x bytes por parâmetro: 2 bytes em BF16/FP16, 1 byte em FP8/INT8 e cerca de 0,5 byte em INT4. Some a isso o KV cache, que cresce com o tamanho do contexto e com o número de usuários simultâneos. Os valores abaixo são estimativas só dos pesos:

| Modelo | Parâmetros | Pesos em BF16 | Pesos em INT4 | Configuração típica |
|---|---|---|---|---|
| Tucano2 3.7B | 3,7B | ~7,4 GB | ~1,9 GB | GPU de 12 a 16 GB, workstation |
| GAIA 4B | 4B | ~8 GB | ~2 GB | GPU de 16 a 24 GB |
| Amadeus-Verbo 14B | 14,7B | ~29 GB | ~7,4 GB | GPU de 48 GB (BF16) ou 24 GB (INT4) |
| Qwen3-32B / Amadeus-Verbo 32B | ~32B | ~64 GB | ~16 GB | GPU de 80 a 96 GB, ou duas de 48 GB |
| Amadeus-Verbo 72B | ~72B | ~144 GB | ~36 GB | Servidor com 2 a 4 GPUs |

Como a quantização afeta a qualidade, especialmente em idiomas fora do inglês, teste a versão quantizada no seu conteúdo. O artigo sobre [quantização FP8 e INT4 e memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/) detalha o que se ganha e o que se perde.

### Exemplo de dimensionamento

Um escritório quer um assistente em português para 30 usuários consultarem contratos via RAG. Um modelo de 14B em FP8 ocupa cerca de 15 GB de pesos; numa GPU de 48 GB sobram mais de 30 GB para KV cache, embeddings e reranker. Para um piloto com 5 usuários, um modelo de 4B como o GAIA cabe numa [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma GPU de 24 GB, o que permite validar a qualidade antes de investir em servidor.

## Como avaliar a qualidade em português

1. **Benchmarks públicos em português:** ENEM, BLUEX (vestibulares) e OAB aparecem nos cartões de vários modelos. Para português europeu, o leaderboard CLARIN-PT-LDB, da PORTULAN, avalia também cultura e salvaguardas.
2. **Conjunto próprio:** 50 a 100 perguntas reais, com respostas de referência escritas pela área de negócio.
3. **Mesmo hardware, mesma quantização:** compare os candidatos nas mesmas condições, medindo qualidade e tokens por segundo.

Esse teste é o núcleo de uma [prova de conceito de IA on-premise antes de comprar o servidor](https://blog.tyar.com.br/poc-de-ia-on-premise-como-fazer-antes-de-comprar-servidor/).

## Erros comuns

- **Escolher só pelo selo "brasileiro":** um modelo de 4B adaptado não substitui um de 32B em tarefas complexas.
- **Ignorar a licença:** a licença Gemma, a Apache 2.0 e a licença LLaMA têm regras diferentes.
- **Dimensionar só pelos pesos:** sem margem para KV cache, o servidor trava quando o número de usuários cresce.
- **Confiar em benchmark do próprio autor:** os números dos cartões de modelo são autodeclarados; valide com seus dados.
- **Confundir chatbot com modelo:** produtos como Amazônia IA ou Sabiá-3 não têm pesos para rodar on-premise.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations com GPU para rodar LLMs na empresa, do piloto com um modelo de 4B até servidores com várias GPUs para modelos de 70B. Com mais de 25 anos de experiência e mais de 3.600 projetos, a equipe ajuda a escolher o modelo, a quantização e o hardware certos para o seu volume de usuários. Conheça as soluções de [servidores para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Gemma-3-Gaia-PT-BR-4b-it, cartão do modelo (Hugging Face)](https://huggingface.co/CEIA-UFG/Gemma-3-Gaia-PT-BR-4b-it)
- [Introducing GAIA (Google DeepMind)](https://deepmind.google/models/gemma/gemmaverse/gaia/)
- [Building Tucano 2 (Hugging Face Blog)](https://huggingface.co/blog/Polygl0t/tucano2)
- [Tucano 2 Cool: Better Open Source LLMs for Portuguese (arXiv)](https://arxiv.org/abs/2603.03543)
- [Modelos de linguagem em português (KEML-USP)](https://sites.usp.br/keml/modelos-de-linguagem-em-portugues/)
- [Amadeus-Verbo Technical Report (arXiv)](https://arxiv.org/abs/2506.00019)
- [Amadeus-Verbo-FI-Qwen2.5-14B-PT-BR-Instruct (Hugging Face)](https://huggingface.co/amadeusai/Amadeus-Verbo-FI-Qwen2.5-14B-PT-BR-Instruct)
- [Qwen3: Think Deeper, Act Faster (Qwen)](https://qwenlm.github.io/blog/qwen3/)
- [Introducing Gemma 3 (Google)](https://blog.google/technology/developers/gemma-3/)
- [CLARIN-PT-LDB: An Open LLM Leaderboard for Portuguese (arXiv)](https://arxiv.org/abs/2603.12872)
- [GAIA, Amazônia e mais IAs generativas brasileiras (Canaltech)](https://canaltech.com.br/inteligencia-artificial/gaia-amazonia-e-mais-5-ias-generativas-brasileiras/)
