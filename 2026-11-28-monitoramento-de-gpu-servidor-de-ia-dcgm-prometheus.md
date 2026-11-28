---
title: "Monitoramento de GPU em servidores de IA: DCGM e Prometheus"
slug: "monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus"
description: "Como monitorar GPUs em servidores de IA com DCGM, Prometheus e Grafana: métricas certas, erros Xid, KV cache do vLLM e alertas que evitam GPU ociosa."
date: "2026-11-28"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["monitoramento de GPU", "NVIDIA DCGM", "dcgm-exporter", "Prometheus e Grafana", "MLOps", "erros Xid", "métricas vLLM"]
focus_keyword: "monitoramento de GPU"
link_terms: ["monitoramento de GPU", "DCGM", "erros Xid", "métricas do vLLM"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual ferramenta usar para monitorar GPUs NVIDIA em servidores de IA?"
    a: "O padrão é o NVIDIA DCGM com o dcgm-exporter, que expõe as métricas das GPUs no formato do Prometheus (por padrão na porta 9400, em /metrics). O Prometheus armazena as séries e o Grafana monta os painéis e alertas."
  - q: "Utilização de GPU em 100% significa que a GPU está bem aproveitada?"
    a: "Não necessariamente. A métrica DCGM_FI_DEV_GPU_UTIL mede a porcentagem de tempo em que pelo menos um kernel estava rodando, não quanto da GPU estava ocupada. Um kernel pequeno pode marcar 100%. Para medir aproveitamento real, use métricas de profiling como DCGM_FI_PROF_SM_ACTIVE e DCGM_FI_PROF_PIPE_TENSOR_ACTIVE."
  - q: "Quais métricas do vLLM devo acompanhar em produção?"
    a: "As principais são vllm:time_to_first_token_seconds (tempo até o primeiro token), vllm:time_per_output_token_seconds, vllm:num_requests_waiting (fila), vllm:gpu_cache_usage_perc (uso do KV cache, onde 1 significa 100%) e vllm:num_preemptions_total."
  - q: "O que fazer quando aparece o erro Xid 79?"
    a: "O Xid 79 indica que a GPU caiu do barramento PCIe e o driver não consegue mais acessá-la. A orientação da NVIDIA é drenar o nó, coletar o nvidia-bug-report.sh e abrir chamado com o fornecedor do sistema."
---

# Monitoramento de GPU em servidores de IA: DCGM e Prometheus

Monitoramento de GPU em servidores de IA é feito, na prática, com o NVIDIA DCGM coletando métricas de cada placa, o dcgm-exporter publicando essas métricas para o Prometheus e o Grafana exibindo painéis e disparando alertas. Somando as métricas do servidor de inferência (como o vLLM), a equipe passa a ver três coisas: se as GPUs estão trabalhando de verdade, se os usuários estão esperando e se algum hardware está começando a falhar.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/), que reúne todos os temas do assunto.

## Resumo rápido

- A pilha mais comum é DCGM + dcgm-exporter + Prometheus + Grafana; o exportador publica as métricas na porta 9400, em `/metrics`.
- "GPU utilization" mede tempo com kernel rodando, não capacidade usada; para eficiência real, olhe `SM_ACTIVE` e `PIPE_TENSOR_ACTIVE`.
- Em LLMs, as métricas de experiência do usuário vêm do servidor de inferência: tempo até o primeiro token, fila e uso do KV cache.
- Erros Xid, linhas de memória remapeadas e temperatura são os sinais precoces de falha de hardware.
- O `dcgmi diag` valida um nó antes de colocá-lo em produção ou depois de um incidente.

## Por que monitorar GPU é diferente de monitorar um servidor comum?

Em um servidor de virtualização, CPU, RAM e disco contam quase toda a história. Em um servidor de IA, a maior parte do investimento está nas GPUs, e elas têm métricas próprias que o sistema operacional não enxerga: memória da GPU (framebuffer), clock dos SMs, atividade dos Tensor Cores, erros de ECC, tráfego em NVLink e PCIe.

