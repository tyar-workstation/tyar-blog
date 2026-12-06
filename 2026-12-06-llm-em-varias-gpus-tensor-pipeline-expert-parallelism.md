---
title: "LLM em várias GPUs: tensor, pipeline ou expert parallelism?"
slug: "llm-em-varias-gpus-tensor-pipeline-expert-parallelism"
description: "Como rodar um LLM em várias GPUs: quando usar tensor, pipeline, data e expert parallelism no vLLM, o papel do NVLink e da rede e exemplos de servidor."
date: "2026-12-06"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["LLM em várias GPUs", "tensor parallelism", "pipeline parallelism", "expert parallelism", "vLLM", "NVLink", "MoE"]
focus_keyword: "llm em várias gpus"
link_terms: ["tensor parallelism", "pipeline parallelism", "expert parallelism", "inferência multi-GPU"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quando preciso rodar o LLM em mais de uma GPU?"
    a: "Quando os pesos do modelo mais o KV cache não cabem na memória de uma GPU, ou quando uma GPU não entrega a concorrência necessária. A documentação do vLLM resume: se o modelo cabe em uma GPU, a inferência distribuída provavelmente é desnecessária."
  - q: "Qual a diferença entre tensor parallelism e pipeline parallelism?"
    a: "Tensor parallelism divide cada camada do modelo entre as GPUs, que trocam dados a cada camada e por isso precisam de interconexão rápida como NVLink. Pipeline parallelism divide o modelo por blocos de camadas, comunica menos e aceita divisões desiguais, sendo indicado entre servidores ou em GPUs sem NVLink."
  - q: "Como configurar o vLLM em dois servidores com 8 GPUs cada?"
    a: "A prática comum descrita pelo vLLM é tensor_parallel_size igual ao número de GPUs por nó (8) e pipeline_parallel_size igual ao número de nós (2). Entre os nós, a documentação recomenda rede rápida, de preferência InfiniBand com GPUDirect RDMA."
  - q: "O que é expert parallelism?"
    a: "É a distribuição dos especialistas de um modelo MoE (como DeepSeek-V3) entre GPUs diferentes. No vLLM, ele é ativado com --enable-expert-parallel, normalmente junto com data parallelism, e o tamanho do grupo de experts é calculado como TP × DP."
---

# LLM em várias GPUs: tensor, pipeline ou expert parallelism?

Para rodar um LLM em várias GPUs, a regra prática do vLLM é: se o modelo cabe em uma GPU, não distribua; se cabe em um servidor com várias GPUs, use tensor parallelism; se precisa de mais de um servidor, combine tensor parallelism dentro de cada nó com pipeline parallelism entre os nós. Modelos MoE, como DeepSeek-V3, ganham uma quarta opção, o expert parallelism, que espalha os especialistas entre as GPUs. A escolha muda o hardware: tensor parallelism pede NVLink, enquanto pipeline parallelism tolera PCIe e rede entre servidores.

Este artigo aprofunda um dos pontos do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Distribua só quando o modelo mais o KV cache não cabem em uma GPU ou quando a concorrência exigida não é atendida.
- Tensor parallelism (TP) divide cada camada entre GPUs e comunica muito: funciona melhor com NVLink.
- Pipeline parallelism (PP) divide o modelo por camadas, comunica menos e aceita divisões desiguais: indicado entre servidores e em GPUs sem NVLink.
- Em vários nós, a prática comum no vLLM é TP = GPUs por nó e PP = número de nós, com InfiniBand e GPUDirect RDMA.
- Em modelos MoE, expert parallelism (EP) com data parallelism (DP) distribui os especialistas; no vLLM, EP = TP × DP.

## Por que dividir um LLM entre GPUs?

Um modelo precisa de memória para os pesos e para o KV cache, que guarda o contexto de cada conversa. Os pesos ocupam cerca de 2 bytes por parâmetro em BF16 e 1 byte em FP8: um modelo de 70B consome perto de 140 GB em BF16, praticamente toda a memória de uma H200 (141 GB), sem sobra para contexto. A primeira alternativa é reduzir a precisão, tema de [quantização de LLM em FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/). Quando nem a quantização resolve, ou quando sobra pouca memória para atender os usuários simultâneos, a saída é dividir o modelo.

A documentação do vLLM mostra no log de inicialização dois números que orientam essa decisão: o tamanho do KV cache em tokens e a "concorrência máxima" para o comprimento de contexto configurado. Se esses números ficam abaixo da demanda, a orientação é acrescentar GPUs ou nós.

## Quais são as formas de paralelismo na inferência?

| Estratégia | Como divide o modelo | Comunicação entre GPUs | Onde se encaixa |
|---|---|---|---|
| Tensor parallelism (TP) | Cada camada é fatiada entre as GPUs | Alta, a cada camada | Dentro de um servidor, de preferência com NVLink |
| Pipeline parallelism (PP) | Blocos de camadas em GPUs diferentes | Baixa, só entre estágios | Entre servidores; GPUs sem NVLink; divisões desiguais |
| Data parallelism (DP) | Cópias completas do modelo | Mínima | Quando o modelo cabe e o objetivo é mais vazão |
| Expert parallelism (EP) | Especialistas de modelos MoE em GPUs diferentes | Troca all-to-all entre GPUs | Modelos MoE grandes (DeepSeek, Qwen3 MoE) |

### Tensor parallelism: quando o modelo cabe em um servidor

É a primeira opção quando o modelo não cabe em uma GPU, mas cabe em um nó. O vLLM dá o exemplo direto: em um servidor com 4 GPUs, configure `tensor_parallel_size=4`. Como cada camada é calculada em pedaços, as GPUs trocam resultados parciais o tempo todo. Por isso a interconexão pesa: na H200, a NVIDIA informa 900 GB/s por GPU via NVLink (no módulo SXM ou na ponte de 2 ou 4 vias da H200 NVL), contra 128 GB/s do PCIe Gen5. A diferença entre os formatos está detalhada em [GPU PCIe ou SXM para servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

### Pipeline parallelism: entre servidores e sem NVLink

O pipeline parallelism coloca grupos de camadas em GPUs diferentes, e cada estágio passa só as ativações para o seguinte. Dois usos se destacam na documentação do vLLM:

- **Divisões desiguais**: se o número de GPUs não divide o modelo de forma uniforme, use `tensor_parallel_size=1` e `pipeline_parallel_size` igual ao número de GPUs, porque o PP aceita divisões desiguais.
- **GPUs sem NVLink**: para nós sem NVLink, como os de L40S, o vLLM sugere usar pipeline parallelism no lugar do tensor parallelism, reduzindo o tráfego pelo barramento PCIe.

Esse ponto vale para servidores com RTX PRO 6000 Blackwell Server Edition: a página da NVIDIA lista 96 GB GDDR7, 1.597 GB/s de banda e PCIe Gen5, sem NVLink. Em quatro dessas placas, testar PP (ou TP=2 com PP=2) contra TP=4 é parte obrigatória da validação.

### Vários servidores: TP dentro do nó, PP entre nós

Para modelos que não cabem em um nó, a prática comum descrita pelo vLLM é `tensor_parallel_size` igual ao número de GPUs por nó e `pipeline_parallel_size` igual ao número de nós. Exemplo da própria documentação: 2 nós com 8 GPUs cada usam TP=8 e PP=2. A orientação de dimensionamento é simples: acrescente GPUs e nós até haver memória suficiente para o modelo.

Em um nó, o vLLM usa multiprocessing do Python; entre nós, o padrão é o Ray. A rede entre os servidores precisa ser rápida, de preferência InfiniBand com GPUDirect RDMA. A documentação ensina a conferir com `NCCL_DEBUG=TRACE`: aparecer `NET/IB/GDRDMA` indica comunicação eficiente; `NET/Socket` indica TCP comum, que não é eficiente para tensor parallelism entre nós. Também alerta que o tráfego entre nós não é criptografado e deve ficar em rede privada. Como escolher NICs e banda por GPU está em [rede para servidor de IA](https://blog.tyar.com.br/rede-para-servidor-de-ia-nics-e-banda-por-gpu/).

### Expert parallelism: o caso dos modelos MoE

Modelos MoE ativam só alguns especialistas por token, mas todos precisam estar na memória. No vLLM, o expert parallelism é ativado com `--enable-expert-parallel` e normalmente combinado com data parallelism. O tamanho do grupo de experts é calculado automaticamente como EP = TP × DP. Com TP=1, as camadas de atenção são replicadas em cada réplica de DP; com TP maior que 1, a atenção é fatiada dentro de cada grupo.

O exemplo da documentação é o DeepSeek-V3-0324 em um único nó de 8 GPUs H200 com `--tensor-parallel-size 1 --data-parallel-size 8 --enable-expert-parallel`. Em dois nós, o vLLM usa backends all-to-all como o DeepEP (`deepep_high_throughput` para prefill e `deepep_low_latency` para decode) e, com InfiniBand ou RoCE, exige ajustes como `ulimit -l` ilimitado. Os requisitos de memória dos modelos MoE mais usados estão em [GPT-OSS, Qwen3 e DeepSeek: requisitos de hardware](https://blog.tyar.com.br/gpt-oss-qwen3-deepseek-requisitos-de-hardware/).

## Exemplos de dimensionamento

| Cenário | Memória necessária (pesos) | Hardware possível | Configuração inicial no vLLM |
|---|---|---|---|
| Modelo de 70B em FP8, poucos usuários | ~70 GB | 1× H200 (141 GB) | Sem paralelismo |
| Modelo de 70B em BF16 | ~140 GB + KV cache | 2× H200 com NVLink (282 GB) | TP=2 |
| Modelo de 70B em BF16 sem NVLink | ~140 GB + KV cache | 4× RTX PRO 6000 Server (384 GB) | Testar PP=4 e TP=2 + PP=2 contra TP=4 |
| Modelo maior que um nó | Acima da memória de 8 GPUs | 2 nós × 8 GPUs + InfiniBand | TP=8, PP=2 |
| MoE grande (DeepSeek-V3) | Centenas de GB | 1 nó com 8× H200 | DP=8 + EP (TP=1) |

Os valores de memória consideram só os pesos; o restante da VRAM vai para o KV cache, que define quantos usuários são atendidos. O ponto de partida é a tabela, mas a decisão final sai de um teste com o modelo, o contexto e a carga reais. Para essa etapa de prova de conceito, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com duas GPUs de 96 GB já permite comparar TP e PP antes de fechar o servidor de produção.

## Erros comuns

- **Distribuir sem necessidade.** Se o modelo cabe em uma GPU, várias réplicas independentes (data parallelism) costumam render mais que dividir o modelo.
- **Usar TP alto em GPUs PCIe sem testar PP.** Sem NVLink, a troca de dados a cada camada pode limitar a vazão.
- **Ligar servidores por Ethernet comum para TP entre nós.** Se o NCCL cair em `NET/Socket`, o desempenho despenca; entre nós, prefira PP e rede com RDMA.
- **Dimensionar só pelos pesos.** Sem sobra para KV cache, a configuração sobe, mas atende poucos usuários com contexto curto.
- **Tratar MoE como modelo denso.** Expert parallelism, backends all-to-all e ajustes de rede mudam o projeto do cluster.

## Como a Tyar pode ajudar

A Tyar projeta servidores e clusters de GPU para IA a partir do modelo, da estratégia de paralelismo, do contexto e do número de usuários de cada projeto, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos entregues.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os projetos de [cluster de GPU](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [vLLM – Parallelism and Scaling](https://docs.vllm.ai/en/stable/serving/parallelism_scaling/)
- [vLLM – Expert Parallel Deployment](https://docs.vllm.ai/en/latest/serving/expert_parallel_deployment.html)
- [NVIDIA H200](https://www.nvidia.com/en-us/data-center/h200/)
- [NVIDIA RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
