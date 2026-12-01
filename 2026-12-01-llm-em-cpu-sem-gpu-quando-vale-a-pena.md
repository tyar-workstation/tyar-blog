---
title: "LLM em CPU, sem GPU: quando vale a pena na empresa"
slug: "llm-em-cpu-sem-gpu-quando-vale-a-pena"
description: "Dá para rodar LLM em CPU, sem GPU? Veja benchmarks em EPYC e Xeon 6, o papel da banda de memória, modelos MoE e quando a GPU volta a ser obrigatória."
date: "2026-12-01"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["LLM em CPU", "inferência sem GPU", "llama.cpp", "vLLM CPU", "AMD EPYC", "Intel Xeon 6", "gpt-oss"]
focus_keyword: "llm em cpu"
link_terms: ["LLM em CPU", "inferência sem GPU", "rodar LLM sem GPU", "banda de memória da CPU"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Dá para rodar um LLM só em CPU, sem placa de vídeo?"
    a: "Sim. Ferramentas como llama.cpp, Ollama e o backend de CPU do vLLM rodam modelos em processadores de servidor. Em um teste da Leaseweb com dois AMD EPYC 9334, modelos de 7B a 20B quantizados em 4 bits geraram de 20 a 28 tokens por segundo para um único usuário."
  - q: "O que limita a velocidade de um LLM em CPU?"
    a: "A geração de tokens (decode) é limitada principalmente pela banda de memória, porque cada token exige ler os pesos ativos do modelo. Já o processamento do prompt (prefill) é limitado por capacidade de cálculo, onde aceleradores como AMX e bibliotecas como ZenDNN ajudam."
  - q: "CPU ou GPU para inferência: qual é mais rápida?"
    a: "A GPU. No mesmo teste em FP16, uma NVIDIA L4 entregou cerca do dobro de tokens por segundo de um servidor com dois EPYC 9334. A diferença cresce com muitos usuários simultâneos e modelos maiores, porque GPUs como a H200 têm 4,8 TB/s de banda de memória."
  - q: "Quais modelos funcionam melhor em CPU?"
    a: "Modelos pequenos (até cerca de 20B) quantizados e modelos MoE, que ativam só parte dos parâmetros por token. O gpt-oss-120b tem 117B de parâmetros, mas apenas 5,1B ativos por token; o gpt-oss-20b tem 3,6B ativos e roda em 16 GB de memória."
---

# LLM em CPU: quando dá para rodar IA sem GPU na empresa

Sim, é possível rodar um LLM em CPU, sem GPU, e para modelos pequenos ou MoE quantizados o resultado é usável: servidores com AMD EPYC ou Intel Xeon 6 entregam de 20 a 30 tokens por segundo por usuário em modelos de 8B a 20B. A CPU atende bem tarefas em lote, pilotos e poucos usuários; para chat com muita concorrência, contexto longo ou modelos acima de 20B sem quantização, a GPU continua sendo a escolha certa.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Funciona:** llama.cpp, Ollama e o vLLM com backend de CPU rodam LLMs em processadores de servidor, sem placa de vídeo.
- **Desempenho medido:** 20 a 28 tokens/s em modelos de 7B a 20B (Q4) em dois EPYC 9334; perto de 30 tokens/s por usuário com Llama 3 8B em Xeon 6, com até 8 usuários.
- **O gargalo é a memória:** a geração de tokens depende da banda de memória, e uma CPU tem ordens de grandeza menos banda que uma GPU de data center.
- **Modelos MoE ajudam:** o gpt-oss-120b tem 117B de parâmetros, mas só 5,1B ativos por token.
- **Quando não usar:** atendimento em tempo real para muitos usuários, contexto longo e modelos grandes sem quantização.

## Por que alguém rodaria LLM em CPU?

Três motivos aparecem com frequência em projetos corporativos:

1. **Aproveitar servidores existentes.** Muitas empresas já têm hosts de virtualização com dezenas de núcleos e centenas de GB de RAM ociosos fora do horário comercial.
2. **Pilotos e provas de conceito.** Validar um caso de uso (resumo de documentos, classificação de e-mails, extração de dados) antes de investir em GPU.
3. **Cargas em lote.** Processar milhares de documentos durante a noite não exige latência baixa, só vazão suficiente dentro da janela.

Há também o caso de edge e filiais, onde energia e espaço são limitados. Para esse cenário, veja também nosso artigo sobre [hardware para edge AI e inferência local](https://blog.tyar.com.br/edge-ai-hardware-para-inferencia-local/).

## O que limita a velocidade de um LLM em CPU?

A inferência tem duas fases com gargalos diferentes:

- **Prefill (processar o prompt):** é paralelizável e limitado por **cálculo**. Aqui entram os aceleradores de matriz, como o Intel AMX, e bibliotecas otimizadas, como o ZenDNN da AMD.
- **Decode (gerar cada token):** é limitado pela **banda de memória**, porque cada token novo exige ler os pesos ativos do modelo e o KV cache.

Isso explica a diferença para a GPU. Um AMD EPYC 9005 tem 12 canais de DDR5-6400 por soquete, o que dá cerca de 614 GB/s teóricos (12 canais × 6.400 MT/s × 8 bytes). A NVIDIA informa 1.597 GB/s para a RTX PRO 6000 Blackwell Server Edition e 4,8 TB/s para a H200.

| Hardware | Memória | Banda de memória |
|---|---|---|
| AMD EPYC 9005 (1 soquete) | até 6 TB DDR5 (2DPC) | ~614 GB/s teóricos (cálculo) |
| NVIDIA RTX PRO 6000 Blackwell Server Edition | 96 GB GDDR7 | 1.597 GB/s |
| NVIDIA H200 | 141 GB HBM3e | 4,8 TB/s |

A vantagem da CPU é a **capacidade**: cabe muito mais modelo na RAM do servidor do que na VRAM de uma placa. A desvantagem é a **velocidade** de leitura dessa memória.

Para escolher entre as plataformas de processador, veja nosso comparativo [Xeon 6 ou AMD EPYC para servidor](https://blog.tyar.com.br/xeon-6-ou-amd-epyc-qual-processador-para-servidor/).

## Quanto desempenho um servidor sem GPU entrega?

Os números abaixo vêm de testes públicos, com hardware e métodos diferentes; não devem ser comparados linha a linha.

| Teste | Hardware | Modelo e precisão | Resultado |
|---|---|---|---|
| Leaseweb (llama.cpp, 1 usuário) | 2× EPYC 9334 (32 núcleos cada) | 7B a 20B em Q4 | 20 a 28 tokens/s; tempo até o 1º token de 3,6 a 4,8 s |
| Leaseweb (FP16, 1 usuário) | 2× EPYC 9334 | DeepSeek-R1 8B / gpt-oss-20b | 8,1 / 26,2 tokens/s |
| Leaseweb (FP16, 1 usuário) | NVIDIA L4 | DeepSeek-R1 8B / gpt-oss-20b | 16,7 / 58,6 tokens/s |
| Lenovo Press (vLLM CPU) | Xeon 6960P e 6972P | Llama 3 8B, BF16 | perto de 30 tokens/s por usuário com 1 a 8 usuários; TTFT abaixo de 200 ms |
| Lenovo Press (vLLM CPU, 128 usuários) | Xeon 6972P / 6732P | Llama 3 8B, BF16 | TTFT de 1,9 a 2,0 s / cerca de 4,8 s |
| AMD (llama.cpp + ZenDNN, prefill em lote) | EPYC 9755 (1 soquete) | gpt-oss-20B, BF16 | 2.589 tokens/s de prompt, 2,18× o backend padrão |

Três leituras práticas:

- **Para um usuário, a CPU é usável.** 20 a 30 tokens/s é mais rápido que a leitura humana.
- **A GPU de entrada já dobra a vazão.** No teste da Leaseweb, a L4 entregou cerca de 2× os tokens/s dos dois EPYC.
- **Concorrência pesa.** Com 128 usuários, o tempo até o primeiro token passa de segundos, mesmo em Xeon 6 de 96 núcleos.

## Por que modelos MoE combinam com CPU?

Em um modelo denso, todos os parâmetros são lidos a cada token. Em um modelo **MoE (mixture of experts)**, só alguns "especialistas" são ativados. Segundo o card oficial, o **gpt-oss-120b** tem 117B de parâmetros, mas apenas **5,1B ativos** por token, e cabe em uma GPU de 80 GB com quantização MXFP4. O **gpt-oss-20b** tem 21B de parâmetros, 3,6B ativos, e roda em 16 GB de memória.

Como o decode depende de quantos bytes são lidos por token, um MoE com poucos parâmetros ativos gera tokens muito mais rápido em CPU que um modelo denso do mesmo tamanho total. A RAM precisa comportar o modelo inteiro, mas a banda só é consumida pela parte ativa.

A quantização tem efeito parecido: reduz os bytes lidos por token. Detalhamos formatos e perdas no artigo sobre [quantização de LLM em FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

## Qual software usar para rodar LLM em CPU?

| Ferramenta | Indicada para | Observação |
|---|---|---|
| llama.cpp / Ollama | Pilotos, poucos usuários, modelos GGUF | Ampla compatibilidade; ZenDNN acelera o prefill em EPYC |
| vLLM (backend CPU) | API compatível com OpenAI, vários usuários | Usado nos testes da Lenovo com Xeon 6 |

Se o projeto pode migrar para GPU depois, começar com vLLM facilita a transição, porque a API e a configuração se mantêm. Comparamos as duas abordagens em [vLLM ou Ollama para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

## Como dimensionar um servidor de IA sem GPU

Para configurar o hardware, siga esta ordem:

1. **Preencha todos os canais de memória.** Com 12 canais por soquete, use 12 (ou 24 em dois soquetes) módulos iguais. Deixar canais vazios corta a banda, e a banda define os tokens/s.
2. **Use a memória mais rápida suportada.** DDR5-6400 em 1 DIMM por canal no EPYC 9005; no Xeon 6, a Intel anuncia RDIMM de 8.000 MT/s em SKUs selecionados, com até 20% mais banda total que 6.400 MT/s.
3. **Dimensione a RAM pelo modelo + KV cache + sistema.** Um modelo de 20B em 4 bits ocupa pouco mais de 10 GB; o KV cache cresce com contexto e número de usuários.
4. **Prefira CPUs com acelerador de matriz** (AMX no Xeon, suporte BF16 no EPYC Zen 5) para reduzir o tempo de prefill em prompts longos, como em RAG.
5. **Deixe espaço para GPU.** Um chassi com slots PCIe e fonte para receber placas depois evita trocar o servidor quando o uso crescer.

**Exemplo prático:** uma empresa quer resumir 5.000 contratos por noite com um modelo de 8B. A CPU atende se a janela comportar o volume: com prompts longos, o prefill domina, e cada execução individual pode levar segundos. Já um chatbot interno para 200 pessoas em horário de pico pede GPU; veja os números em [quantos usuários cabem por GPU em um chatbot interno](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).

Se o caso de uso for desenvolvimento individual, uma estação com muita RAM e uma GPU de entrada costuma render mais que um servidor só com CPU. Avaliamos isso caso a caso ao montar uma [workstation para IA sob medida](https://workstations.tyar.com.br/).

## CPU ou GPU: como escolher

| Cenário | CPU | GPU |
|---|---|---|
| Piloto / prova de conceito | Indicada | Opcional |
| Processamento em lote noturno | Indicada | Mais rápida |
| Chat interno com até poucos usuários simultâneos | Viável com modelo pequeno ou MoE | Indicada |
| Atendimento em tempo real com muitos usuários | Não indicada | Indicada |
| Modelos acima de 20B sem quantização | Não indicada | Indicada |
| Contexto longo (RAG com muitos documentos) | Prefill lento | Indicada |

Quando o volume justifica a GPU, o próximo passo é escolher a placa; comparamos as principais em [RTX PRO 6000 Blackwell ou H200](https://blog.tyar.com.br/rtx-pro-6000-blackwell-ou-h200-qual-gpu-para-ia/).

## Erros comuns

- **Medir só com um usuário.** O desempenho de um único stream esconde a queda de tempo de resposta com dezenas de usuários.
- **Deixar canais de memória vazios.** Comprar menos módulos de maior capacidade reduz a banda e, com ela, os tokens/s.
- **Usar modelo denso grande em FP16.** Em CPU, quantização ou MoE é praticamente obrigatório.
- **Ignorar o prefill.** Em RAG, prompts de milhares de tokens fazem o tempo até o primeiro token passar de segundos.
- **Comparar CPU e GPU só pelo preço do equipamento.** O custo por token e a energia por token também entram na conta.

## Como a Tyar pode ajudar

A Tyar dimensiona servidores para IA com e sem GPU, a partir do modelo, do número de usuários e do volume de dados. Com mais de 25 anos de experiência e mais de 18.700 máquinas entregues, ajudamos a decidir se o piloto cabe em CPU e a preparar a máquina para receber GPUs depois. Conheça nossas soluções de [infraestrutura para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Leaseweb: AMD EPYC LLM Inference Benchmark](https://blog.leaseweb.com/2026/04/05/amd-epyc-llm-inference-benchmark-cpu-vs-gpu/)
- [Lenovo Press: Power-Efficient LLM Inference with Intel Xeon 6 Processors](https://lenovopress.lenovo.com/lp2463-power-efficient-llm-inference-with-intel-xeon-6-processors)
- [AMD: Accelerate llama.cpp on AMD EPYC with ZenDNN](https://www.amd.com/en/developer/resources/technical-articles/2026/llama-cpp-on-amd-epyc.html)
- [AMD EPYC 9005 Series datasheet](https://www.amd.com/content/dam/amd/en/documents/epyc-business-docs/datasheets/amd-epyc-9005-series-processor-datasheet.pdf)
- [Intel: Memory Bandwidth May Be the Most Overlooked AI Performance Metric](https://www.intel.com/content/www/us/en/newsroom/opinion/artificial-intelligence/memory-bandwidth-may-be-most-overlooked-ai-performance-metric.html)
- [Hugging Face: openai/gpt-oss-120b](https://huggingface.co/openai/gpt-oss-120b)
- [NVIDIA RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
- [NVIDIA H200](https://www.nvidia.com/en-us/data-center/h200/)
