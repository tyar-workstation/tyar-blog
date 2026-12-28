---
title: "Gateway de LLM on-premise: roteamento, cotas e custo da IA"
slug: "gateway-de-llm-on-premise-roteamento-e-cotas"
description: "O que é um gateway de LLM, como ele roteia pedidos entre GPUs próprias e APIs, controla cotas por equipe e quanto hardware precisa para rodar na empresa."
date: "2026-12-28"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["gateway de LLM", "LiteLLM", "vLLM", "roteamento de LLM", "KV cache", "LLM on-premise", "IA híbrida"]
focus_keyword: "gateway de LLM"
link_terms: ["gateway de LLM", "LiteLLM", "roteamento por prefixo", "chaves virtuais"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é um gateway de LLM?"
    a: "É uma camada entre os aplicativos e os modelos de linguagem que expõe um único endpoint compatível com a API da OpenAI e decide para qual servidor ou provedor cada pedido vai, aplicando autenticação, cotas, limites de taxa, fallback e registro de custo."
  - q: "O gateway de LLM precisa de GPU?"
    a: "Não. O gateway só encaminha requisições e roda em CPU. A documentação do LiteLLM recomenda começar os testes de carga com 1 vCPU e 4 GiB de memória por worker; quem precisa de GPU são os servidores de inferência atrás dele."
  - q: "Quanto de latência um gateway de LLM adiciona?"
    a: "Nos benchmarks publicados pelo LiteLLM, a sobrecarga do gateway ficou em 2 ms (p50) e 13 ms (p99) com 4 instâncias de 4 vCPUs atendendo cerca de 1.170 requisições por segundo, valor pequeno perto do tempo de geração de um LLM."
  - q: "Quando a empresa precisa de um gateway de LLM?"
    a: "Quando há mais de um modelo ou servidor de inferência, várias equipes consumindo IA, necessidade de controlar gasto por área, combinar GPUs próprias com APIs externas ou garantir continuidade com fallback automático."
---

# Gateway de LLM on-premise: roteamento, cotas e custo da IA

Um gateway de LLM é a camada que fica entre os aplicativos da empresa e os modelos de linguagem: ele recebe todos os pedidos em um único endpoint compatível com a API da OpenAI, decide para qual servidor de GPU ou provedor externo cada um vai e aplica cotas, limites, fallback e contabilidade de custo por equipe. Ele roda em CPU, com poucos recursos, e passa a ser necessário assim que existe mais de um modelo, mais de um servidor ou mais de uma área consumindo IA.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O gateway centraliza autenticação, cotas, limites de taxa (TPM/RPM), fallback e registro de gasto de todos os modelos, próprios ou em nuvem.
- Não usa GPU: a documentação do LiteLLM recomenda começar com 1 vCPU e 4 GiB de RAM por worker e escalar horizontalmente.
- A sobrecarga medida é baixa: 2 ms no p50 e 13 ms no p99 em um teste com cerca de 1.170 requisições por segundo.
- O roteamento ciente de prefixo ou de KV cache, feito na frente do vLLM, reaproveita cache já calculado na GPU e reduz recomputação.
- Com mais de uma instância do gateway, Redis e PostgreSQL entram na arquitetura para limites, gasto e chaves.

## O que um gateway de LLM resolve na prática?

Sem gateway, cada sistema interno (chatbot, copiloto de código, análise de documentos) aponta direto para um servidor de inferência ou para uma API externa. O resultado aparece rápido: chaves espalhadas, nenhuma visão de quem consome quanto, e qualquer troca de modelo exige mexer em todos os aplicativos.

O gateway resolve isso com quatro funções:

| Função | O que faz | Por que importa |
|---|---|---|
| Endpoint único | Expõe `/v1/chat/completions` no padrão OpenAI para todos os modelos | Trocar de modelo vira mudança de configuração, não de código |
| Chaves virtuais e orçamentos | Cria chaves por usuário, equipe ou aplicação, com limite de gasto e de tokens | Controle de custo e rateio entre áreas |
| Roteamento e balanceamento | Distribui pedidos entre réplicas e servidores | Usa melhor as GPUs disponíveis |
| Fallback e retentativas | Se um servidor falha ou recusa, tenta outro grupo | Continuidade sem intervenção manual |

Esse modelo combina com a lógica de [comparar o custo de LLM próprio com o de API por milhão de tokens](https://blog.tyar.com.br/llm-proprio-ou-api-custo-por-milhao-de-tokens/): com o gateway, a empresa pode mandar o volume previsível para as GPUs próprias e só o excedente, ou casos específicos, para uma API paga.

## Como funciona o roteamento entre modelos e servidores?

### Estratégias de balanceamento

No LiteLLM, um dos gateways open source mais usados, as estratégias documentadas incluem:

| Estratégia | Critério de escolha |
|---|---|
| `simple-shuffle` (padrão) | Sorteio ponderado por peso, RPM ou TPM de cada destino |
| `least-busy` | Destino com menos requisições em andamento |
| `latency-based-routing` | Menor latência recente (tempo até o primeiro token em streaming) |
| `usage-based-routing-v2` | Menor consumo de TPM no minuto, respeitando limites |
| `cost-based-routing` | Destino mais barato ainda dentro dos limites |

A própria documentação recomenda `simple-shuffle` para produção e avisa que o roteamento por uso "não é recomendado para produção" por causa do impacto em desempenho, já que exige consultas extras ao Redis.

### Fallback em camadas

O gateway permite definir níveis de prioridade: se o servidor de ordem 1 falha (erro de conexão, 404, 429), o pedido passa para a ordem 2, e assim por diante; esgotados os níveis, entram os fallbacks configurados. Há regras separadas para estouro de janela de contexto (`context_window_fallbacks`) e para recusas por política de conteúdo. O tempo de cooldown padrão de um destino com falha é de 5 segundos.

Na prática, um desenho comum é: modelo principal no servidor de GPU interno, réplica em um segundo servidor e, só para dados não sensíveis, uma API externa como último recurso. Para dados sujeitos à LGPD, o fallback externo deve ficar desligado nas chaves dessas aplicações. Os controles de acesso e auditoria que isso envolve estão no artigo sobre [segurança de LLM on-premise](https://blog.tyar.com.br/seguranca-de-llm-on-premise-riscos-e-como-implantar/).

### Roteamento ciente de cache: onde o hardware entra

Balancear "no sorteio" ignora uma coisa cara: o KV cache que já está na memória de cada GPU. O vLLM Production Stack oferece dois modos de roteador para isso:

- **Roteamento por prefixo:** pedidos que compartilham o mesmo início de prompt (um prompt de sistema longo, o mesmo documento do RAG) vão sempre para a mesma instância, para reaproveitar o KV cache em vez de recalculá-lo.
- **Roteamento ciente de KV cache:** envia cada pedido para a instância com maior taxa de acerto de cache naquele momento. A diferença é que o roteamento por prefixo manda para a mesma instância mesmo depois que o cache foi descartado; o ciente de KV cache consulta onde o cache realmente está.

Esse ganho depende de VRAM sobrando para o cache. Por isso, ao dimensionar as GPUs, vale reservar memória além do peso do modelo, como explicamos ao comparar [vLLM, SGLang e TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

## Quanto hardware o gateway precisa?

Pouco, comparado aos servidores de inferência. Os números publicados pelo LiteLLM:

| Cenário (benchmark LiteLLM) | Infraestrutura do gateway | Resultado |
|---|---|---|
| Chat com prompts curtos | 4 instâncias × 4 vCPUs, 8 GB RAM, 4 workers | ~1.170 req/s; sobrecarga p50 2 ms, p99 13 ms |
| Recomendação por pod | Pod com 4 vCPUs e 8 GiB, 4 workers | Planejar ~100 req/s por pod; p99 de 47 ms a 100 req/s e 651 ms a 200 req/s |
| Alta vazão | 33 pods × 4 vCPUs, 16 GiB | 3.000 req/s; latência do gateway p50 31 ms, p99 92 ms |

Para comparação, um chatbot interno com centenas de usuários raramente passa de dezenas de requisições por segundo. Na maioria das empresas, o gateway cabe em duas VMs pequenas (por redundância) no mesmo ambiente de virtualização que já existe.

Regras práticas da documentação:

- Começar o teste de carga com **1 vCPU e 4 GiB por worker**; em VM, usar número de workers igual ao de vCPUs.
- **Redis 7 ou superior** assim que houver mais de uma instância do gateway (limites por chave, equipe e requisições paralelas).
- **PostgreSQL** como banco principal para chaves, equipes e gasto. O pool padrão é de 10 conexões por worker: 3 instâncias × 4 workers geram 120 conexões.
- Respostas em streaming mantêm a conexão aberta mesmo com CPU ociosa; o dimensionamento deve olhar requisições simultâneas, não só CPU.

O que realmente pesa continua sendo o servidor de GPU atrás do gateway. Se a dúvida é quantas GPUs e quanta VRAM, monte a configuração a partir do caso de uso; para testes, pilotos e equipes pequenas, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) pode servir de primeiro nó de inferência atrás do gateway.

## Exemplo de arquitetura para uma empresa média

Cenário: 400 colaboradores, chatbot interno com RAG, copiloto de código para 40 desenvolvedores e um serviço de resumo de documentos.

1. **Gateway:** 2 VMs de 4 vCPUs e 8 GB de RAM, atrás de um balanceador, com Redis e PostgreSQL.
2. **Inferência:** servidor de GPU com vLLM servindo o modelo de chat e o modelo de código, roteamento por prefixo ativado para aproveitar o prompt de sistema e os trechos de RAG repetidos.
3. **Chaves:** uma chave virtual por aplicação, com orçamento mensal e limite de TPM; a chave do copiloto de código fica sem fallback externo.
4. **Fallback:** segundo servidor de GPU, ou réplica no mesmo servidor, como ordem 2. O desenho de redundância completo está em [alta disponibilidade de LLM on-premise](https://blog.tyar.com.br/alta-disponibilidade-llm-on-premise-redundancia/).
5. **Observabilidade:** métricas do gateway (latência, erros, gasto por chave) cruzadas com as métricas das GPUs, como mostramos em [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## Erros comuns

- **Pôr o gateway no servidor de GPU.** Funciona no piloto, mas uma reinicialização do servidor de inferência derruba também a autenticação e o registro de gasto. Separe as funções.
- **Instância única sem Redis.** Limites por chave e contagem de gasto ficam inconsistentes ao escalar.
- **Fallback externo ligado para tudo.** Um erro de GPU pode mandar dados sensíveis para uma API pública sem ninguém perceber. Defina fallback por chave ou por aplicação.
- **Balanceamento aleatório com prompts longos repetidos.** Desperdiça KV cache; avalie roteamento por prefixo ou ciente de cache na camada de inferência.
- **Dimensionar só por CPU.** Streaming segura conexões abertas; planeje pela concorrência máxima e pelo pool de conexões do banco.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega a infraestrutura completa para IA na empresa: servidores de GPU para inferência, os nós de CPU para gateway, banco e observabilidade, storage e rede, com suporte pós-venda. Veja as opções em [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e em [servidores](https://tyar.com.br/produtos/servidores) para as camadas de apoio.

---

**Fontes:**

- [LiteLLM — Best Practices for Production](https://docs.litellm.ai/docs/proxy/prod)
- [LiteLLM — Benchmarks](https://docs.litellm.ai/docs/benchmarks)
- [LiteLLM — Sizing](https://docs.litellm.ai/docs/proxy/deploy/sizing)
- [LiteLLM — Routing strategies](https://docs.litellm.ai/docs/router/learn/strategies)
- [LiteLLM — Router: Load Balancing](https://docs.litellm.ai/docs/routing)
- [vLLM Production Stack — Prefix Aware Routing](https://docs.vllm.ai/projects/production-stack/en/latest/use_cases/prefix-aware-routing.html)
- [vLLM Production Stack — KV Cache Aware Routing](https://docs.vllm.ai/projects/production-stack/en/latest/use_cases/kv-cache-aware-routing.html)
