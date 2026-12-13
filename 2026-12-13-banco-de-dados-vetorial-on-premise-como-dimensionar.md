---
title: "Banco de dados vetorial on-premise: como dimensionar o servidor"
slug: "banco-de-dados-vetorial-on-premise-como-dimensionar"
description: "Quanta RAM, CPU, disco e GPU um banco vetorial on-premise (Qdrant, Milvus, pgvector) precisa para RAG: fórmulas, quantização e exemplos de cálculo."
date: "2026-12-13"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["banco de dados vetorial", "Qdrant", "Milvus", "pgvector", "HNSW", "quantização binária", "RAG"]
focus_keyword: "banco de dados vetorial on-premise"
link_terms: ["banco de dados vetorial", "dimensionar banco vetorial", "índice HNSW", "quantização binária de vetores"]
reading_time: 8
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanta memória RAM um banco de dados vetorial precisa?"
    a: "Pela regra da documentação do Qdrant, vetores float32 pedem cerca de número de vetores × dimensões × 4 bytes × 1,5. Para 10 milhões de vetores de 1.024 dimensões, isso dá cerca de 61 GB de RAM, antes da folga recomendada de 20%."
  - q: "Banco de dados vetorial precisa de GPU?"
    a: "Na maioria dos projetos de RAG corporativo, não. O índice HNSW roda bem em CPU com o índice em RAM. GPU (por exemplo, o índice CAGRA no Milvus) compensa em buscas com lotes grandes, QPS muito alto ou reconstrução frequente de índices bilionários."
  - q: "pgvector serve para produção ou preciso de Qdrant ou Milvus?"
    a: "pgvector atende bem quando os dados já estão no PostgreSQL e o volume cabe na RAM de um servidor. O HNSW do pgvector indexa até 2.000 dimensões em vector e 4.000 em halfvec. Para centenas de milhões de vetores, sharding e camadas em disco, bancos dedicados como Qdrant e Milvus costumam ser mais simples de escalar."
  - q: "Quantização reduz quanto a memória dos vetores?"
    a: "Float16 (halfvec) reduz pela metade, quantização de 4 bits reduz cerca de 8 vezes e quantização binária reduz 32 vezes o tamanho de cada vetor. Para recuperar a qualidade, usa-se rescoring com os vetores originais guardados em SSD NVMe."
---

# Banco de dados vetorial on-premise: como dimensionar o servidor

Um banco de dados vetorial on-premise é dimensionado principalmente pela memória RAM: pela regra do Qdrant, cada vetor float32 ocupa dimensões × 4 bytes, mais cerca de 50% de sobrecarga de índice e metadados. Na prática, 10 milhões de trechos com embeddings de 1.024 dimensões pedem cerca de 61 GB de RAM, e com quantização esse número cai para poucos GB, desde que haja SSD NVMe rápido para os vetores originais. GPU raramente é obrigatória; ela entra quando o volume de consultas ou de reindexação é muito alto.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- RAM é o recurso crítico: estimativa base = vetores × dimensões × 4 bytes × 1,5 (float32), mais 20% de folga.
- Quantização muda o jogo: float16 corta 2x, 4 bits corta 8x e binária corta 32x; o rescoring recupera a precisão lendo os originais do disco.
- Vetores em disco exigem SSD local rápido: o Qdrant recomenda pelo menos 50 mil IOPS.
- CPU com muitos núcleos acelera a construção do índice HNSW; GPU (CAGRA no Milvus) só compensa em lotes grandes e alto QPS.
- pgvector atende bem até o volume caber na RAM de um servidor; acima disso, Qdrant ou Milvus com sharding.

## Onde o banco vetorial entra na arquitetura de RAG?

