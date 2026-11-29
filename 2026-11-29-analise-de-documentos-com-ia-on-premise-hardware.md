---
title: "Análise de documentos com IA on-premise: hardware necessário"
slug: "analise-de-documentos-com-ia-on-premise-hardware"
description: "Como dimensionar GPU e servidor para análise de documentos com IA on-premise: OCR com VLM, Docling, DeepSeek-OCR, olmOCR, páginas por hora e exemplos."
date: "2026-11-29"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["análise de documentos com IA", "OCR com IA", "Docling", "DeepSeek-OCR", "olmOCR", "VLM", "extração de dados de PDF"]
focus_keyword: "análise de documentos com IA on-premise"
link_terms: ["análise de documentos com IA", "OCR com IA on-premise", "extração de dados de PDF"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual GPU é necessária para OCR com IA on-premise?"
    a: "Depende da ferramenta. O olmOCR, baseado em um VLM de 7B, pede GPU NVIDIA recente com pelo menos 12 GB e foi testado em RTX 4090, L40S, A100 e H100. Pipelines como o Docling rodam até em CPU, mas ficam várias vezes mais rápidos com GPU."
  - q: "Quantas páginas por hora um servidor com GPU processa?"
    a: "Nos testes publicados pelo Docling, uma RTX 5090 converteu 7,9 páginas por segundo em PDFs digitais sem OCR (cerca de 28 mil por hora) e 1,6 página por segundo com OCR. O DeepSeek-OCR declara mais de 200 mil páginas por dia em uma única A100-40G."
  - q: "Preciso de GPU para converter PDFs digitais?"
    a: "Nem sempre. PDFs com camada de texto podem ser convertidos em CPU: o relatório técnico do Docling mediu de 0,6 a 2,45 páginas por segundo em CPUs de 16 núcleos sem OCR. A GPU passa a ser essencial com documentos escaneados, tabelas complexas e modelos de visão e linguagem."
  - q: "Por que processar documentos com IA dentro da empresa?"
    a: "Contratos, laudos, notas fiscais e prontuários costumam conter dados pessoais e informações sigilosas. Rodar OCR e extração em servidores próprios mantém esses arquivos dentro da rede e facilita o controle exigido pela LGPD."
---

# Análise de documentos com IA on-premise: hardware necessário

A análise de documentos com IA on-premise usa GPUs da própria empresa para ler PDFs e imagens, extrair texto, tabelas e campos e entregar o resultado a sistemas ou a um LLM, sem enviar arquivos para fora. O hardware é dimensionado pelo volume de páginas por dia, pela proporção de documentos escaneados e pelo tipo de modelo: pipelines leves rodam em CPU ou em uma GPU de 12 a 32 GB, enquanto modelos de visão e linguagem (VLMs) e grandes volumes pedem servidores com GPUs de 48 GB ou mais.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O processamento tem etapas distintas: conversão do layout, OCR, extração de campos e, muitas vezes, indexação para RAG. Cada uma consome hardware de forma diferente.
- PDFs digitais (com texto selecionável) são baratos de processar; documentos escaneados e tabelas complexas são o que exige GPU.
- Referências públicas: Docling a 7,9 páginas/s em uma RTX 5090 sem OCR; DeepSeek-OCR com mais de 200 mil páginas/dia em uma A100-40G; olmOCR com no mínimo 12 GB de VRAM.
- Dimensione pelo pico (o acervo histórico a digitalizar) e pela carga diária, que costumam ser muito diferentes.
- Manter tudo on-premise simplifica a conformidade com a LGPD para contratos, laudos e documentos pessoais.

## O que é análise de documentos com IA, na prática?

É o que antes se chamava de captura ou IDP (processamento inteligente de documentos), agora com modelos de IA mais capazes. Um fluxo típico:

| Etapa | O que faz | Ferramentas abertas | Recurso crítico |
|---|---|---|---|
| Conversão de layout | Identifica títulos, parágrafos, tabelas e figuras | Docling, Marker | CPU ou GPU leve |
| OCR | Transforma imagem em texto | EasyOCR, DeepSeek-OCR, olmOCR | GPU (VRAM e vazão) |
| Extração de campos | Lê CNPJ, valores, datas, cláusulas | LLM ou VLM com prompt estruturado | GPU (VRAM) |
| Indexação / perguntas | Permite consultar o acervo em linguagem natural | Embeddings + banco vetorial + LLM | GPU, RAM e NVMe |

A última etapa é o RAG, detalhado em [RAG na empresa: qual infraestrutura é necessária](https://blog.tyar.com.br/rag-na-empresa-infraestrutura-necessaria/). Aqui o foco é a ingestão: transformar milhares ou milhões de páginas em dados utilizáveis.

## PDF digital ou escaneado: por que isso muda o hardware?

PDFs gerados por sistemas já têm a camada de texto. O trabalho é entender o layout, e isso roda razoavelmente em CPU. No relatório técnico do Docling, com OCR desligado e 16 threads, um Intel Xeon E5-2690 converteu 1,57 página/s e um Apple M3 Max, 2,45 páginas/s (backend pypdfium).

Documentos escaneados, fotos de celular e faxes exigem OCR. O mesmo relatório registra que o OCR em CPU (EasyOCR) pode levar "mais de 30 segundos por página" e que cada tabela leva de 2 a 6 segundos em CPU comum. Com um acervo de centenas de milhares de páginas, isso inviabiliza o projeto sem GPU.

Antes de orçar hardware, levante a proporção de escaneados no acervo. É o número que mais influencia o tamanho do servidor.

## Quais modelos são usados e quanto de GPU pedem?

| Ferramenta | Modelo | Requisito / referência publicada |
|---|---|---|
| Docling (pipeline padrão) | Modelos de layout e tabelas | Roda em CPU; GPU acelera várias vezes |
| Docling (pipeline VLM) | GraniteDocling 258M | Servido com vLLM; modelo pequeno, cabe em GPUs de consumo |
| olmOCR (Allen AI) | VLM de 7B, versão FP8 padrão | GPU NVIDIA recente com no mínimo 12 GB; testado em RTX 4090, L40S, A100, H100; 30 GB de disco |
| DeepSeek-OCR | Encoder de ~380M + decoder MoE de 3B (570M ativos) | Mais de 200 mil páginas/dia em uma A100-40G |

Dois pontos chamam atenção. Primeiro, os modelos de OCR com IA são pequenos se comparados aos LLMs de chat: cabem em uma única GPU. Segundo, o DeepSeek-OCR comprime a página em poucos tokens visuais (de 64 tokens no modo Tiny a 400 no modo Large). Segundo o artigo dos autores, quando o texto tem até 10 vezes mais tokens que a imagem, a precisão de OCR chega a 97%; com compressão de 20 vezes, cai para cerca de 60%. Ou seja, o modo de resolução escolhido é uma troca direta entre vazão e qualidade.

A versão FP8 do olmOCR é a padrão porque roda, nas palavras do projeto, "significativamente mais rápido". O efeito da quantização na memória e na qualidade está em [quantização de LLM: FP8, INT4 e memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

## Quantas páginas por hora uma GPU processa?

A documentação do Docling publica testes em GPU com um PDF de 192 páginas e com o conjunto ViDoRe V3 HR (1.110 páginas escaneadas em alta resolução):

| Pipeline | NVIDIA L40S 48 GB | RTX 5090 | RTX 5070 | Só CPU (16 threads) |
|---|---|---|---|---|
| Padrão, sem OCR (PDF digital) | 3,1 páginas/s | 7,9 páginas/s | 4,2 páginas/s | 1,2 a 1,5 página/s |
| Padrão, com OCR (escaneados) | — | 1,6 página/s | 1,1 página/s | — |
| VLM GraniteDocling (PDF digital) | 2,4 páginas/s | 3,8 páginas/s | 2,0 páginas/s | — |

Convertendo para horas, uma GPU como a RTX 5090 processa cerca de 28 mil páginas digitais por hora, ou cerca de 5,7 mil páginas escaneadas por hora com OCR. O DeepSeek-OCR, com 200 mil páginas/dia em uma A100-40G, equivale a pouco mais de 2 páginas por segundo de forma contínua.

Esses números são de referência. Resolução das imagens, número de tabelas por página, concorrência configurada no vLLM e a etapa de extração por LLM, que vem depois, mudam o resultado. Rode um piloto com uma amostra representativa do seu acervo.

## Exemplos de dimensionamento

Os cenários abaixo são pontos de partida para validar em piloto:

| Cenário | Volume | Configuração inicial |
|---|---|---|
| Departamento jurídico ou financeiro | Até alguns milhares de páginas/dia, maioria digital | 1 [workstation para IA sob medida](https://workstations.tyar.com.br/) com 1 GPU de 24 a 32 GB, 64 a 128 GB de RAM e NVMe |
| Digitalização de acervo histórico | 1 milhão de páginas escaneadas em poucas semanas | Servidor com 2 a 4 GPUs de 48 GB ou mais, processando em lote 24 horas por dia |
| Fluxo contínuo + consulta via LLM | Dezenas de milhares de páginas/dia, extração de campos e RAG | Servidor com GPUs de 48 a 96 GB separadas por função: OCR em uma, LLM de extração e consulta em outra |

Uma conta rápida para o acervo: a 200 mil páginas/dia por GPU (referência do DeepSeek-OCR), 1 milhão de páginas leva cerca de 5 dias em uma GPU, ou pouco mais de 1 dia com quatro. Se a qualidade exigir um modo de maior resolução ou um VLM maior, a vazão cai e o prazo cresce.

Não esqueça o servidor de inferência: para muitas páginas em paralelo, o vLLM atende com batching contínuo (o próprio Docling usa vLLM com concorrência de 64 requisições no exemplo de VLM). A comparação com alternativas está em [vLLM ou Ollama: qual usar para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

### E o storage?

Um acervo de imagens escaneadas ocupa muito mais que o texto extraído. Mantenha os originais em storage com redundância e use NVMe local como área de trabalho durante o processamento, para que a GPU não fique esperando leitura de disco. Os critérios de capacidade e desempenho estão em [storage para IA: como dimensionar](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).

## Análise de documentos e LGPD

Notas fiscais, contratos de trabalho, laudos médicos e documentos de identidade estão entre os arquivos mais sensíveis de uma empresa. Processar tudo em infraestrutura própria evita a transferência para terceiros e facilita o controle de acesso, retenção e auditoria. Os cuidados estão em [LLM on-premise e LGPD: dados sensíveis](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

## Erros comuns

- **Orçar pelo LLM e esquecer o OCR.** Em acervos escaneados, a etapa de OCR consome a maior parte do tempo de GPU.
- **Usar a média diária para dimensionar a digitalização inicial.** O acervo histórico é um pico único que pode justificar mais GPUs por algumas semanas ou um processamento em lote mais longo.
- **Escolher o modo de resolução mais rápido sem validar.** Taxas de compressão altas derrubam a precisão; teste com seus documentos reais, principalmente tabelas e carimbos.
- **Processar uma página por vez.** Sem concorrência no servidor de inferência, a GPU fica ociosa e a vazão cai muito.
- **Não guardar os originais.** Modelos melhoram; manter as imagens permite reprocessar o acervo no futuro com qualidade maior.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, de workstations para pilotos de OCR a servidores com várias GPUs para digitalizar acervos inteiros e manter fluxos contínuos de documentos. Com mais de 25 anos de experiência e mais de 3.600 projetos, partimos do volume de páginas, da proporção de escaneados e dos requisitos de segurança para dimensionar GPU, memória, storage e rede, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Docling – GPU support (documentação oficial)](https://docling-project.github.io/docling/usage/gpu)
- [Docling Technical Report (arXiv 2408.09869)](https://arxiv.org/html/2408.09869v5)
- [DeepSeek-OCR: Contexts Optical Compression (arXiv 2510.18234)](https://arxiv.org/html/2510.18234v1)
- [Allen AI – olmOCR (GitHub)](https://github.com/allenai/olmocr)
