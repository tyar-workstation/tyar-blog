---
title: "Agentes de IA on-premise: infraestrutura e hardware necessários"
slug: "agentes-de-ia-on-premise-infraestrutura-e-hardware"
description: "Agentes de IA on-premise consomem até 15x mais tokens que um chat. Veja como dimensionar GPU, KV cache, memória da CPU e storage para rodá-los na empresa."
date: "2026-12-04"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["agentes de IA", "IA agêntica", "LLM on-premise", "prefix caching", "KV cache", "vLLM", "offload de KV cache"]
focus_keyword: "agentes de IA on-premise"
link_terms: ["agentes de IA", "IA agêntica", "prefix caching", "offload de KV cache"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Agentes de IA precisam de mais hardware que um chatbot?"
    a: "Sim. Segundo a Anthropic, agentes usam cerca de 4 vezes mais tokens que interações de chat, e sistemas com vários agentes cerca de 15 vezes mais. Cada passo reenvia todo o contexto acumulado ao modelo, o que pressiona principalmente a memória da GPU e o KV cache."
  - q: "O que é prefix caching e por que importa para agentes?"
    a: "É a reutilização do KV cache de trechos de prompt já processados quando uma nova requisição começa com o mesmo prefixo. Como cada turno de um agente repete o histórico anterior, a taxa de acerto do cache passa de 96% em traces reais de agentes de código, segundo o vLLM, e evita recalcular a maior parte do prompt."
  - q: "Vale a pena colocar mais memória RAM no servidor de IA para agentes?"
    a: "Em muitos casos, sim. Servidores de inferência como vLLM, TensorRT-LLM e NVIDIA Dynamo conseguem mover o KV cache da GPU para a memória da CPU (e até para SSD NVMe) entre os turnos, preservando o cache enquanto o agente espera a resposta de uma ferramenta."
  - q: "Qual métrica usar para dimensionar um servidor para agentes?"
    a: "Tarefas concluídas por hora, e não apenas tokens por segundo. A NVIDIA mostra que contar tokens reaproveitados do cache pode inflar a vazão por GPU em cerca de cinco vezes em relação aos tokens realmente calculados."
---

# Agentes de IA on-premise: infraestrutura e hardware necessários

Agentes de IA on-premise precisam de mais memória de GPU, de um servidor de inferência com prefix caching e, cada vez mais, de memória RAM e SSD NVMe para guardar o KV cache entre os passos. A razão é o volume: segundo a Anthropic, agentes usam cerca de 4 vezes mais tokens que um chat, e sistemas com vários agentes, cerca de 15 vezes mais. Dimensionar um servidor para agentes como se fosse um chatbot leva a filas, latência alta e GPUs recalculando o mesmo contexto o tempo todo.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Um agente chama o modelo dezenas de vezes por tarefa e reenvia o contexto acumulado a cada chamada: o prompt de entrada domina, a saída é curta.
- Em traces reais de agentes de código, a mediana foi de 43 turnos por sessão, 142 mil tokens de entrada e 444 de saída por chamada, com acerto de prefix cache acima de 96% (vLLM/SemiAnalysis).
- A memória da GPU vira o gargalo: o KV cache de uma única sessão longa pode ocupar dezenas de GB.
- Memória da CPU e SSD NVMe passam a fazer parte do dimensionamento, como camadas de offload do KV cache.
- Meça tarefas concluídas por hora, não só tokens por segundo.

## O que muda quando a empresa passa do chatbot para agentes?

Um chatbot responde a uma pergunta e espera a próxima. Um agente recebe um objetivo ("analise estes contratos e preencha a planilha", "corrija este bug") e executa um ciclo: o modelo decide uma ação, chama uma ferramenta (busca, banco de dados, terminal, API interna), recebe o resultado e chama o modelo de novo. Como descreve o blog do vLLM, cada turno acrescenta o último resultado de ferramenta ao contexto acumulado e envia tudo de volta ao modelo.

Isso muda o perfil de carga em quatro pontos:

| Característica | Chatbot interno | Agente de IA |
|---|---|---|
| Chamadas ao modelo por tarefa | 1 por mensagem | Dezenas (mediana de 43 turnos em agentes de código, segundo o vLLM) |
| Tamanho do prompt | Pergunta + histórico curto + trechos do RAG | Instruções, definições de ferramentas e todo o histórico de ações; a NVIDIA cita cerca de 32 mil tokens só de prompt de sistema e ferramentas no Claude Code |
| Relação entrada/saída | Respostas de centenas de tokens | Mediana de 142 mil tokens de entrada para 444 de saída por chamada nos traces do AgentX |
| Pausas | Usuário lendo ou digitando | Ferramentas executando, de 2 a 30 segundos por chamada segundo a documentação do NVIDIA Dynamo |

Na prática, o servidor de um agente passa a maior parte do tempo processando prompts longos (prefill) e precisa lembrar o contexto de cada sessão entre um passo e outro. O dimensionamento de um chatbot, que explicamos em [quantos usuários um chatbot interno atende por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/), é o ponto de partida, mas não basta.

## Por que o prefix caching é obrigatório para agentes?

Prefix caching guarda o KV cache de blocos de prompt já processados e o reaproveita quando uma nova requisição começa com o mesmo prefixo. Nos agentes, quase todo o prompt de um turno é igual ao do turno anterior. Os números publicados mostram o tamanho do ganho:

- **vLLM / SemiAnalysis AgentX:** acerto de prefix cache acima de 96% em sessões reais de agentes de código.
- **NVIDIA Dynamo:** em sessões do Claude Code, as chamadas seguintes ao mesmo worker têm de 85% a 97% de acerto; uma sessão de 42 chamadas leu 891 mil tokens do cache e gravou 76 mil.

Sem cache, a GPU recalcula centenas de milhares de tokens já vistos a cada passo. Com cache, processa só o trecho novo. Por isso, o servidor de inferência tem de suportar prefix caching e batching contínuo; é um dos motivos para usar vLLM em produção, como mostramos em [vLLM ou Ollama: qual usar para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

O cache só ajuda enquanto está na memória. A documentação do Dynamo alerta que pausas de ferramentas de 2 a 30 segundos podem fazer o prefixo ser descartado pela política LRU quando a GPU está cheia. E o blog do vLLM observa que, como muitos turnos chegam logo depois do anterior, o próximo turno costuma encontrar o prefixo ainda na mesma GPU, desde que o roteamento mande a sessão para lá.

## Quanta memória de GPU uma sessão de agente ocupa?

O KV cache por token é fixo para cada modelo (2 × camadas × cabeças KV × dimensão da cabeça × bytes). Usando os valores em BF16 calculados no artigo sobre chatbot interno:

| Modelo | KV cache por token (BF16) | Sessão de 32 mil tokens | Sessão de 128 mil tokens |
|---|---|---|---|
| Qwen3 8B | 144 KiB | 4,5 GiB | 18 GiB |
| Llama 3.1 70B | 320 KiB | 10 GiB | 40 GiB |

Uma única sessão de agente com 128 mil tokens num modelo de 70B ocupa 40 GiB de KV cache, além dos pesos. Em uma GPU de 96 GB (RTX PRO 6000 Blackwell) com o 70B quantizado em FP8, não sobra espaço para duas sessões dessas. Quantizar o KV cache em FP8 reduz essa memória pela metade; o efeito da precisão está em [quantização de LLM: FP8, INT4 e memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

Duas consequências práticas:

1. **Contexto longo custa caro.** Agentes que compactam o histórico economizam memória: a NVIDIA cita o agente principal do Claude Code reduzindo cerca de 175 mil tokens para cerca de 40 mil.
2. **GPUs com mais memória rendem mais agentes simultâneos.** É aqui que H200 (141 GB) ou B200/B300 se justificam frente a placas menores, como comparamos em [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).

## Memória RAM e SSD também entram na conta?

Sim. Quando o KV cache não cabe na GPU, os servidores de inferência modernos movem blocos para camadas mais lentas em vez de descartá-los. A documentação do NVIDIA Dynamo descreve a hierarquia: memória da GPU (latência de nanossegundos), DRAM da CPU (microssegundos), NVMe local e storage remoto via RDMA (milissegundos), com os blocos fluindo da GPU para a CPU e para o disco automaticamente. O vLLM, no trabalho com o AgentX, também passou a fazer offload do KV cache entre turnos, inclusive para discos e nós só com CPU.

Para o projeto de hardware, isso significa:

- **RAM generosa no servidor de GPU**, para servir de segunda camada de cache, e não apenas o mínimo para o sistema operacional.
- **SSD NVMe enterprise local** com folga, como terceira camada.
- **CPUs que não travem o agendador.** O blog do vLLM relata que modelos híbridos multiplicam o trabalho de CPU para montar e consultar as chaves do cache, a ponto de a equipe tirar esse trabalho do caminho crítico do escalonador.

Além disso, as ferramentas dos agentes (navegador, execução de código, consultas ao ERP) rodam em CPU, normalmente em contêineres isolados. Planeje núcleos e memória para elas, de preferência em servidores separados do servidor de inferência; a orquestração com Kubernetes está em [Kubernetes com GPU para IA: GPU Operator e DRA](https://blog.tyar.com.br/kubernetes-com-gpu-para-ia-gpu-operator-e-dra/).

## Exemplos de dimensionamento

Cenários de referência para ordem de grandeza; o número de sessões simultâneas deve ser confirmado em teste de carga com traces do próprio agente.

| Cenário | Modelo típico | Ponto de partida de hardware | Atenção especial |
|---|---|---|---|
| Piloto de agente para um departamento (relatórios, triagem de chamados) | 8B a 32B em FP8 | Workstation ou servidor com 1 GPU de 48 a 96 GB | Limitar o contexto e compactar histórico |
| Agentes de código para um time de desenvolvimento | 30B a 70B em FP8 | Servidor com 2 a 4 GPUs de 96 a 141 GB | Prefix caching, roteamento por sessão, RAM para offload |
| Agentes para várias áreas, com subagentes em paralelo | Modelos grandes, MoE | Servidor HGX com 8 GPUs | Mais memória de GPU por sessão, rede rápida e monitoramento |

Para o piloto, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 48 a 96 GB permite medir turnos por tarefa, tamanho de contexto e acerto de cache com o agente real antes de comprar um servidor. Para agentes de programação, o artigo sobre [copiloto de código on-premise](https://blog.tyar.com.br/copiloto-de-codigo-on-premise-hardware/) detalha o caso de autocompletar e chat de código.

## Erros comuns

- **Medir só tokens por segundo.** A NVIDIA mostra que contar tokens reaproveitados do cache pode reportar uma vazão por GPU cerca de cinco vezes maior que contar apenas os tokens realmente calculados. Meça tarefas concluídas por hora por GPU e por usuário.
- **Dimensionar como chatbot.** O agente faz dezenas de chamadas por tarefa; o volume de tokens multiplica.
- **Desligar ou ignorar o prefix caching.** Sem ele, cada passo recalcula o histórico inteiro.
- **Economizar RAM no servidor de GPU.** É ela que segura o KV cache entre os turnos quando a GPU enche.
- **Rodar as ferramentas no mesmo host da inferência sem limites.** Execução de código e navegadores disputam CPU com o servidor de inferência.
- **Não monitorar.** Acompanhe ocupação do KV cache, acerto de cache e fila com o [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, de workstations para pilotos a servidores com várias GPUs para agentes usados pela empresa inteira. Com mais de 25 anos de experiência e mais de 3.600 projetos, dimensionamos GPU, memória, storage e rede a partir do modelo, do tamanho de contexto e do número de agentes simultâneos, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Anthropic – How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [vLLM – vLLM x AgentX: Optimizing for Real-World Agentic Serving](https://vllm.ai/blog/2026-09-08-vllm-agentx?lang=en-US)
- [NVIDIA Dynamo – Agentic inference](https://docs.nvidia.com/dynamo/v1.2.1/digest/agentic-inference.md)
- [NVIDIA TensorRT-LLM – Evaluating Agentic Serving with Trace Replay and Job-Level Metrics](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog27_Evaluating_Agentic_Serving_with_Trace_Replay_and_Job_Level_Metrics.html)
- [vLLM – Automatic Prefix Caching](https://docs.vllm.ai/en/stable/design/prefix_caching/)
