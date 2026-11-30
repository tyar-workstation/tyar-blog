---
title: "Chatbot interno com IA: quantos usuários atende uma GPU?"
slug: "chatbot-interno-com-ia-quantos-usuarios-por-gpu"
description: "Como dimensionar GPU para um chatbot interno com IA on-premise: usuários simultâneos, KV cache, TTFT, latência por token e exemplos com Llama 8B e 70B."
date: "2026-11-30"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["chatbot interno", "LLM on-premise", "KV cache", "usuários simultâneos", "TTFT", "vLLM", "Llama 3.1 70B"]
focus_keyword: "chatbot interno com IA on-premise"
link_terms: ["chatbot interno", "usuários simultâneos por GPU", "dimensionamento de KV cache"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quantos usuários um chatbot interno atende com uma GPU?"
    a: "Depende do modelo, da precisão e do tamanho das conversas. A memória que sobra na GPU depois dos pesos vira KV cache, e cada conversa ativa consome parte dele: no Llama 3.1 8B, cerca de 1 GiB por sessão de 8 mil tokens em BF16; no Llama 3.1 70B, cerca de 2,5 GiB. O número final precisa ser validado com teste de carga."
  - q: "Funcionários cadastrados e usuários simultâneos são a mesma coisa?"
    a: "Não. Uma empresa com mil funcionários raramente tem mil requisições ao mesmo tempo. O que dimensiona a GPU é o número de requisições em processamento no pico, que se obtém medindo um piloto ou estimando quantos usam o chatbot na hora de maior movimento e com que frequência enviam mensagens."
  - q: "Quais métricas definem se o chatbot está rápido o suficiente?"
    a: "O tempo até o primeiro token (TTFT), que é a espera antes de a resposta começar, e a latência entre tokens (ITL), que define a velocidade de leitura. Segundo a NVIDIA, ao aumentar a concorrência a vazão total cresce, mas a velocidade percebida por cada usuário cai."
  - q: "É melhor um modelo grande ou um pequeno para o chatbot interno?"
    a: "Para perguntas sobre documentos internos com RAG, modelos de 8B a 32B costumam atender com muito mais usuários por GPU. Modelos de 70B ou mais entregam respostas mais elaboradas, mas pedem várias vezes mais memória para pesos e para o KV cache de cada conversa."
---

# Chatbot interno com IA: quantos usuários atende uma GPU?

Um chatbot interno com IA on-premise atende tantos usuários quantas conversas couberem no KV cache da GPU, respeitando a latência que a empresa aceita. Na prática, uma GPU de 80 a 141 GB com um modelo de 8B atende dezenas a centenas de requisições simultâneas, enquanto um modelo de 70B normalmente exige duas ou mais GPUs para atender algumas dezenas com conversas longas. O número exato sai de três contas: memória dos pesos, memória por conversa e concorrência real no pico.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Dimensione pelo número de requisições simultâneas no pico, não pelo número de funcionários cadastrados.
- A memória da GPU se divide entre pesos do modelo e KV cache; o KV cache cresce com o tamanho da conversa e com o número de conversas ativas.
- Llama 3.1 8B usa 128 KiB de KV cache por token em BF16; Llama 3.1 70B usa 320 KiB por token, 2,5 vezes mais.
- Mais concorrência aumenta a vazão total, mas reduz a velocidade percebida por usuário: defina um limite de TTFT e de latência entre tokens antes de escolher o hardware.
- Use um servidor de inferência com batching contínuo (como o vLLM) e valide com teste de carga antes de comprar.

## O que limita o número de usuários de um chatbot interno?

Dois recursos, nesta ordem:

1. **Memória da GPU.** Os pesos do modelo ficam carregados o tempo todo. O que sobra guarda o KV cache, a "memória de trabalho" de cada conversa em andamento. Se acaba, novas requisições esperam na fila.
2. **Capacidade de computação.** Mesmo com memória livre, a GPU divide seu processamento entre todas as requisições. Segundo a documentação de benchmark da NVIDIA, a vazão total cresce com a concorrência até saturar a GPU, e a partir desse ponto pode até cair; enquanto isso, a vazão por usuário diminui à medida que a latência aumenta.

Por isso a pergunta certa não é "quantos usuários cabem", e sim "quantos usuários cabem mantendo uma resposta aceitável".

## Quais métricas usar para definir "rápido o suficiente"?

| Métrica | O que mede | Por que importa no chatbot |
|---|---|---|
| TTFT (tempo até o primeiro token) | Espera entre enviar a pergunta e a resposta começar a aparecer; inclui fila e processamento do prompt | É o que o usuário percebe como "travou". Prompts longos (RAG com muitos trechos) aumentam o TTFT |
| ITL (latência entre tokens) | Tempo médio entre um token e o próximo | Define a velocidade de leitura da resposta em streaming |
| Tokens/s por usuário | Tamanho da resposta dividido pelo tempo total da requisição | Experiência individual; tende a 1/ITL em respostas longas |
| Vazão total (tokens/s do sistema) | Tokens gerados por todas as requisições somadas | Capacidade do servidor; é o número que aparece em benchmarks de fabricante |

A NVIDIA recomenda varrer a concorrência (no exemplo dela, de 1 a 250 requisições) e traçar a curva de latência contra vazão: o ponto ideal fica antes da região em que a latência sobe rápido sem ganho de vazão. Com um limite de TTFT definido pela empresa, a curva mostra a maior concorrência que o servidor sustenta.

## Como calcular a memória por conversa (KV cache)?

A fórmula, como documentada pela MinIO:

**KV cache por token = 2 × camadas × cabeças KV × dimensão da cabeça × bytes por elemento**

O "2" é porque chaves (K) e valores (V) são guardados separadamente; em BF16, cada elemento ocupa 2 bytes. Com a configuração oficial dos modelos:

| Modelo | Camadas | Cabeças KV | Dim. da cabeça | KV por token (BF16) | Sessão de 8K tokens | Sessão de 32K tokens |
|---|---|---|---|---|---|---|
| Llama 3.1 8B | 32 | 8 | 128 | 128 KiB | 1 GiB | 4 GiB |
| Qwen3 8B | 36 | 8 | 128 | 144 KiB | 1,125 GiB | 4,5 GiB |
| Llama 3.1 70B | 80 | 8 | 128 | 320 KiB | 2,5 GiB | 10 GiB |

Esses valores são de uma conversa que usou toda a janela indicada. Uma pergunta curta sem histórico ocupa bem menos; uma consulta com RAG que injeta dezenas de trechos de documentos ocupa bem mais. Servidores como o vLLM alocam o KV cache em blocos sob demanda (PagedAttention), e seus autores relatam que sistemas anteriores desperdiçavam de 60% a 80% dessa memória por fragmentação e reserva excessiva, contra menos de 4% de desperdício com o método paginado. É uma das razões para usar vLLM em produção, como explicamos em [vLLM ou Ollama: qual usar para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

O KV cache também pode ser quantizado em FP8, o que reduz pela metade essa memória por conversa. O efeito da precisão nos pesos e no cache está em [quantização de LLM: FP8, INT4 e memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

## Como transformar funcionários em usuários simultâneos?

Um chatbot interno com mil colaboradores habilitados não recebe mil perguntas no mesmo segundo. A conta que importa:

1. **Usuários ativos no pico:** quantos estão usando o chatbot na hora de maior movimento (início da manhã, fechamento do mês).
2. **Fração gerando resposta ao mesmo tempo:** a maior parte do tempo o usuário está lendo ou digitando, não esperando o modelo.
3. **Duração da geração:** respostas longas ocupam a GPU por mais tempo e aumentam a sobreposição.

Exemplo hipotético, para ilustrar o método: 1.000 habilitados, 300 ativos no pico e, desses, 10% com uma resposta sendo gerada ao mesmo tempo resultam em cerca de 30 requisições simultâneas. Os percentuais variam muito entre empresas; o caminho seguro é medir num piloto com um grupo real e extrapolar. Depois da implantação, acompanhe fila, uso de memória e latência com o [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## Exemplos de dimensionamento

Contas de memória para ordem de grandeza (pesos aproximados a 1 byte por parâmetro em FP8; KV cache em BF16; descontada uma margem para ativações e sistema). O limite real de concorrência deve ser confirmado em teste de carga, porque a computação pode saturar antes da memória.

| Cenário | Modelo | Configuração | Conta de memória | Conversas de 8K que cabem no cache |
|---|---|---|---|---|
| Piloto de RH ou TI, base de conhecimento com RAG | Llama 3.1 8B FP8 | 1 GPU de 48 GB (L40S) | 48 GB − ~8 GB de pesos − margem ≈ 30 a 35 GB livres | ~30 |
| Chatbot corporativo para vários departamentos | Llama 3.1 8B ou Qwen3 8B FP8 | 1 GPU de 96 GB (RTX PRO 6000 Blackwell) | 96 GB − ~8 GB − margem ≈ 75 GB livres | ~70 (o dobro com KV cache em FP8) |
| Assistente com respostas elaboradas, documentos longos | Llama 3.1 70B FP8 | 2 GPUs de 141 GB (H200) | 282 GB − ~70 GB − margem ≈ 180 GB livres | ~70 |
| Mesmo assistente em GPUs menores | Llama 3.1 70B FP8 | 2 GPUs de 96 GB | 192 GB − ~70 GB − margem ≈ 100 GB livres | ~40 |

Repare que trocar o 8B pelo 70B multiplica a memória por conversa por 2,5 e a dos pesos por quase 9. Para um chatbot que responde com base em documentos internos, um modelo menor com bom RAG costuma entregar mais usuários por real investido; a arquitetura do RAG está em [RAG na empresa: qual infraestrutura é necessária](https://blog.tyar.com.br/rag-na-empresa-infraestrutura-necessaria/). O método completo para os pesos e para a escolha da quantidade de GPUs está em [como dimensionar GPU em um servidor para IA on-premise](https://blog.tyar.com.br/servidor-para-ia-on-premise-como-dimensionar-gpu/).

Para o piloto com um departamento, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 48 a 96 GB permite medir TTFT, latência e concorrência reais antes de investir em servidor.

## Erros comuns

- **Dimensionar pelo número de funcionários.** Leva a superdimensionar o hardware; meça a concorrência real.
- **Considerar só os pesos do modelo.** Com muitas conversas longas, o KV cache ocupa mais memória que o próprio modelo.
- **Ignorar o tamanho do prompt do RAG.** Cada trecho de documento injetado aumenta o TTFT e o KV cache da requisição.
- **Escolher o maior modelo "por garantia".** Um 70B pode atender uma fração dos usuários de um 8B na mesma memória, sem ganho perceptível em perguntas simples.
- **Rodar sem batching contínuo.** Executar uma requisição por vez deixa a GPU ociosa e cria fila.
- **Não fixar um limite de latência.** Sem um TTFT máximo definido, não há como dizer se o servidor está dimensionado ou saturado.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, de workstations para pilotos a servidores com várias GPUs para chatbots usados pela empresa inteira. Com mais de 25 anos de experiência e mais de 3.600 projetos, partimos do número de usuários, do modelo escolhido e da latência desejada para dimensionar GPU, memória, storage e rede, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – NIM LLM Benchmarking: Metrics](https://docs.nvidia.com/nim/benchmarking/llm/metrics)
- [NVIDIA Technical Blog – LLM Performance Benchmarking: Measuring NVIDIA NIM Performance with GenAI-Perf](https://developer.nvidia.com/blog/llm-performance-benchmarking-measuring-nvidia-nim-performance-with-genai-perf)
- [MinIO – KV Cache Sizing](https://docs.min.io/memkv/operate/kv-cache-sizing/)
- [Sebastian Raschka – KV cache calculations](https://sebastianraschka.com/llm-architecture-gallery/kv-cache-calculations/)
- [vLLM – Easy, Fast, and Cheap LLM Serving with PagedAttention](https://blog.vllm.ai/2023/06/20/vllm.html)
- [Efficient Memory Management for Large Language Model Serving with PagedAttention (arXiv 2309.06180)](https://arxiv.org/pdf/2309.06180)
