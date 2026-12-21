---
title: "Inferência desagregada: separar prefill e decode vale a pena?"
slug: "inferencia-desagregada-prefill-e-decode-quando-vale"
description: "O que é inferência desagregada de LLM, como separar prefill e decode em GPUs diferentes com Dynamo ou vLLM, que rede exige e quando compensa na empresa."
date: "2026-12-21"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["inferência desagregada", "prefill e decode", "NVIDIA Dynamo", "vLLM", "NIXL", "RDMA", "TTFT e ITL"]
focus_keyword: "inferência desagregada"
link_terms: ["inferência desagregada", "disaggregated serving", "separar prefill e decode", "NVIDIA Dynamo"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é inferência desagregada em LLM?"
    a: "É rodar as duas fases da inferência em GPUs diferentes: o prefill, que processa o prompt e é limitado por computação, e o decode, que gera os tokens e é limitado pela banda de memória. O KV cache gerado no prefill é transferido pela rede para as GPUs de decode."
  - q: "Inferência desagregada exige rede especial?"
    a: "Sim, entre servidores. A documentação do NVIDIA Dynamo diz que implantações desagregadas exigem RDMA (InfiniBand ou RoCE) para transferir o KV cache; sem RDMA, o TTFT do exemplo oficial passa de 355 ms para mais de 10 segundos."
  - q: "Quando não vale a pena desagregar?"
    a: "Quando entrada e saída têm tamanhos equilibrados. O guia do Dynamo indica que, com razão entre tokens de entrada e de saída entre 2:1 e 10:1, o modo agregado costuma ser melhor. A desagregação brilha com entradas muito longas (acima de 8 mil tokens) e saídas curtas."
  - q: "Quanto a inferência desagregada aumenta o desempenho?"
    a: "Depende da carga. O artigo DistServe mediu até 7,4 vezes mais requisições dentro do SLO; a NVIDIA cita até 30 vezes mais requisições para DeepSeek-R1 em GB200 NVL72 e mais que o dobro de throughput para Llama 70B em Hopper. Em um exemplo da documentação do Dynamo com 8 H200, o ganho foi de 1,38 vez."
---

# Inferência desagregada: separar prefill e decode vale a pena?

Inferência desagregada é rodar o prefill (leitura do prompt) e o decode (geração dos tokens) de um LLM em GPUs separadas, cada grupo configurado para o gargalo da sua fase. Ela vale a pena quando há várias GPUs ou servidores, rede RDMA entre eles e uma carga com prompts longos e respostas curtas, como RAG e análise de documentos. Para um servidor único com cargas equilibradas, o modo tradicional (agregado) costuma continuar sendo a melhor escolha.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O prefill é limitado por **computação**; o decode, por **banda de memória**. Separar as fases permite dimensionar e paralelizar cada uma de um jeito.
- O artigo **DistServe** (OSDI 2024) atendeu até **7,4x mais requisições** ou SLOs **12,6x mais rígidos** que os sistemas de referência.
- Entre servidores, o Dynamo **exige RDMA** (InfiniBand ou RoCE): sem ele, o TTFT do exemplo oficial sobe de **355 ms para mais de 10 s**.
- Com razão entrada/saída entre **2:1 e 10:1**, o modo agregado costuma ser melhor; a desagregação brilha com **entradas acima de 8 mil tokens** e saídas curtas.
- No vLLM, o recurso ainda é **experimental**; o objetivo declarado é ajustar TTFT e latência entre tokens separadamente.

## O que são prefill e decode?

Toda requisição a um LLM passa por duas fases:

- **Prefill (ou fase de contexto):** o modelo processa todos os tokens do prompt de uma vez e monta o KV cache. É uma operação paralela, pesada em matemática matricial. A NVIDIA a descreve como limitada por computação.
- **Decode (ou fase de geração):** o modelo gera um token por vez, relendo pesos e KV cache a cada passo. Aqui o limite é a velocidade de leitura da memória, tema que detalhamos em [banda de memória de GPU para LLM: HBM ou GDDR7](https://blog.tyar.com.br/banda-de-memoria-gpu-para-llm-hbm-ou-gddr7/).

No modo agregado, as duas fases dividem a mesma GPU. O motor de inferência intercala prefills de novos usuários com o decode de quem já está recebendo resposta. Quando chega um prompt longo, o decode dos outros usuários desacelera. É por isso que a documentação do vLLM cita, entre os motivos para desagregar, o controle da latência entre tokens no pior caso (tail ITL): sem separação, o vLLM pode inserir jobs de prefill no meio do decode de outra requisição.

## Como funciona a inferência desagregada?

1. A requisição chega a um roteador.
2. Um grupo de GPUs de **prefill** processa o prompt e gera o KV cache.
3. O KV cache é transferido para um grupo de GPUs de **decode**.
4. O decode gera os tokens e os devolve ao usuário.

O passo 3 é o ponto crítico. O KV cache de um prompt longo ocupa centenas de megabytes ou mais (veja o cálculo em [KV cache e contexto longo](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/)), e ele precisa atravessar a rede rápido o suficiente para não anular o ganho.

Separar as fases também permite paralelismos diferentes. O blog técnico da NVIDIA explica que pouco paralelismo de tensor no prefill reduz a comunicação, enquanto muito paralelismo de tensor no decode melhora as operações de memória.

## Quais ferramentas fazem inferência desagregada?

| Ferramenta | Situação | Como transfere o KV cache | Observação |
|---|---|---|---|
| NVIDIA Dynamo | Framework de produção, open source | NIXL (NVLink, InfiniBand, RoCE ou Ethernet) | Planner decide quando desagregar e quantas GPUs por fase |
| vLLM | Recurso marcado como experimental | Conectores como NixlConnector, MooncakeConnector e LMCache | Documentação recomenda NixlConnector ou MooncakeConnector em produção |
| SGLang e TensorRT-LLM | Usados como backends do Dynamo | Via Dynamo/NIXL | Escolha do motor segue os critérios de [vLLM, SGLang ou TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/) |

O Dynamo reúne quatro componentes: o **Planner**, que decide se cada requisição será atendida com ou sem desagregação e se é preciso adicionar GPUs a alguma fase; o **Smart Router**, que direciona a requisição para onde já existe KV cache reaproveitável; o **gerenciador distribuído de KV cache**, que pode descarregar blocos para a RAM, SSD local ou object storage; e a biblioteca de transferência **NIXL**.

## Quanto desempenho a desagregação entrega?

Os números publicados variam muito com o modelo, o hardware e o perfil de tokens:

| Fonte | Cenário | Resultado |
|---|---|---|
| DistServe (OSDI 2024) | Comparação com sistemas de referência, dentro de TTFT e TPOT | Até 7,4x mais requisições ou SLO 12,6x mais rígido |
| NVIDIA (lançamento do Dynamo) | DeepSeek-R1 em GB200 NVL72, entrada/saída 32K/8K | Até 30x mais requisições atendidas (projeção) |
| NVIDIA (lançamento do Dynamo) | Llama 70B em Hopper, vLLM FP8 | Mais que o dobro de throughput |
| Documentação do Dynamo (AIConfigurator) | Qwen3-32B FP8 em 8 H200 com vLLM | 446,85 contra 322,69 tokens/s por GPU (1,38x) |

O último exemplo é o mais próximo da realidade de muitas empresas: um único servidor com 8 GPUs, ganho de 38%. Bom, mas longe dos números de vitrine obtidos em racks inteiros com NVLink. Antes de comprar qualquer coisa, meça com a sua carga real, como mostramos em [benchmark de LLM: como medir TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/).

## Quando vale a pena desagregar?

O guia de solução de problemas do Dynamo traz a regra mais objetiva disponível:

| Perfil da carga | Recomendação |
|---|---|
| Entrada muito longa (acima de 8 mil tokens) e saída curta | Desagregado tende a ganhar |
| Necessidade de escalar prefill e decode de forma independente | Desagregado |
| Razão entrada/saída entre 2:1 e 10:1 (equilibrada) | Agregado costuma ser melhor |
| Um servidor, poucos usuários simultâneos | Agregado, com chunked prefill e prefix caching |

Na prática, as cargas que mais se beneficiam são:

- **RAG com muitos trechos recuperados**: prompts de dezenas de milhares de tokens e respostas de algumas centenas.
- **Análise de documentos e contratos**: o modelo lê muito e escreve pouco.
- **Agentes de IA**: cada passo reenvia o histórico inteiro, o que infla o prefill.
- **Serviços com SLA rígido de latência**, em que o pior caso de ITL importa mais que o throughput médio.

Já um chatbot interno com perguntas curtas e respostas médias, rodando em um ou dois servidores, raramente justifica a complexidade.

## Que hardware e rede a inferência desagregada exige?

### Rede

Dentro de um servidor HGX, a transferência de KV cache passa pelo NVLink. Entre servidores, a documentação do Dynamo é direta: implantações desagregadas **exigem RDMA**, com rede InfiniBand ou RoCE. Sem RDMA, o desempenho cai 40 vezes no exemplo oficial (TTFT de 355 ms para mais de 10 segundos). Isso significa NICs com RDMA em cada servidor e switches configurados para tráfego sem perda; detalhamos a escolha em [InfiniBand ou Ethernet para cluster de IA](https://blog.tyar.com.br/infiniband-ou-ethernet-para-cluster-hpc-e-ia/) e a banda por GPU em [rede para servidor de IA](https://blog.tyar.com.br/rede-para-servidor-de-ia-nics-e-banda-por-gpu/).

### GPUs por fase

Como o prefill é limitado por computação e o decode por banda de memória, cada fase pode usar um perfil de GPU e de paralelismo diferente. Em um único servidor de 8 GPUs, uma divisão possível é reservar parte das placas para prefill e parte para decode, ajustando a proporção conforme o perfil de tokens medido. O Planner do Dynamo faz esse ajuste automaticamente em Kubernetes.

### Software e operação

O Dynamo em Kubernetes pede, além do plugin de dispositivos RDMA, os serviços ETCD e NATS. É mais uma camada para operar e monitorar. Se a equipe ainda não roda inferência em cluster, comece pelo modo agregado e evolua.

Para quem está definindo a primeira máquina, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma ou duas GPUs atende pilotos e cargas departamentais sem nada disso; a desagregação entra quando a demanda já exige vários servidores.

## Erros comuns

- **Desagregar sem RDMA.** Transferir KV cache por TCP comum entre servidores pode deixar o sistema muito mais lento que o modo agregado.
- **Usar números de vitrine como meta.** Ganhos de 30x foram projetados em racks GB200 NVL72; em 8 H200, o exemplo oficial mostra 1,38x.
- **Ignorar o perfil de tokens.** Sem medir a razão entrada/saída real, não dá para saber se a carga se beneficia.
- **Esquecer as alternativas simples.** Chunked prefill, prefix caching e [decodificação especulativa](https://blog.tyar.com.br/decodificacao-especulativa-llm-acelerar-inferencia/) resolvem boa parte dos problemas de latência em um único servidor.
- **Tratar recurso experimental como produção.** No vLLM, a desagregação ainda é marcada como experimental e sujeita a mudanças.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores de IA e clusters de GPU com a rede, o armazenamento e a refrigeração que a carga exige, desde o servidor único para inferência agregada até ambientes com vários nós e rede RDMA. São mais de 25 anos de experiência e mais de 3.600 projetos, com consultoria desde o primeiro contato e suporte pós-venda. Conheça os [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e as soluções de [cluster de GPU](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [NVIDIA – What Is Disaggregated Serving?](https://www.nvidia.com/en-gb/glossary/disaggregated-serving/)
- [NVIDIA Dynamo – Disaggregated Serving (documentação v1.1)](https://docs.nvidia.com/dynamo/v1.1.0/user-guides/disaggregated-serving)
- [NVIDIA Technical Blog – Introducing NVIDIA Dynamo](https://developer.nvidia.com/blog/introducing-nvidia-dynamo-a-low-latency-distributed-inference-framework-for-scaling-reasoning-ai-models/)
- [vLLM – Disaggregated Prefilling (experimental)](https://docs.vllm.ai/en/latest/features/disagg_prefill/)
- [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized LLM Serving (arXiv)](https://arxiv.org/abs/2401.09670)