Sem esses dados, duas perguntas ficam sem resposta: as GPUs estão ociosas (capital parado) ou saturadas (usuários esperando)? É essa resposta que embasa decisões como adicionar GPUs, mudar a quantização ou mover cargas entre servidores, o mesmo raciocínio usado ao comparar [GPU na nuvem e servidor próprio pelo TCO](https://blog.tyar.com.br/gpu-na-nuvem-ou-servidor-proprio-para-ia-tco/): utilização real é a variável que mais pesa na conta.

## Como funciona a pilha DCGM + Prometheus + Grafana?

| Camada | Função | Observação |
|---|---|---|
| NVIDIA DCGM | Coleta telemetria e saúde das GPUs no nó | Também roda diagnósticos (`dcgmi diag`) |
| dcgm-exporter | Converte as métricas do DCGM para o formato Prometheus | Porta padrão 9400, em `/metrics`; coleta a cada 30 s por padrão |
| Prometheus | Armazena as séries temporais e avalia regras de alerta | Também coleta o `/metrics` do vLLM |
| Grafana | Painéis por GPU, por nó e por serviço | Alertas por e-mail, chat ou plantão |

Em servidores isolados, o dcgm-exporter roda como serviço ou contêiner. Em clusters Kubernetes, é comum rodá-lo como DaemonSet em cada nó com GPU; a escolha do orquestrador é discutida em [Slurm ou Kubernetes para cluster de GPU](https://blog.tyar.com.br/slurm-ou-kubernetes-cluster-gpu/).

## Quais métricas de GPU acompanhar?

As métricas abaixo estão no conjunto padrão ou opcional do dcgm-exporter, segundo a documentação da NVIDIA:

| Objetivo | Métrica | O que indica |
|---|---|---|
| Ocupação | `DCGM_FI_DEV_GPU_UTIL` | % do tempo com pelo menos um kernel em execução |
| Eficiência real | `DCGM_FI_PROF_SM_ACTIVE` | Fração de ciclos em que um SM tem ao menos um warp atribuído (opcional) |
| Uso de Tensor Cores | `DCGM_FI_PROF_PIPE_TENSOR_ACTIVE` | Fração de ciclos com o pipeline tensor ativo |
| Banda de memória | `DCGM_FI_PROF_DRAM_ACTIVE` | Fração de ciclos com a interface de memória transferindo dados |
| Memória da GPU | `DCGM_FI_DEV_FB_USED` / `DCGM_FI_DEV_FB_FREE` | Framebuffer usado e livre, em MiB |
| Térmico | `DCGM_FI_DEV_GPU_TEMP` / `DCGM_FI_DEV_MEMORY_TEMP` | Temperatura da GPU e da memória, em °C |
| Energia | `DCGM_FI_DEV_POWER_USAGE` | Consumo instantâneo, em W |
| Clock | `DCGM_FI_DEV_SM_CLOCK` | Frequência dos SMs; quedas sob carga sugerem limitação térmica ou de energia |
| Saúde | `DCGM_FI_DEV_XID_ERRORS` | Último erro Xid registrado pelo driver |
| Memória com defeito | `DCGM_FI_DEV_UNCORRECTABLE_REMAPPED_ROWS`, `DCGM_FI_DEV_ROW_REMAP_FAILURE` | Linhas remapeadas por erro incorrigível e falha de remapeamento |
| Interconexão | `DCGM_FI_DEV_NVLINK_BANDWIDTH_TOTAL`, `DCGM_FI_DEV_PCIE_REPLAY_COUNTER` | Tráfego NVLink e retransmissões no PCIe |

### Por que 100% de utilização pode enganar?

A definição do NVML para utilização de GPU é a porcentagem de tempo em que um ou mais kernels estavam executando. Ela mede tempo, não capacidade: um kernel pequeno que ocupa poucos SMs pode fazer o painel mostrar 100%. Por isso, a documentação de profiling do DCGM usa a atividade dos SMs como referência: um valor de 0,8 ou mais é necessário (mas não suficiente) para uso eficiente, e abaixo de 0,5 provavelmente indica uso ineficiente. Combine `SM_ACTIVE` com `PIPE_TENSOR_ACTIVE` e `DRAM_ACTIVE` para saber se o gargalo é computação ou memória, o que ajuda a decidir, por exemplo, se vale testar outra precisão numérica.

### Energia e temperatura: o elo com o datacenter

`POWER_USAGE` e `GPU_TEMP` mostram se o rack entrega o que o projeto previu. Clock dos SMs caindo enquanto a temperatura sobe é sinal de que a refrigeração não acompanha a carga. Se isso acontece, revise o projeto elétrico e térmico descrito em [energia e refrigeração para servidor com GPU](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/).

## Quais métricas do LLM mostram a experiência do usuário?

As métricas de GPU não dizem se o chatbot está lento. Para isso, colete também o `/metrics` do servidor de inferência. No vLLM, os principais são:

| Métrica do vLLM | O que mede | Quando agir |
|---|---|---|
| `vllm:time_to_first_token_seconds` | Tempo até o primeiro token (histograma) | Subida indica fila ou prompts longos |
| `vllm:time_per_output_token_seconds` | Tempo por token gerado | Define a "velocidade de digitação" percebida |
| `vllm:e2e_request_latency_seconds` | Latência total da requisição | Base para metas de nível de serviço |
| `vllm:num_requests_running` / `vllm:num_requests_waiting` | Requisições em execução e na fila | Fila crescente = capacidade insuficiente |
| `vllm:gpu_cache_usage_perc` | Uso do KV cache (1 = 100%) | Perto de 1, novas requisições esperam ou são preemptadas |
| `vllm:num_preemptions_total` | Preempções acumuladas | Crescimento contínuo indica falta de memória para o contexto |

Se a fila cresce enquanto o KV cache está cheio, o limite é memória da GPU, não computação. As saídas são quantizar, reduzir o contexto máximo, adicionar GPUs ou trocar o servidor de inferência; a comparação entre opções está em [vLLM ou Ollama para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

## Erros Xid: o que significam e como reagir?

O Xid é um relatório de erro do driver NVIDIA gravado no log do kernel (procure por `NVRM: Xid`). O dcgm-exporter expõe o último código em `DCGM_FI_DEV_XID_ERRORS`. Os mais relevantes, segundo o guia de triagem da NVIDIA:

| Xid | Significado | Ação recomendada |
|---|---|---|
| 79 | GPU caiu do barramento PCIe | Drenar o nó e abrir chamado com o fornecedor |
| 48 | Erro ECC de bit duplo (DBE) | Se seguido de 63/64: drenar, esperar o fim dos jobs e resetar a GPU; senão, rodar diagnósticos de campo |
| 63 / 64 | Evento (ou falha) de registro de remapeamento de linhas | 63: reiniciar quando conveniente; 64 em A100: reiniciar o nó imediatamente |
| 94 / 95 | Erro ECC contido / não contido (A100) | 94: reiniciar a aplicação; 95 sem MIG: reiniciar o nó imediatamente |
| 13 / 43 | Exceção do motor gráfico / falha induzida por software | Normalmente erro da aplicação; rodar diagnósticos DCGM para descartar hardware |

Ao abrir chamado, a NVIDIA recomenda anexar a saída do `nvidia-bug-report.sh`, os logs do diagnóstico DCGM e, em sistemas HGX, os logs do Fabric Manager. A memória ECC é o que permite detectar e registrar esses erros; o tema aparece também em [memória ECC em workstation](https://blog.tyar.com.br/memoria-ecc-em-workstation-vale-a-pena/).

## Diagnóstico antes da produção: dcgmi diag

O DCGM traz suítes de diagnóstico em três níveis: 1 (curto), 2 (médio) e 3 (longo). O nível 3 (`dcgmi diag -r 3`) estressa o sistema por cerca de 30 minutos e é o indicado para aceitar um servidor novo ou validar um nó após troca de peça. Os níveis curtos servem como checagem antes de iniciar jobs.

## Exemplo prático: servidor de inferência com 4 GPUs

Um servidor com 4 GPUs atendendo um chatbot interno com vLLM:

1. **Coleta:** dcgm-exporter no nó (porta 9400) e `/metrics` do vLLM, ambos no mesmo Prometheus.
2. **Painel de capacidade:** `SM_ACTIVE`, `FB_USED` e `gpu_cache_usage_perc` por GPU, com média semanal.
3. **Painel de experiência:** percentis de `time_to_first_token_seconds` e `num_requests_waiting` por horário.
4. **Alertas de saúde:** qualquer Xid novo, `ROW_REMAP_FAILURE` diferente de zero, clock dos SMs caindo com temperatura alta.
5. **Leitura:** fila e KV cache altos no horário de pico com `SM_ACTIVE` baixo fora dele indicam que o problema é concorrência em picos, não falta de GPU o dia inteiro.

Esse histórico vira a base para o próximo dimensionamento. Ao especificar uma máquina nova, seja um servidor ou uma [workstation para IA sob medida](https://workstations.tyar.com.br/) para a equipe de ciência de dados, prefira GPUs de linha profissional com ECC e suporte completo ao DCGM.

## Erros comuns

- **Olhar só `GPU_UTIL`.** Ela mede tempo ocupado, não aproveitamento.
- **Monitorar a GPU e não o serviço.** Usuários percebem fila e tempo até o primeiro token, não temperatura.
- **Não alertar sobre Xid e remapeamento de memória.** São os primeiros sinais de falha física.
- **Pular o `dcgmi diag -r 3` na entrega.** Defeitos de fábrica aparecem melhor sob estresse controlado do que em produção.
- **Guardar pouco histórico.** Sem semanas de dados, não dá para provar a necessidade de mais GPUs.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores com GPU prontos para produção, com consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 18.700 máquinas entregues. Conheça as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores da Tyar](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – DCGM Exporter Metrics](https://docs.nvidia.com/datacenter/dcgm/latest/reference/dcgm-exporter-metrics.html)
- [NVIDIA – GPU Debug Guidelines: GPU Node Triage](https://docs.nvidia.com/deploy/gpu-debug-guidelines/latest/gpu-node-triage.html)
- [NVIDIA – Xid Errors](https://docs.nvidia.com/deploy/xid-errors/archive/index.html)
- [vLLM – Production Metrics](https://docs.vllm.ai/en/v0.9.0/usage/metrics.html)
- [Last9 – NVIDIA DCGM Exporter: Setup and GPU Metrics Guide](https://last9.io/blog/dcgm-exporter)
