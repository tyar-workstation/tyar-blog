---
title: "Alta disponibilidade para LLM on-premise: como projetar"
slug: "alta-disponibilidade-llm-on-premise-redundancia"
description: "Como garantir alta disponibilidade para LLM on-premise: redundância N+1 de GPUs, gateway com fallback, health checks e tempo de recarga do modelo."
date: "2026-12-13"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["alta disponibilidade", "LLM on-premise", "redundância N+1", "LiteLLM", "vLLM production-stack", "failover", "inferência de LLM"]
focus_keyword: "alta disponibilidade LLM on-premise"
link_terms: ["alta disponibilidade para LLM", "redundância N+1 de GPU", "failover de LLM", "gateway de LLM"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Um único servidor com várias GPUs garante alta disponibilidade para o LLM?"
    a: "Não. Várias GPUs no mesmo servidor ainda dividem fonte, placa-mãe, rede e sistema operacional. Se o modelo usa todas as GPUs do servidor com paralelismo de tensor, a falha de uma delas derruba a instância inteira. Alta disponibilidade exige pelo menos duas instâncias independentes atrás de um roteador."
  - q: "O que é redundância N+1 em inferência de LLM?"
    a: "É dimensionar o número de instâncias para atender o pico de usuários simultâneos com uma instância a menos. Se o pico pede duas instâncias, compram-se três, para que a falha ou a manutenção de uma não derrube o serviço nem degrade a latência."
  - q: "Quanto tempo um LLM leva para voltar depois de uma falha?"
    a: "Depende do tamanho do modelo e da velocidade do storage. Em teste da NVIDIA com o Llama 3 8B (15 GB), o vLLM levou de 28 a 66 segundos para ficar pronto, conforme o disco e o carregador usados. Modelos maiores demoram proporcionalmente mais, por isso instâncias de reserva já carregadas reduzem o tempo de recuperação."
  - q: "Preciso de Kubernetes para ter alta disponibilidade em LLM?"
    a: "Não é obrigatório. Um gateway como o LiteLLM com duas ou mais instâncias de vLLM já oferece balanceamento, health checks e fallback. O Kubernetes ajuda quando há muitas instâncias, autoscaling ou vários modelos e equipes compartilhando o mesmo cluster."
---

# Alta disponibilidade para LLM on-premise: como projetar

Alta disponibilidade para LLM on-premise significa que o assistente interno continua respondendo mesmo quando uma GPU, um servidor ou um processo de inferência falha. Na prática, isso exige pelo menos duas instâncias independentes do modelo, um gateway que distribui as requisições e retira do pool as instâncias com problema, e capacidade sobrando (N+1) para absorver a falha sem degradar a latência. Mais GPUs no mesmo servidor não resolvem o problema, porque continuam dividindo os mesmos pontos únicos de falha.

Este artigo detalha um dos capítulos do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- GPU é o componente que mais falha em infraestrutura de IA: no treino do Llama 3 405B, a Meta registrou 419 interrupções inesperadas em 54 dias, 30,1% delas por GPU defeituosa e 17,2% pela memória HBM3.
- Alta disponibilidade começa no desenho: duas ou mais instâncias independentes do modelo, em servidores separados, atrás de um gateway.
- Gateways como o LiteLLM fazem balanceamento, retries, cooldown de instâncias com erro, health checks em segundo plano e fallback para outro modelo.
- Dimensione em N+1: a capacidade para o pico de usuários simultâneos precisa caber com uma instância fora do ar.
- O tempo de recarga do modelo pesa no RTO: o vLLM levou de 28 a 66 segundos para servir um modelo de 15 GB, conforme o storage e o carregador.

## Por que o LLM vira um serviço crítico?

Enquanto o LLM é um piloto, uma parada de meia hora é aceitável. Quando ele passa a responder clientes, alimentar um copiloto de código ou rodar agentes integrados ao ERP, a parada vira chamado, retrabalho e fila. Só que o piloto típico, um servidor rodando um único processo de vLLM ou Ollama, tem vários pontos únicos de falha: fonte, placa-mãe, GPU, driver, rede, disco e o próprio processo.

E a GPU não é o componente mais confiável da máquina. No relatório do Llama 3, a Meta descreve 419 interrupções inesperadas ao longo de 54 dias em um cluster de 16.384 GPUs H100 de 80 GB, em média uma falha a cada três horas. GPUs defeituosas responderam por 148 interrupções (30,1%) e a memória HBM3 por 72 (17,2%); falhas de CPU foram só duas. Uma empresa com 8 ou 16 GPUs verá muito menos eventos, mas a lição vale: em servidor de IA, falha de GPU é questão de quando, não de se.

## Quais são os níveis de alta disponibilidade para LLM?

| Nível | Arquitetura | Protege contra | Limite |
|---|---|---|---|
| 0. Instância única | 1 servidor, 1 processo de inferência | Nada (só reinício manual) | Qualquer falha derruba o serviço |
| 1. Várias réplicas no mesmo servidor | 2+ processos, cada um em GPUs próprias | Falha de uma GPU ou de um processo | Fonte, placa, rede e SO continuam únicos |
| 2. Réplicas em servidores diferentes | 2+ servidores atrás de um gateway | Falha de servidor inteiro e manutenção | Gateway, rede e energia precisam ser redundantes |
| 3. Cluster orquestrado | Kubernetes com GPU Operator, autoscaling e roteamento | Falhas, picos e atualizações sem parada | Mais complexidade operacional |
| 4. Dois sites | Réplicas em dois datacenters ou sala + colocation | Perda de um site (energia, incêndio, link) | Custo e sincronização de modelos e dados |

Para a maioria das empresas, o nível 2 resolve: dois ou três servidores de inferência idênticos, um gateway redundante e monitoramento. O nível 3 entra quando há vários modelos, equipes e picos de demanda; a base de GPU em Kubernetes está em [Kubernetes com GPU para IA: GPU Operator e DRA](https://blog.tyar.com.br/kubernetes-com-gpu-para-ia-gpu-operator-e-dra/).

Um detalhe importante no nível 1: se o modelo foi dividido entre todas as GPUs do servidor com paralelismo de tensor, ele é uma única instância. A falha de uma GPU derruba o modelo inteiro, não "um oitavo" dele.

## Como funciona o gateway com failover?

O gateway fica entre as aplicações e os servidores de inferência e expõe uma API única, normalmente compatível com a da OpenAI. Duas opções abertas comuns:

**LiteLLM (proxy/router):**

- Estratégias de roteamento: simple-shuffle (padrão), least-busy, latency-based-routing, usage-based-routing e cost-based-routing.
- Prioridade por `order`: se as instâncias de prioridade 1 falham (erro de conexão, 404, 429), o roteador tenta as de prioridade 2, depois 3. Erros 429 colocam a instância em cooldown imediatamente.
- Fallbacks por tipo de erro: `fallbacks` genéricos, `context_window_fallbacks` (quando o prompt excede o contexto do modelo) e `content_policy_fallbacks`.
- Health checks em segundo plano (`background_health_checks` e `enable_health_check_routing`): o intervalo padrão é de 300 segundos, e a instância que falha no teste sai do pool antes de receber uma requisição de usuário. A própria documentação chama isso de passar de um modelo "reativo" para "proativo".

**vLLM production-stack:** implementação de referência sobre Kubernetes, instalada por Helm, com roteador próprio, compartilhamento de KV cache via LMCache, observabilidade (TTFT, TBT, vazão) e autoscaling. O diferencial é o roteamento por prefixo: requisições que começam com o mesmo contexto (um system prompt longo, o mesmo documento num RAG) vão para a instância que já tem aquele trecho em cache. O projeto afirma ganhos de 3 a 10 vezes em latência e 2 a 5 vezes em vazão em sua carga de teste de perguntas em várias rodadas.

Um fallback útil e barato é o **modelo de reserva menor**: se as instâncias do modelo de 70B caírem, o gateway passa a responder com um modelo de 8B que roda numa GPU menor. A qualidade cai, mas o serviço não para. Para comparar os motores que ficam atrás do gateway, veja [vLLM, SGLang ou TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

## Quanto tempo o modelo leva para voltar?

O RTO (tempo de recuperação) de um LLM inclui reiniciar o processo e carregar os pesos do disco para a GPU. Em teste da NVIDIA com o Llama 3 8B (arquivo de 15 GB) e vLLM em uma GPU A10G, o tempo até o servidor ficar pronto foi:

| Storage | Carregador padrão (Safetensors) | Run:ai Model Streamer |
|---|---|---|
| SSD GP3 (1.000 MiB/s) | 66,1 s | 35,1 s |
| SSD IO2 (4.000 MiB/s) | 62,7 s | 28,3 s |
| Objeto S3 | não testado | 23,2 s |

Um modelo de 70B em FP8 tem perto de 70 GB de pesos, mais de quatro vezes o volume do teste, e leva proporcionalmente mais. Por isso a recomendação é manter as réplicas **já carregadas e servindo** (ativo-ativo), e não ligar uma instância fria só quando a principal cair. NVMe local rápido para os pesos também encurta a recuperação.

## Como dimensionar em N+1: exemplo prático

Imagine um chatbot interno com Llama 3.1 70B em FP8 que, em testes de carga, atende 20 consultas simultâneas por instância de 2 GPUs de 96 GB dentro da meta de latência. O pico medido é de 35 consultas simultâneas. (O método para chegar nesses números está em [quantos usuários por GPU um chatbot interno atende](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).)

| Item | Sem redundância | N+1 |
|---|---|---|
| Instâncias necessárias no pico | 2 (40 consultas) | 2 + 1 = 3 |
| Servidores (1 instância por servidor) | 2 | 3 |
| GPUs de 96 GB | 4 | 6 |
| Capacidade com 1 servidor fora | 20 consultas (abaixo do pico) | 40 consultas (acima do pico) |
| Manutenção sem janela de parada | Não | Sim |

Os 50% a mais de GPU no N+1 assustam no orçamento, mas há formas de reduzir o custo: usar a instância extra para cargas não críticas (avaliações, ingestão de RAG, jobs em lote) e preemptá-las quando houver falha, ou aceitar um fallback para modelo menor em vez de uma réplica completa. A decisão depende de quanto custa uma hora sem o assistente. Para fechar uma configuração equilibrada de servidores de inferência e máquinas de desenvolvimento, vale conversar sobre uma [workstation para IA sob medida](https://workstations.tyar.com.br/) para os times que testam os modelos antes de irem para produção.

## O que mais precisa ser redundante?

- **Energia:** fontes redundantes em cada servidor, circuitos separados e nobreak dimensionado para a carga real das GPUs; os cálculos estão em [nobreak para servidor de IA](https://blog.tyar.com.br/nobreak-para-servidor-de-ia-como-dimensionar/).
- **Rede:** duas portas por servidor em switches diferentes (bonding/LACP) e gateway em pelo menos dois nós com IP virtual.
- **Monitoramento:** sem métricas, a falha só aparece quando o usuário reclama. Erros XID, temperatura e ECC de cada GPU devem gerar alertas; veja [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).
- **Suporte de hardware:** com N+1, um contrato NBD costuma bastar; sem redundância, o atendimento em 4 horas passa a ser o seu RTO. A comparação está em [garantia de servidor NBD ou 4 horas](https://blog.tyar.com.br/garantia-de-servidor-nbd-ou-4-horas-qual-contratar/).
- **Modelos e configuração:** pesos e parâmetros versionados e iguais em todas as réplicas.

## Erros comuns

- **Chamar de alta disponibilidade um servidor com 8 GPUs.** Continua sendo um único servidor.
- **Dimensionar só para o pico.** Sem a instância extra, a primeira falha vira degradação para todos os usuários.
- **Réplica fria.** Ligar o modelo só depois da falha soma minutos de carga ao tempo de parada.
- **Health check só de "porta aberta".** O processo pode estar de pé com a GPU travada; o teste deve gerar uma resposta real curta.
- **Fallback para API externa sem avaliar LGPD.** Se o motivo do on-premise eram dados sensíveis, o failover para a nuvem quebra essa premissa.
- **Atualizar driver ou motor de inferência em todas as réplicas ao mesmo tempo.** Faça rolling update, uma instância por vez.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU, storage e clusters para IA, desenhando a redundância a partir da carga real: modelo, usuários simultâneos, metas de latência e tempo de parada aceitável. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [clusters para IA e HPC](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [DatacenterDynamics – Meta report details hundreds of GPU and HBM3 related interruptions to Llama 3 training run](https://www.datacenterdynamics.com/en/news/meta-report-details-hundreds-of-gpu-and-hbm3-related-interruptions-to-llama-3-training-run/)
- [Meta – The Llama 3 Herd of Models](https://arxiv.org/pdf/2407.21783)
- [LiteLLM – Load Balancing](https://docs.litellm.ai/docs/proxy/load_balancing)
- [LiteLLM – Fallbacks (Reliability)](https://docs.litellm.ai/docs/proxy/reliability)
- [LiteLLM – Health Check Routing](https://docs.litellm.ai/docs/proxy/health_check_routing)
- [vLLM – Production Stack release](https://vllm.ai/blog/2025-01-21-stack-release)
- [vLLM Production Stack – Prefix Aware Routing](https://docs.vllm.ai/projects/production-stack/en/latest/use_cases/prefix-aware-routing.html)
- [NVIDIA – Reducing Cold Start Latency for LLM Inference with NVIDIA Run:ai Model Streamer](https://developer.nvidia.com/blog/reducing-cold-start-latency-for-llm-inference-with-nvidia-runai-model-streamer/)
