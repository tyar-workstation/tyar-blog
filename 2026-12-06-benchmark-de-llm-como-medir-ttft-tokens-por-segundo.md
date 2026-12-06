---
title: "Benchmark de LLM: como medir TTFT, tokens/s e usuários por GPU"
slug: "benchmark-de-llm-como-medir-ttft-tokens-por-segundo"
description: "Como fazer benchmark de LLM on-premise: TTFT, ITL, tokens/s e req/s, ferramentas GuideLLM e AIPerf, varredura de carga e SLO para validar o servidor."
date: "2026-12-06"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["benchmark de LLM", "TTFT", "inter-token latency", "GuideLLM", "NVIDIA AIPerf", "vLLM", "teste de carga de IA"]
focus_keyword: "benchmark de llm"
link_terms: ["benchmark de LLM", "teste de carga de LLM", "TTFT e ITL", "GuideLLM"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quais métricas usar no benchmark de um LLM?"
    a: "As principais são TTFT (tempo até o primeiro token), ITL ou TPOT (tempo médio entre tokens), latência ponta a ponta, tokens por segundo do sistema, tokens por segundo por usuário e requisições por segundo. Olhe sempre os percentis p95 e p99, não só a média."
  - q: "Qual ferramenta usar para testar a carga de um servidor de LLM?"
    a: "As mais usadas são o GuideLLM, do projeto vLLM, o NVIDIA AIPerf, sucessor oficial do GenAI-Perf, e o comando vllm bench serve. Todas enviam requisições para um endpoint compatível com a API da OpenAI e medem TTFT, ITL e throughput."
  - q: "Qual TTFT é aceitável para um chatbot?"
    a: "A Red Hat recomenda TTFT abaixo de 200 ms para aplicações de chat. Para outros casos, o alvo deve ser combinado com quem usa o serviço: um processamento em lote tolera segundos, um autocomplete de código precisa de respostas muito mais rápidas."
  - q: "Por que o throughput para de crescer quando aumento a concorrência?"
    a: "Segundo a NVIDIA, o throughput do sistema satura perto do tamanho máximo de batch, enquanto a latência continua subindo. Acima desse ponto as requisições entram em fila e o TTFT cresce sem ganho de tokens por segundo."
---

# Benchmark de LLM: como medir TTFT, tokens/s e usuários por GPU

Um benchmark de LLM bem feito mede quatro coisas sob carga realista: o tempo até o primeiro token (TTFT), o tempo entre tokens (ITL), os tokens e requisições por segundo do servidor e os percentis dessas latências. O teste certo varia a concorrência de 1 até um pouco acima do tamanho máximo de batch e mostra em que ponto o servidor ainda cumpre o seu SLO. É esse número, e não o pico de tokens por segundo, que diz quantos usuários a GPU atende.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- TTFT mede a espera até a resposta começar; ITL mede a fluidez da geração; os dois pesam mais para o usuário do que o throughput total.
- O throughput do sistema cresce com a concorrência até saturar perto do batch máximo; depois disso só a latência aumenta.
- Use GuideLLM, NVIDIA AIPerf ou `vllm bench serve`, sempre com streaming ligado e tamanhos de entrada e saída do seu caso real.
- Reporte p95 e p99. Média esconde fila e cauda de latência.
- O resultado útil é "quantas req/s o servidor sustenta dentro do SLO", que vira o número de usuários e de GPUs.

## Quais métricas importam em um benchmark de LLM?

A NVIDIA, no artigo de conceitos de benchmark de LLM, define as métricas que as ferramentas usam:

| Métrica | O que mede | Quando importa |
|---|---|---|
| TTFT (time to first token) | Fila + processamento do prompt (prefill) + rede até o primeiro token | Chat e qualquer interface com streaming |
| ITL / TPOT | Tempo médio entre tokens consecutivos, sem o primeiro | Fluidez da resposta; custo da fase de decode |
| Latência ponta a ponta | TTFT + tempo de geração | Quando o sistema precisa da resposta inteira (JSON, agentes, lote) |
| Tokens/s do sistema | Total de tokens de saída por segundo, somando todas as requisições | Capacidade do servidor |
| Tokens/s por usuário | Tokens de saída ÷ latência ponta a ponta (tende a 1/ITL) | Experiência individual |
| Requisições/s | Requisições concluídas ÷ duração do teste | Dimensionamento de usuários |

Dois detalhes evitam comparações erradas. Primeiro, o TTFT cresce com o tamanho do prompt, porque o modelo precisa processar toda a entrada antes de gerar; um teste com prompts de 128 tokens não diz nada sobre um [RAG com prompts de milhares de tokens](https://blog.tyar.com.br/rag-na-empresa-infraestrutura-necessaria/). Segundo, as ferramentas calculam de forma diferente: no GenAI-Perf o ITL exclui o primeiro token, no LLMPerf ele entra na média. Compare sempre números da mesma ferramenta.

A Modal argumenta que, para dimensionar, requisições por segundo é uma métrica melhor que tokens por segundo, porque tokens/s cria uma falsa equivalência entre cargas com tamanhos de entrada e saída muito diferentes.

## Por que o throughput para de crescer?

Quando a concorrência sobe, o servidor agrupa mais requisições no mesmo batch e o total de tokens/s aumenta, até saturar. Segundo a NVIDIA, o throughput do sistema satura perto do tamanho máximo de batch, enquanto a latência continua subindo. Se a concorrência passa de "batch máximo × réplicas ativas", as requisições entram em fila e o TTFT dispara.

Na prática, o gráfico que interessa é latência (p95 de TTFT e ITL) contra requisições por segundo. O ponto ótimo de operação fica antes do joelho da curva, onde o SLO ainda é cumprido. O quanto de memória sobra para o KV cache define onde fica esse joelho, por isso [quantização FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/) costuma deslocá-lo para a direita.

## Quais ferramentas usar?

| Ferramenta | Origem | Pontos fortes |
|---|---|---|
| GuideLLM | Projeto vLLM | Perfis synchronous, concurrent, users, throughput, constant, poisson e sweep; saída em JSON e CSV |
| NVIDIA AIPerf | NVIDIA (sucessor oficial do GenAI-Perf) | Arquitetura multiprocesso, chegadas constant/poisson/gamma, replay de traces, métricas de GPU via DCGM |
| vllm bench serve | vLLM | Embutido no vLLM; controla taxa de requisições e concorrência máxima e reporta TTFT, TPOT, ITL, latência e goodput |

Todas falam com endpoints compatíveis com a API da OpenAI, então servem tanto para vLLM quanto para outros servidores. Se você ainda está escolhendo o motor de inferência, veja [vLLM ou Ollama para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

Um teste de varredura no GuideLLM, segundo o README do projeto, fica assim:

```
guidellm run \
  --backend kind=openai_http,target=http://localhost:8000 \
  --profile kind=sweep \
  --constraint kind=max_duration,seconds=30 \
  --data kind=synthetic_text,prompt_tokens=256,output_tokens=128
```

O sweep roda primeiro um teste síncrono (uma requisição por vez, a latência mínima), depois um teste de throughput (tudo em paralelo, a capacidade máxima) e em seguida taxas intermediárias, para mapear a curva completa.

## Como montar um benchmark que representa a sua carga

1. **Defina o perfil de tokens.** A NVIDIA dá ordens de grandeza: geração com entrada na casa de 100 tokens e saída na casa de 1.000; sumarização com entrada na casa de 1.000 e saída na casa de 100; raciocínio com saída de 1.000 a 10.000 tokens. Meça os seus logs em vez de chutar.
2. **Ligue o streaming.** A documentação do AIPerf é direta: sem streaming não há como medir TTFT e ITL.
3. **Fixe o tamanho da saída.** Use `ignore_eos` e um mínimo de tokens; sem isso, o modelo para quando quiser e o número de tokens gerados vira só uma sugestão.
4. **Evite cache artificial.** Se o mesmo prompt se repete, o prefix caching infla o resultado. A Red Hat usa um conjunto de prompts maior que o número de requisições para que nenhum se repita.
5. **Varra a concorrência.** De 1 até um valor pouco acima do batch máximo. Para simular usuários reais, use também chegadas Poisson a uma taxa fixa.
6. **Reporte percentis.** A Red Hat olha sempre p95 e p99: uma diferença grande entre média e p95 indica problema de cauda.
7. **Rode tempo suficiente.** Um teste rápido de 30 requisições é só fumaça; a Red Hat sugere de centenas a milhares de requisições ou um teste limitado por tempo.
8. **Monitore a GPU durante o teste.** Uso, memória e potência mostram se o gargalo é computação, memória ou o próprio cliente. Veja como no artigo sobre [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## Do benchmark ao dimensionamento: exemplo prático

O raciocínio é sempre o mesmo: SLO → req/s sustentada → número de servidores.

No exemplo da Red Hat com GuideLLM, o SLO de chat era TTFT abaixo de 200 ms. A implantação testada cumpriu o SLO em 99% das requisições até cerca de 10,69 req/s, então um servidor atende com segurança cerca de 10 req/s. Para 1.000 req/s seriam necessários cerca de 100 servidores iguais.

Para traduzir req/s em pessoas, estime quantas requisições cada usuário ativo faz por minuto no seu caso (chat, copiloto, análise de documentos) e quantos usuários estarão ativos no horário de pico. A conta completa por modelo e por GPU está em [quantos usuários um chatbot interno atende por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/). Se o modelo não cabe em uma placa, repita o teste com a divisão final entre GPUs, porque a comunicação entre elas muda o ITL; os modos estão em [LLM em várias GPUs](https://blog.tyar.com.br/llm-em-varias-gpus-tensor-pipeline-expert-parallelism/).

A Modal sugere uma regra de bolso para estimar o tempo até o último token: p90 do TTFT + p90 do ITL × número de tokens de saída.

Com a curva em mãos, fica fácil comparar configurações antes da compra, seja um servidor com várias GPUs ou uma [workstation para IA sob medida](https://workstations.tyar.com.br/) para a equipe validar modelos localmente.

## Erros comuns

- **Comparar tokens/s de testes com perfis diferentes.** Prompt curto e saída longa geram números que não valem para RAG.
- **Medir só com concorrência 1.** A Modal lembra que operar no modo de latência mínima é uma forma muito cara de rodar um motor de LLM; o resultado não diz quantos usuários a GPU atende.
- **Usar só a média.** Cinco usuários em cada cem podem esperar muito mais que o normal sem que a média mostre.
- **Esquecer a qualidade.** Depois de quantizar, rode também uma avaliação de acurácia (por exemplo, lm_eval). Benchmark de desempenho e avaliação de qualidade são testes diferentes.
- **Taxa fixa acima da capacidade.** Com taxa de requisições maior que o throughput, a fila cresce sem limite e o teste mede só a fila.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations para IA com consultoria desde o primeiro contato. Com mais de 25 anos de experiência e mais de 3.600 projetos, ajudamos a definir o perfil de carga, o SLO e a configuração de GPU que atende o número de usuários do seu projeto. Conheça as soluções de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [cluster de GPU](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [NVIDIA – LLM Benchmarking: Fundamental Concepts](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts)
- [NVIDIA – Benchmarking LLM Inference at Scale with AIPerf](https://developer.nvidia.com/blog/benchmarking-llm-inference-at-scale-with-aiperf)
- [GuideLLM – README (vLLM project)](https://github.com/vllm-project/guidellm)
- [Red Hat – GuideLLM: Evaluate LLM deployments for real-world inference](https://developers.redhat.com/articles/2025/06/20/guidellm-evaluate-llm-deployments-real-world-inference)
- [Red Hat – Measure what matters: benchmarking and evaluation](https://developers.redhat.com/learning/learn:openshift-ai:get-started-vllm/resource/resources:measure-what-matters-benchmarking-and-evaluation)
- [Modal – How do I benchmark an LLM engine?](https://modal.com/llm-almanac/how-to-benchmark)
- [vLLM – benchmarks serve (documentação)](https://docs.vllm.ai/en/v0.13.0/api/vllm/benchmarks/serve/)