Em um sistema de [RAG na empresa](https://blog.tyar.com.br/rag-na-empresa-infraestrutura-necessaria/), os documentos são quebrados em trechos (chunks), cada trecho vira um vetor de embedding e esses vetores ficam num banco que responde à pergunta "quais trechos são mais parecidos com esta consulta?". O LLM só recebe os trechos encontrados.

Por isso o banco vetorial tem um perfil de hardware diferente do servidor de inferência: quem consome GPU é o LLM (e, em menor grau, o modelo de embedding); o banco vetorial consome sobretudo RAM, CPU e disco. O mesmo raciocínio aparece no nosso artigo sobre [CPU e memória RAM para servidor de IA](https://blog.tyar.com.br/cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar/).

## Quanta RAM um banco de dados vetorial precisa?

A documentação do Qdrant traz uma regra simples para vetores float32:

**RAM ≈ número de vetores × dimensões × 4 bytes × 1,5**

O fator 1,5 cobre metadados, índices, versões dos pontos e segmentos temporários. A página de capacity planning do Qdrant detalha a conta por estrutura (vetores, índice HNSW, payload, rastreador de IDs) e recomenda somar cerca de 20% de folga ao total de RAM e disco. No exemplo oficial, 1 milhão de vetores de 768 dimensões com HNSW em cache pedem 6,11 GB de RAM, ou 7,33 GB com folga.

Aplicando a regra de 1,5x a cenários comuns (cálculo nosso, float32, sem réplica):

| Cenário | Vetores | Dimensões | Vetores brutos | RAM estimada (×1,5) |
|---|---|---|---|---|
| Base de conhecimento de um departamento | 1 milhão | 1.024 | 4,1 GB | 6,1 GB |
| Documentação de empresa média | 5 milhões | 1.024 | 20,5 GB | 30,7 GB |
| Acervo jurídico ou de engenharia grande | 10 milhões | 1.024 | 41 GB | 61,4 GB |
| Catálogo em escala de internet | 100 milhões | 768 | 307 GB | 460,8 GB |

Dois pontos mudam bastante o resultado. Primeiro, o **fator de replicação**: com duas réplicas para alta disponibilidade, a memória dobra. Segundo, o **payload** (o texto do trecho e os metadados): o Qdrant estima o disco do payload como tamanho médio × 1,5, e, se ele for mantido em cache na RAM, o consumo de memória cresce na mesma proporção.

Como referência de escala, o Qdrant indica que um único nó "tipicamente chega ao teto por volta de 100 milhões de vetores"; acima disso, o caminho é distribuir em vários nós com sharding.

## Quantização: como reduzir a RAM sem perder qualidade?

A quantização guarda uma cópia compacta dos vetores para a busca e mantém os originais em disco para reordenar os melhores resultados (rescoring). Os fatores de compressão por vetor:

| Formato | Bytes por dimensão | Redução | RAM para 10 mi × 1.024 dims (só vetores) |
|---|---|---|---|
| float32 | 4 | 1x | 41 GB |
| float16 (halfvec no pgvector) | 2 | 2x | 20,5 GB |
| 4 bits | 0,5 | 8x | 5,1 GB |
| Binária (1 bit) | 0,125 | 32x | 1,3 GB |

E a qualidade? Num teste publicado pelo Qdrant com 4,6 milhões de documentos (embeddings de 384 dimensões), o float32 teve recall@10 de 0,957. A quantização binária sem rescoring caiu para 0,605, mas com rescoring e oversampling de 4 subiu para 0,988. Com 4 bits e rescoring, o recall chegou a 0,993.

No PostgreSQL, a AWS mostrou que quantização binária com pgvector reduz um vetor de 768 dimensões de 3.072 para 96 bytes (32x). Num conjunto de 100 milhões de vetores, o índice HNSW caiu de 367 GB para 38 GB e o tempo de construção caiu de 16,1 h para 1,1 h, com recall de 0,931 contra 0,965 do HNSW completo. O mesmo artigo alerta que, num conjunto de dados muito agrupado (Cohere 10M), a quantização binária não funcionou bem. Ou seja: teste com os seus embeddings antes de fechar o hardware.

## Qual disco usar quando os vetores não cabem na RAM?

Quando os vetores originais ficam em disco (memory-mapped) e só a cópia quantizada fica fixa na RAM, a latência passa a depender do SSD. O Qdrant recomenda **SSD local com pelo menos 50 mil IOPS** e mostra, em benchmark, que um disco de rede com cerca de 6.400 IOPS foi lento demais. Outra regra prática do Qdrant: se você guarda na RAM metade dos vetores, a latência de busca aproximadamente dobra.

Na prática, isso significa SSD NVMe enterprise local, não storage de rede compartilhado, para os segmentos de vetores. Veja as diferenças de formato no artigo sobre [SSD NVMe enterprise U.2, U.3 ou E3.S](https://blog.tyar.com.br/ssd-nvme-enterprise-u2-u3-ou-e3s/).

## Banco de dados vetorial precisa de GPU?

Na maioria dos projetos de RAG corporativo, não. O índice HNSW é feito para CPU e responde em milissegundos quando está em RAM. A GPU entra em dois casos:

- **Busca em lote e QPS muito alto.** O Milvus suporta o índice CAGRA, da NVIDIA, que roda na GPU. Segundo a Zilliz, a vantagem cresce com lotes maiores de consultas, mas a própria empresa reconhece que eficiência em lotes pequenos e custo dos índices em GPU ainda são desafios.
- **Construção e reconstrução de índices grandes.** A Zilliz cita construção cerca de 10 vezes mais rápida com CAGRA, útil quando a base é reindexada com frequência.

Onde a GPU é realmente necessária é na geração dos embeddings e no LLM. Para ingestão em massa (milhões de documentos de uma vez), vale uma GPU para o modelo de embedding, que pode ser a mesma do servidor de inferência fora do horário de pico.

## Qdrant, Milvus ou pgvector: qual escolher?

| Critério | pgvector | Qdrant | Milvus |
|---|---|---|---|
| Melhor encaixe | Dados já no PostgreSQL, volume moderado | RAG dedicado, filtros por payload | Escala muito grande, opção de GPU |
| Limite de dimensões no índice HNSW | 2.000 (vector), 4.000 (halfvec) | Não é o gargalo usual | Não é o gargalo usual |
| Camadas RAM/disco | Depende do shared_buffers | Cold, cached e pinned por estrutura | Índices em memória, disco ou GPU |
| Escala horizontal | Limitada (um servidor) | Sharding e réplicas | Distribuído por natureza |

No pgvector, a documentação avisa que o índice HNSW é construído muito mais rápido quando o grafo cabe em `maintenance_work_mem`; se não couber, aparece o aviso de que a construção vai levar significativamente mais tempo. Não defina esse valor tão alto que esgote a memória do servidor. A AWS recomenda manter o índice quantizado em no máximo 50% a 60% do `shared_buffers`.

## Exemplos de dimensionamento

**Chatbot interno com 2 milhões de trechos (1.024 dims), uma réplica.** Vetores float32: ~8,2 GB; com a regra de 1,5x e 20% de folga, cerca de 15 GB de RAM só para o banco. Cabe com folga num servidor de 64 GB junto com sistema e cache de payload, ou como serviço no mesmo servidor do LLM. CPU de 16 núcleos e SSD NVMe enterprise bastam.

**Acervo de 20 milhões de trechos (1.024 dims), duas réplicas.** Em float32, 20 mi × 1.024 × 4 × 1,5 ≈ 123 GB por réplica, ou ~246 GB no total, mais folga. Com quantização binária na RAM (~2,6 GB por réplica) e originais em NVMe, dois nós de 128 GB atendem com espaço para payload e crescimento. Esse desenho também ajuda em [alta disponibilidade para LLM on-premise](https://blog.tyar.com.br/alta-disponibilidade-llm-on-premise-redundancia/).

**Prova de conceito na mesa do cientista de dados.** Até alguns milhões de vetores rodam com folga numa estação com 128 GB de RAM e NVMe; dá para validar recall e chunking antes de comprar servidor. Se for o caso, monte uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com RAM e SSD pensados para isso.

## Erros comuns

- **Dimensionar pela GPU e esquecer a RAM.** O banco vetorial vive de memória; GPU sobrando não compensa índice paginando em disco.
- **Ignorar réplicas e payload.** Duas réplicas dobram a RAM; texto dos trechos em cache pode pesar mais que os vetores.
- **Usar storage de rede lento para vetores em disco.** Abaixo de dezenas de milhares de IOPS a latência explode.
- **Ativar quantização binária sem medir recall.** Funciona muito bem em vários conjuntos, mal em outros. Meça com perguntas reais, como em [quantização de LLM em FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/): menos memória, perda medida.
- **Escolher modelo de embedding sem pensar na dimensão.** 3.072 dimensões custam três vezes a memória de 1.024. Em pgvector, passam do limite do índice HNSW para vector.
- **Esquecer espaço para migração.** O Qdrant indica que snapshots e migrações pedem o dobro do disco da coleção.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores para RAG completos, do banco vetorial ao servidor de inferência com GPU, com marcas homologadas e consultoria desde o primeiro contato. São mais de 25 anos de experiência e mais de 3.600 projetos. Conheça nossas soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [Servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Qdrant: Capacity Planning](https://qdrant.tech/documentation/capacity-planning/)
- [Qdrant: When Your Collection Outgrows RAM](https://qdrant.tech/articles/when-your-collection-outgrows-ram/)
- [Zilliz: Milvus 2.4 Unveils CAGRA](https://zilliz.com/blog/Milvus-introduces-GPU-index-CAGRA)
- [AWS: Scale pgvector with binary quantization on Amazon Aurora PostgreSQL](https://aws.amazon.com/blogs/database/scale-pgvector-with-binary-quantization-on-amazon-aurora-postgresql/)
- [pgvector (GitHub)](https://github.com/pgvector/pgvector)
