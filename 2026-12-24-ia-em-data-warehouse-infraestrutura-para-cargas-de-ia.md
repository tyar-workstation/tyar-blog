---
title: "IA em data warehouse: infraestrutura para cargas de IA"
slug: "ia-em-data-warehouse-infraestrutura-para-cargas-de-ia"
description: "Embeddings no SQL, busca vetorial, LLM sobre o banco e ETL com GPU: que hardware cada carga de IA no data warehouse exige e onde colocar a GPU."
date: "2026-12-24"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["data warehouse", "SQL Server 2025", "busca vetorial", "embeddings", "Polars GPU", "RAPIDS cuDF", "Oracle AI Vector Search"]
focus_keyword: "cargas de trabalho de ia em data warehouse"
link_terms: ["IA no data warehouse", "AI_GENERATE_EMBEDDINGS", "embeddings dentro do banco"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Preciso de GPU no servidor do banco de dados para usar IA no data warehouse?"
    a: "Normalmente não. No SQL Server 2025 o banco chama um modelo externo por endpoint REST (Ollama, OpenAI ou Azure OpenAI), então a GPU pode ficar num servidor de inferência separado, na mesma rede."
  - q: "O SQL Server 2025 tem busca vetorial nativa?"
    a: "Sim. O tipo de dado vector e as funções vetoriais são GA no SQL Server 2025; o índice vetorial baseado em DiskANN ainda estava em preview no SQL Server 2025 segundo a documentação da Microsoft."
  - q: "Quando a busca vetorial exata deixa de ser suficiente?"
    a: "A Microsoft recomenda busca exata (VECTOR_DISTANCE) para menos de 50 mil vetores, como regra geral. Acima disso, um índice aproximado passa a fazer diferença."
  - q: "GPU acelera ETL e preparação de dados para IA?"
    a: "Sim, em muitos casos. A NVIDIA relata até 13x de ganho do motor GPU do Polars (cuDF) sobre o Polars em CPU nas consultas mais pesadas do benchmark PDS-H, com GPU H100."
---

# IA em data warehouse: infraestrutura para cargas de IA

As cargas de trabalho de IA em data warehouse são basicamente quatro: gerar embeddings dos dados, fazer busca vetorial, consultar o banco com LLM e acelerar ETL e feature engineering. Só a última costuma pedir GPU perto dos dados; as outras funcionam melhor com um servidor de inferência separado, que o banco chama pela rede. O dimensionamento correto começa por separar o que é trabalho do banco e o que é trabalho da GPU.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- SQL Server 2025 e Oracle AI Database 26ai já têm tipo vetorial e funções de IA nativas; o banco vira parte da pipeline de IA.
- No SQL Server 2025, `AI_GENERATE_EMBEDDINGS` chama um modelo externo (Ollama, OpenAI, Azure OpenAI): a GPU fica num servidor de inferência, não no servidor do banco.
- O Oracle roda modelos ONNX dentro do banco, o que pesa na CPU e na RAM do próprio servidor de banco.
- Para ETL e preparação de dados, motores com GPU (RAPIDS cuDF, Polars GPU) têm ganhos relatados de até 13x sobre CPU.
- Separe três camadas: banco (CPU, RAM, NVMe), inferência (GPU e VRAM) e processamento analítico (GPU com bastante VRAM e storage rápido).

## Quais são as cargas de IA no data warehouse?

| Carga | O que faz | Onde roda | Recurso crítico |
|---|---|---|---|
| Geração de embeddings | Converte texto, descrições e tickets em vetores | Servidor de inferência (GPU) ou ONNX no banco | GPU/CPU, vazão em lote |
| Busca vetorial | Encontra registros semanticamente parecidos | Dentro do banco | RAM, CPU, NVMe |
| LLM sobre o banco (text-to-SQL, resumo) | Gera SQL ou resume resultados | Servidor de inferência | VRAM, banda de memória da GPU |
| ETL e feature engineering com GPU | Joins, groupby e agregações em TB de dados | Nó analítico com GPU | VRAM, storage NVMe, rede |
| Treino de modelos clássicos (XGBoost etc.) | Previsão, churn, risco | Nó analítico com GPU | VRAM, RAM do host |

Text-to-SQL já tem artigo próprio aqui no blog: veja [como consultar banco de dados com IA on-premise](https://blog.tyar.com.br/text-to-sql-on-premise-ia-consultar-banco-de-dados/). Abaixo o foco é no que muda na infraestrutura do data warehouse.

## Como o SQL Server 2025 integra IA ao banco?

O SQL Server 2025 trouxe o tipo `vector`, com cada elemento armazenado em ponto flutuante de precisão simples (4 bytes), e funções como `VECTOR_DISTANCE` (cosseno, euclidiana e produto escalar). Segundo a Microsoft, o tipo vetorial e as funções são GA no SQL Server 2025, enquanto o índice vetorial (baseado em DiskANN, de resultados aproximados) ainda estava em preview na versão on-premise.

A geração de embeddings é feita com `AI_GENERATE_EMBEDDINGS`, que usa um modelo definido com `CREATE EXTERNAL MODEL`. Esse modelo é um endpoint REST: Azure OpenAI, OpenAI, Ollama ou ONNX Runtime local. Na prática, para manter os dados dentro da empresa, o arranjo mais comum é:

1. Um servidor (ou workstation) com GPU rodando Ollama ou outro servidor de embeddings.
2. O SQL Server habilitado com `external rest endpoint enabled`.
3. Um modelo externo apontando para o endpoint `/api/embed` desse servidor, publicado em HTTPS (o exemplo da Redgate usa o Caddy como proxy).

Consequência para o hardware: o servidor do SQL Server não precisa de GPU. Ele continua sendo dimensionado por CPU, RAM e disco, como explicamos em [servidor para SQL Server: como dimensionar](https://blog.tyar.com.br/servidor-para-sql-server-como-dimensionar/). O que entra a mais é a coluna vetorial: um vetor de 1.536 dimensões em float32 ocupa cerca de 6 KB por linha (1.536 × 4 bytes), antes de índices. Em 10 milhões de linhas, são cerca de 61 GB só de vetores, o que afeta buffer pool, backup e storage.

## E o Oracle AI Database 26ai?

O Oracle seguiu outro caminho. O tipo `VECTOR` veio com o Oracle AI Database 26ai, e o banco implementa um runtime ONNX internamente: modelos de embedding compatíveis com ONNX podem ser importados e executados via SQL, sem servidor externo. Os exemplos da documentação incluem modelos de 384 dimensões (all-MiniLM-L6-v2) a 3.072 (text-embedding-3-large, via provedor externo).

Isso simplifica a arquitetura, mas transfere a carga de inferência para a CPU e a RAM do servidor do banco. Para carga inicial de milhões de documentos, vale considerar gerar os embeddings fora (em GPU) e só fazer a busca no banco. Para atualizações incrementais pequenas, rodar no banco costuma bastar.

## Quando o volume de vetores exige mais do banco?

A documentação da Microsoft recomenda busca exata com `VECTOR_DISTANCE` para menos de 50 mil vetores, como regra geral. Acima disso, o índice aproximado passa a fazer diferença em latência, e a conta muda: o índice precisa de RAM e de NVMe com boa latência de leitura aleatória.

Se o volume de vetores crescer para centenas de milhões, ou se várias aplicações de RAG consultarem a mesma base, um banco vetorial dedicado pode ser melhor que o data warehouse. Comparamos as opções em [banco de dados vetorial on-premise: como dimensionar](https://blog.tyar.com.br/banco-de-dados-vetorial-on-premise-como-dimensionar/).

## GPU acelera o ETL e a preparação de dados?

Sim, e é aqui que a GPU fica perto dos dados. O motor GPU do Polars, baseado no RAPIDS cuDF, executa consultas da API lazy do Polars na GPU e volta para a CPU de forma transparente quando a operação não é suportada. A NVIDIA relata ganhos de até 13x sobre o Polars em CPU, nas quatro melhores consultas de um conjunto de 22 do benchmark PDS-H (escala 80), com GPU H100 contra um Xeon W9-3495X. Os maiores ganhos aparecem em consultas com muitos joins e groupby complexos.

Para quem usa Spark, o caminho equivalente é o RAPIDS Accelerator, tratado em [Spark com GPU (RAPIDS): como dimensionar](https://blog.tyar.com.br/spark-com-gpu-rapids-como-dimensionar/). Em ambos os casos, os recursos críticos são VRAM (quanto da tabela cabe na GPU), storage NVMe local ou paralelo para alimentar a GPU e rede rápida entre o nó analítico e o data lake.

## Exemplo prático de dimensionamento

Cenário: empresa com data warehouse em SQL Server 2025, 20 milhões de registros de atendimento com texto livre, que quer busca semântica nos chamados e um assistente que gera SQL para analistas.

| Camada | Função | Configuração indicativa |
|---|---|---|
| Servidor de banco (existente) | SQL Server, coluna vetorial, busca | Ampliar RAM e NVMe para a coluna vetorial (~120 GB para 20 mi × 1.536 dim) |
| Servidor de inferência | Embeddings em lote + LLM para text-to-SQL | 1 a 2 GPUs com 48 GB ou mais de VRAM |
| Nó analítico (opcional) | ETL com Polars/Spark em GPU, treino de modelos | GPU com bastante VRAM, NVMe local, rede de 25 GbE ou mais |

A carga inicial de embeddings é um job em lote: roda uma vez, por horas, e depois só os registros novos são processados. Por isso o servidor de inferência pode ser compartilhado com o assistente de text-to-SQL e com outras aplicações. Para saber quanta GPU cada parte precisa, o raciocínio é o mesmo de [GPU para RAG: VRAM para embeddings, reranker e LLM](https://blog.tyar.com.br/gpu-para-rag-vram-embeddings-reranker-llm/).

Para times de dados que ainda estão na fase de prototipar consultas e modelos, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de bastante VRAM resolve a maior parte do trabalho antes de investir em servidor. Quando vários cientistas passam a disputar a mesma máquina, é hora de avaliar um [servidor GPU para data science](https://blog.tyar.com.br/servidor-gpu-para-data-science-quando-sair-da-workstation/).

## Erros comuns

- **Colocar GPU no servidor do banco sem necessidade.** No SQL Server 2025 a inferência é externa; a GPU no host do banco fica ociosa e complica licenciamento e manutenção.
- **Esquecer o tamanho da coluna vetorial.** Vetores em float32 multiplicam o tamanho das tabelas; refaça a conta de RAM, backup e storage antes de habilitar.
- **Gerar embeddings linha a linha na carga inicial.** Para milhões de registros, processe em lote no servidor de GPU e grave o resultado no banco.
- **Expor o endpoint de inferência sem HTTPS e autenticação.** O banco vai enviar dados de negócio para esse endpoint; trate-o como parte do perímetro do data warehouse.
- **Usar busca exata em base grande.** Acima de dezenas de milhares de vetores, planeje índice aproximado ou banco vetorial dedicado.

## Como a Tyar pode ajudar

A Tyar projeta a arquitetura completa: servidor de inferência com GPU para embeddings e LLM, ampliação do servidor de banco e nó analítico com GPU, com marcas homologadas e suporte pós-venda. Veja as configurações em [servidores para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e, para a camada de banco e storage, em [servidores corporativos](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Microsoft Learn: AI_GENERATE_EMBEDDINGS (Transact-SQL)](https://learn.microsoft.com/sql/t-sql/functions/ai-generate-embeddings-transact-sql)
- [Microsoft Learn: Vectors in SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/ai/vectors)
- [Redgate Simple Talk: How to call an Ollama-based embeddings model from SQL Server 2025](https://www.red-gate.com/simple-talk/databases/sql-server/how-to-call-an-ollama-based-ai-text-embeddings-model-from-sql-server-2025/)
- [Oracle: Overview of Oracle AI Vector Search (26ai)](https://docs.oracle.com/en/database/oracle/oracle-database/26/vecse/overview-ai-vector-search.html)
- [NVIDIA cuDF: Polars GPU engine](https://docs.nvidia.com/cudf/latest/cudf_polars/)
- [NVIDIA Developer Blog: Polars GPU engine powered by RAPIDS cuDF](https://developer.nvidia.com/blog/polars-gpu-engine-powered-by-rapids-cudf-now-available-in-open-beta/)
