---
title: "Text-to-SQL on-premise: hardware para a IA consultar seu banco"
slug: "text-to-sql-on-premise-ia-consultar-banco-de-dados"
description: "Quanto de GPU uma IA que transforma perguntas em SQL precisa on-premise: tamanho de modelo, VRAM, precisão no BIRD e como dimensionar o servidor."
date: "2026-12-14"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["text-to-SQL", "NL2SQL", "BIRD benchmark", "Qwen2.5-Coder", "Arctic-Text2SQL-R1", "LLM on-premise", "autocorreção de SQL"]
focus_keyword: "text-to-sql on-premise"
link_terms: ["text-to-SQL", "IA para consultar banco de dados", "NL2SQL on-premise", "perguntas em linguagem natural ao banco"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Que tamanho de modelo preciso para text-to-SQL on-premise?"
    a: "Modelos de 7B a 32B parâmetros especializados em código ou SQL já entregam bons resultados. No benchmark BIRD, o Arctic-Text2SQL-R1 de 7B chegou a 68,47% de acerto e o de 32B a 71,83%, enquanto o Qwen2.5-Coder genérico de 32B ficou em 54,89% sem ajuste."
  - q: "Uma GPU de 48 GB basta para text-to-SQL?"
    a: "Para modelos de 7B e 14B em 16 bits, sim: um estudo de 2026 rodou o Qwen2.5-Coder 7B e 14B em uma L40S de 48 GB com vLLM. O modelo de 32B em 16 bits ocupa cerca de 64 GB só de pesos e foi servido em uma GPU de 80 GB; com quantização FP8 ele cabe em 48 GB."
  - q: "Qual técnica mais melhora a precisão do SQL gerado?"
    a: "A autocorreção: executar a consulta e, se der erro, devolver a mensagem ao modelo para corrigir. No estudo com o BIRD, foi a única técnica com ganho consistente, de 1,2 a 4,4 pontos, ao custo de 1,1 a 1,9 vez mais tokens. Schema linking simples e self-consistency não melhoraram o resultado."
  - q: "Por que rodar text-to-SQL on-premise em vez de usar uma API?"
    a: "Porque o modelo precisa ver o esquema do banco e, muitas vezes, amostras e resultados das consultas, que podem conter dados pessoais ou estratégicos. Rodando localmente, nenhum desses dados sai da empresa, o que simplifica a conformidade com a LGPD."
---

# Text-to-SQL on-premise: hardware para a IA consultar seu banco

Para colocar uma IA que transforma perguntas em linguagem natural em consultas SQL (text-to-SQL) rodando dentro da empresa, um servidor com uma GPU de 48 GB já atende modelos de 7B a 14B parâmetros em 16 bits, e uma GPU de 80 a 96 GB (ou 48 GB com quantização FP8) atende modelos de 32B. O que mais pesa na qualidade não é o tamanho bruto do modelo, e sim usar um modelo treinado para SQL e um ciclo de execução e autocorreção da consulta.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- No benchmark BIRD, modelos especializados de 7B a 32B (Arctic-Text2SQL-R1) chegaram a 68,47% a 71,83% de acerto, contra 54,89% do Qwen2.5-Coder de 32B genérico.
- Um estudo de 2026 com modelos abertos rodou 7B e 14B em uma única L40S de 48 GB e o 32B em uma A100 de 80 GB, todos em 16 bits com vLLM.
- Executar a consulta e devolver o erro ao modelo (autocorreção) foi a única técnica com ganho consistente: de 1,2 a 4,4 pontos.
- A latência típica é de segundos por pergunta (p95 de 7,3 s a 10,6 s para o modelo de 32B no estudo), adequada para BI conversacional, não para consultas em tempo real.
- Rodar localmente mantém esquema, amostras e resultados dentro da empresa, ponto central para LGPD.

## O que é text-to-SQL e por que levar para dentro da empresa?

Text-to-SQL (ou NL2SQL) é o uso de um LLM para converter uma pergunta como "qual foi o faturamento por região no último trimestre?" em uma consulta SQL, executá-la no banco e devolver o resultado. É uma das aplicações de IA generativa mais procuradas por áreas de negócio, porque reduz a dependência do time de dados para perguntas do dia a dia.

Diferente de um [RAG sobre documentos](https://blog.tyar.com.br/rag-na-empresa-infraestrutura-necessaria/), aqui o modelo não lê textos: ele recebe o esquema das tabelas (nomes, colunas, tipos, relacionamentos), às vezes linhas de exemplo, e gera código. Isso significa que o prompt carrega a estrutura do seu ERP, CRM ou data warehouse, e o resultado da consulta pode conter dados de clientes. Por isso muitas empresas preferem servir o modelo on-premise; os aspectos legais estão em [LLM on-premise e LGPD: dados sensíveis](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

## Quão bem os modelos abertos acertam o SQL?

A referência mais usada é o BIRD, benchmark com 12.751 pares de pergunta e SQL sobre 95 bancos de dados reais (33,4 GB no total) de 37 domínios profissionais. Nele, um especialista humano com acesso ao conhecimento do domínio acerta 92,96%. Quando o benchmark foi publicado, em 2023, o melhor resultado era o GPT-4, com 54,89%.

Hoje, modelos abertos e pequenos superam esse número. A tabela reúne dois conjuntos de resultados:

| Modelo | Parâmetros | Acerto (EX) no BIRD | Conjunto | Observação |
|---|---|---|---|---|
| CodeLlama-Instruct | 13B | 26,27% | dev | Geração antiga, sem ajuste |
| Llama-3.1 | 8B | 37,09% | dev | FP8, via API |
| Qwen2.5-Coder-Instruct | 7B | 42,63% | dev | 16 bits, self-hosted |
| Qwen2.5-Coder-Instruct | 14B | 52,02% | dev | 16 bits, self-hosted |
| Llama-3.3 | 70B | 54,69% | dev | FP8, via API |
| Qwen2.5-Coder-Instruct | 32B | 54,89% | dev | 16 bits, self-hosted |
| Arctic-Text2SQL-R1 | 7B | 68,47% | test | Ajustado para SQL com RL |
| Arctic-Text2SQL-R1 | 14B | 70,04% | test | Ajustado para SQL com RL |
| Arctic-Text2SQL-R1 | 32B | 71,83% | test | Ajustado para SQL com RL |

Fontes: estudo "How far do on-premises open LLMs get on Text-to-SQL?" (2026, conjunto dev, zero-shot) e Snowflake (2025, conjunto test). Como os conjuntos são diferentes, compare as linhas de cada bloco entre si, não os blocos.

Duas conclusões práticas saem dessa tabela. Primeiro, entre modelos genéricos, o salto de 7B para 14B é grande (cerca de 9 pontos) e o de 14B para 32B é pequeno (menos de 3 pontos); o Llama de 70B não superou o Qwen2.5-Coder de 32B. Segundo, o ajuste específico para SQL vale mais do que parâmetros: segundo a Snowflake, o Arctic-Text2SQL-R1 de 7B empata com um modelo de 70B anterior, com um décimo do tamanho.

## Quanto de GPU cada tamanho de modelo exige?

A conta de memória começa pelos pesos: em 16 bits, cada bilhão de parâmetros ocupa cerca de 2 GB; em FP8, cerca de 1 GB. Sobre isso entra o KV cache, que cresce com o tamanho do prompt (e esquemas grandes geram prompts longos) e com o número de usuários simultâneos. O método completo está em [quantização de LLM: FP8, INT4 e memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

| Tamanho do modelo | Pesos em 16 bits | Pesos em FP8 | GPU usada no estudo de 2026 | Configuração típica |
|---|---|---|---|---|
| 7B | ~14 GB | ~7 GB | 1× L40S 48 GB | 1 GPU de 24 a 48 GB |
| 14B | ~28 GB | ~14 GB | 1× L40S 48 GB | 1 GPU de 48 GB |
| 32B | ~64 GB | ~32 GB | 1× A100 80 GB | 1 GPU de 80 a 96 GB, ou 48 GB em FP8 |
| 70B | ~140 GB | ~70 GB | (via API, FP8) | 2 GPUs de 80 a 96 GB ou mais |

O mesmo estudo traz um dado útil sobre quantização: a penalidade de cerca de 13 pontos que a primeira versão atribuía ao FP8 foi retirada na revisão, e a diferença aparente entre provedores vinha principalmente de um defeito de saída (espaços removidos ao lado de números), não da precisão numérica. Ou seja, FP8 é uma opção razoável para caber um modelo de 32B em uma GPU de 48 GB, desde que você valide com suas próprias consultas.

Para comparar as GPUs de 48 e 96 GB mais usadas nesse porte de projeto, veja [NVIDIA L40S ou RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/).

## Quais técnicas melhoram o resultado e quanto custam em hardware?

O estudo de 2026 testou, em modelos abertos rodando localmente, as técnicas mais citadas em artigos de text-to-SQL:

| Técnica | Como funciona | Ganho medido no BIRD dev | Custo |
|---|---|---|---|
| Autocorreção | Executa o SQL; se der erro, devolve a mensagem ao modelo (até 2 rodadas) | +1,2 a +4,4 pontos, único ganho consistente | 1,1 a 1,9× mais tokens |
| Schema linking lexical | Filtra tabelas por palavras da pergunta | De +0,85 a −4,24 pontos; nunca melhorou de forma significativa | Pouco |
| Schema linking por embeddings | Seleciona as 6 tabelas mais próximas | −0,39 ponto (não significativo) | Modelo de embeddings |
| Self-consistency | Gera 5 respostas e escolhe a mais votada | −0,07 ponto sobre a autocorreção | ~5× mais tokens |

A leitura para dimensionamento é direta: reserve capacidade para a autocorreção, que dobra no máximo o volume de tokens, e não planeje GPU para self-consistency sem antes provar ganho no seu banco. No modelo de 32B, a resposta média tinha 421 tokens e o p95 de latência foi de 7,3 s; com autocorreção, 472 tokens e p95 de 10,6 s.

Isso vale para esquemas do tamanho do BIRD. Em um data warehouse com centenas de tabelas, o esquema inteiro pode não caber no contexto, e algum tipo de seleção de tabelas (ou uma camada semântica com visões preparadas) volta a ser necessário. Nesse caso, o servidor também roda um modelo de embeddings e um índice vetorial, como descrito em [banco de dados vetorial on-premise: como dimensionar](https://blog.tyar.com.br/banco-de-dados-vetorial-on-premise-como-dimensionar/).

## Exemplos de dimensionamento

**Analistas de uma área (até ~20 usuários), banco com dezenas de tabelas.** Um modelo de 7B ou 14B ajustado para SQL, servido com vLLM em uma GPU de 48 GB, com autocorreção ativada. Cabe em um servidor 2U com uma GPU ou em uma [workstation para IA sob medida](https://workstations.tyar.com.br/) para piloto.

**BI conversacional para a empresa toda, vários bancos.** Modelo de 32B em FP8 ou 16 bits em GPU de 80 a 96 GB, ou dois servidores para redundância. Aqui o gargalo passa a ser concorrência: a conta de usuários simultâneos por GPU segue a mesma lógica de [chatbot interno: quantos usuários por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).

**Agente de dados que pesquisa, consulta e gera relatório.** Cada pergunta vira várias chamadas ao modelo e várias consultas ao banco. Planeje GPU para o volume de tokens multiplicado e leia [agentes de IA on-premise: infraestrutura e hardware](https://blog.tyar.com.br/agentes-de-ia-on-premise-infraestrutura-e-hardware/).

## Erros comuns

- **Apontar a IA para o banco de produção.** Consultas geradas por modelo podem ser pesadas; use uma réplica de leitura ou o data warehouse, com usuário somente leitura. Se a réplica for nova, dimensione-a como em [servidor para SQL Server: como dimensionar](https://blog.tyar.com.br/servidor-para-sql-server-como-dimensionar/).
- **Comprar GPU para um modelo de 70B por padrão.** No BIRD, o Llama-3.3-70B empatou com o Qwen2.5-Coder de 32B; modelos de 7B ajustados para SQL foram melhores que ambos.
- **Medir pelo benchmark e não pelo seu banco.** Monte um conjunto de 50 a 100 perguntas reais com o SQL correto e compare modelos antes de fechar o hardware.
- **Ignorar o tamanho do esquema.** Esquemas grandes aumentam o prompt, o KV cache e a latência; resolva com visões e camada semântica antes de comprar mais GPU.
- **Pular a autocorreção.** É a técnica de melhor custo-benefício medida e exige só acesso de execução ao banco.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations com GPU para IA, dimensionados pelo modelo, pelo número de usuários e pelo volume de consultas de cada projeto. São mais de 25 anos de experiência, mais de 3.600 projetos e consultoria desde o primeiro contato, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Beskorovainyi, V. – How far do on-premises open LLMs get on Text-to-SQL? A cross-family size and technique frontier on BIRD (arXiv, 2026)](https://arxiv.org/abs/2606.29733)
- [Snowflake – Smaller Models, Smarter SQL: Arctic-Text2SQL-R1 Tops BIRD and Wins Broadly](https://www.snowflake.com/en/blog/engineering/arctic-text2sql-r1-sql-generation-benchmark/)
- [Li, J. et al. – Can LLM Already Serve as A Database Interface? A BIg Bench for Large-Scale Database Grounded Text-to-SQLs (BIRD, NeurIPS 2023)](https://arxiv.org/abs/2305.03111)
