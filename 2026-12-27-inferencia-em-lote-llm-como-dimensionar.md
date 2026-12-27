---
title: "Inferência em lote com LLM: como dimensionar o servidor"
slug: "inferencia-em-lote-llm-como-dimensionar"
description: "Como dimensionar GPU para inferência em lote com LLM: vLLM run-batch, vazão offline do MLPerf, conta de horas por milhão de registros e erros comuns."
date: "2026-12-27"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["inferência em lote", "batch inference", "vLLM run-batch", "MLPerf Offline", "vazão de tokens", "LLM on-premise", "TensorRT-LLM"]
focus_keyword: "inferência em lote com LLM"
link_terms: ["inferência em lote", "batch inference com LLM", "processamento em lote com LLM", "vLLM run-batch"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é inferência em lote com LLM?"
    a: "É processar um conjunto grande de registros (chamados, contratos, cadastros, e-mails) de uma vez, sem usuário esperando a resposta. O objetivo é a maior vazão de tokens por segundo, e não a menor latência por pergunta, o que muda a forma de dimensionar e configurar a GPU."
  - q: "Quanto tempo uma GPU leva para processar 1 milhão de registros com um LLM?"
    a: "Depende do modelo e do tamanho de entrada e saída. Nos resultados MLPerf Inference v5.1 publicados pela Red Hat, uma H100 rodando Llama 3.1 8B em FP8 com vLLM gerou 5.777 tokens/s no cenário Offline (entradas médias de 778 tokens e saídas de 73). Nesse perfil, 1 milhão de registros leva cerca de 3,5 horas; numa L40S (1.642 tokens/s), cerca de 12 horas."
  - q: "O vLLM tem um modo próprio para processamento em lote?"
    a: "Sim. O comando vllm run-batch lê um arquivo JSONL no formato da Batch API da OpenAI e grava as respostas em outro JSONL, sem precisar subir um servidor HTTP. Ele aceita chat completions, completions, embeddings, score, rerank e transcrição de áudio, e pode ler e gravar arquivos por URL http/https."
  - q: "Vale mais a pena fazer o lote on-premise ou usar a Batch API de um provedor?"
    a: "A Batch API da OpenAI cobra 50% menos que a API síncrona, com janela de até 24 horas. Para lotes eventuais e sem dados sensíveis, pode bastar. Para lotes recorrentes, grandes volumes ou dados pessoais sob a LGPD, um servidor próprio com GPU tende a compensar e mantém os dados dentro da empresa."
---

# Inferência em lote com LLM: como dimensionar o servidor

Inferência em lote com LLM é rodar um modelo sobre milhares ou milhões de registros de uma vez (classificar chamados, extrair campos de contratos, resumir e-mails, padronizar cadastros), sem ninguém esperando a resposta na tela. O servidor é dimensionado pela vazão de tokens por segundo e pela janela disponível para terminar o lote, não pela latência: a conta é tokens totais do lote ÷ tokens/s da GPU = horas de processamento.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Em lote, o que importa é a vazão (tokens/s) e o prazo; latência por requisição deixa de ser o critério principal.
- O MLPerf chama esse perfil de cenário **Offline**: o sistema processa o conjunto inteiro de consultas de uma vez. Uma H100 com vLLM fez 5.777 tokens/s em Llama 3.1 8B FP8; uma L40S, 1.642 tokens/s.
- O tamanho da entrada pesa muito: no TensorRT-LLM, o mesmo Llama 70B FP8 em 2 H200 cai de 6.328 para 748 tokens/s de saída quando a entrada passa de 128 para 2.048 tokens.
- O vLLM tem o comando `run-batch`, que processa um arquivo JSONL no formato da Batch API da OpenAI.
- Lotes noturnos recorrentes aproveitam GPUs que ficariam ociosas fora do expediente, o que melhora o TCO do servidor.

## O que muda entre inferência interativa e inferência em lote?

Em um chatbot, cada usuário espera o primeiro token e a velocidade de leitura da resposta. Por isso se mede TTFT e tokens por segundo por usuário, como explicado em [benchmark de LLM: como medir TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/). Em lote, ninguém está olhando: o servidor pode empilhar o máximo de requisições que a memória permitir e trabalhar com a GPU saturada.

| Critério | Interativo (chatbot, copiloto) | Lote (batch) |
|---|---|---|
| Métrica principal | TTFT e tokens/s por usuário | Tokens/s totais e horas para concluir |
| Concorrência | Limitada pela latência aceitável | A maior que caiba na VRAM |
| Cenário MLPerf equivalente | Server (requisições em distribuição de Poisson, com limites de TTFT e TPOT) | Offline (conjunto inteiro processado de uma vez) |
| Horário | Expediente | Noite, fim de semana, janelas ociosas |
| Falha | Usuário vê erro | Reprocessar só os registros que falharam |

A diferença aparece nos números. Na submissão da Red Hat ao MLPerf Inference v5.1, a mesma H100 com Llama 3.1 8B fez 5.777 tokens/s no cenário Offline e 5.104 tokens/s no Server. Na L40S, foram 1.642 contra 1.207 tokens/s. Sem restrição de latência, a mesma GPU entrega mais.

## Como calcular o tempo de um lote?

A conta tem três passos:

1. **Conte os tokens do lote.** Registros × tokens de saída por registro (e anote a média de tokens de entrada, porque ela muda a vazão).
2. **Pegue uma vazão de referência** medida com perfil de entrada e saída parecido com o seu.
3. **Divida e compare com a janela.** Tokens de saída ÷ tokens/s = segundos. Some margem para falhas, carga do modelo e pós-processamento.

As referências públicas abaixo ajudam a estimar a ordem de grandeza. Elas usam carga máxima (o cliente do TensorRT-LLM envia requisições "a uma taxa infinita"), e a própria NVIDIA avisa que não devem ser tratadas como desempenho de pico garantido.

| Modelo | GPU | Entrada / saída (tokens) | Vazão de saída (tokens/s) | Fonte |
|---|---|---|---|---|
| Llama 3.1 8B FP8 | 1× L40S | ~778 / ~73 | 1.642 | MLPerf v5.1 Offline, vLLM (Red Hat) |
| Llama 3.1 8B FP8 | 1× H100 | ~778 / ~73 | 5.777 | MLPerf v5.1 Offline, vLLM (Red Hat) |
| Llama 3.1 8B FP8 | 1× H100 | 1.000 / 1.000 | 14.992 | TensorRT-LLM |
| Llama 3.1 8B FP8 | 1× H200 | 1.000 / 1.000 | 17.162 | TensorRT-LLM |
| Llama 3.3 70B FP8 | 2× H200 (TP2) | 128 / 128 | 6.328 | TensorRT-LLM |
| Llama 3.3 70B FP8 | 2× H200 (TP2) | 2.048 / 128 | 748 | TensorRT-LLM |
| Llama 3.3 70B FP4 | 1× B200 | 2.048 / 128 | 1.330 | TensorRT-LLM |

Repare na queda do 70B quando a entrada cresce: com 2.048 tokens de entrada e só 128 de saída, quase todo o trabalho da GPU vai para ler o documento (prefill), e a vazão de saída despenca. Em lotes de resumo ou extração de documentos longos, é a entrada que dimensiona o servidor. O mecanismo está detalhado em [KV cache e contexto longo: memória da GPU](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).

## Exemplos de dimensionamento

Os cenários usam as vazões da tabela acima. São estimativas para validar em piloto, não promessas de desempenho.

**1. Classificar 1 milhão de chamados de atendimento.** Entrada curta (texto do chamado) e saída curta (categoria, prioridade, resumo de uma linha), perfil próximo ao do MLPerf: ~73 tokens de saída por registro, ou 73 milhões de tokens. Com Llama 3.1 8B FP8:
- 1× H100 a 5.777 tokens/s: cerca de **3,5 horas**.
- 1× L40S a 1.642 tokens/s: cerca de **12,3 horas**.

Se o lote roda toda noite e a janela é de 8 horas, a H100 sobra; a L40S precisaria de duas placas ou de um modelo menor.

**2. Resumir 100 mil contratos com um modelo de 70B.** Entrada de ~2.048 tokens (trecho do contrato) e saída de 128 tokens: 12,8 milhões de tokens de saída.
- 2× H200 com Llama 3.3 70B FP8 (748 tokens/s): cerca de **4,8 horas**.
- 1× B200 com Llama 3.3 70B FP4 (1.330 tokens/s): cerca de **2,7 horas**.

Antes de escolher FP4, valide a qualidade dos resumos com contratos reais. As diferenças entre formatos estão em [NVFP4, FP8 ou INT8: qual precisão usar na inferência](https://blog.tyar.com.br/nvfp4-fp8-ou-int8-qual-precisao-usar-na-inferencia/).

**3. Gerar 50 mil textos longos (descrições de produto, relatórios).** Entrada e saída de 1.000 tokens: 50 milhões de tokens de saída. Com Llama 3.1 8B FP8, cerca de **55 minutos** em uma H100 (14.992 tokens/s) e **49 minutos** em uma H200 (17.162 tokens/s), segundo as tabelas do TensorRT-LLM.

Para pilotos e lotes menores, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma GPU profissional de 48 a 96 GB costuma bastar para medir a vazão real com seus dados antes de investir em servidor.

## Que software usar para rodar o lote?

O **vLLM** tem um modo próprio: `vllm run-batch` lê um arquivo JSONL em que cada linha é uma requisição no formato da Batch API da OpenAI (`custom_id`, `method`, `url`, `body`) e grava as respostas em outro JSONL, na ordem de entrada. Segundo a documentação, ele aceita `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/score`, `/rerank` e transcrição/tradução de áudio, e pode ler e gravar arquivos por URL http/https (para S3, a documentação sugere URLs pré-assinadas).

Isso tem uma vantagem prática: um lote preparado para a Batch API de um provedor de nuvem roda on-premise com pouca ou nenhuma mudança no formato. Para extrair o máximo da GPU, motores como TensorRT-LLM e SGLang também são opções; a comparação está em [vLLM, SGLang ou TensorRT-LLM: qual motor de inferência](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

## Lote on-premise ou Batch API na nuvem?

A Batch API da OpenAI cobra 50% menos que a API síncrona, com janela de conclusão de 24 horas, até 50.000 requisições e 200 MB por arquivo, e limites de taxa separados das chamadas normais. Para um lote eventual sem dados sensíveis, é uma alternativa simples.

O servidor próprio ganha quando:

- o lote é **recorrente** (diário ou semanal) e ocupa GPUs que ficariam paradas à noite;
- os registros têm **dados pessoais ou sigilosos** (chamados de clientes, contratos, prontuários), em que manter tudo dentro da empresa simplifica a LGPD;
- o volume de tokens é alto e previsível, o que facilita comparar custo por milhão de tokens.

A metodologia de comparação está em [LLM próprio ou API: custo por milhão de tokens](https://blog.tyar.com.br/llm-proprio-ou-api-custo-por-milhao-de-tokens/). Para lotes com digitalização e OCR, veja também [análise de documentos com IA on-premise](https://blog.tyar.com.br/analise-de-documentos-com-ia-on-premise-hardware/).

## Erros comuns

- **Usar benchmark interativo para dimensionar lote.** Números com limite de latência subestimam a vazão possível; números Offline superestimam o que um chatbot entrega. Use o cenário certo.
- **Contar só os tokens de saída.** Entradas longas reduzem muito a vazão de saída, como mostra a queda de 6.328 para 748 tokens/s no 70B.
- **Mandar uma requisição por vez.** Sem concorrência alta, a GPU fica ociosa. Em lote, envie o arquivo inteiro ou centenas de requisições simultâneas.
- **Escolher o modelo maior sem testar o menor.** Classificação e extração simples muitas vezes funcionam com 8B, que processa várias vezes mais registros por hora que um 70B.
- **Não registrar o `custom_id`.** Sem identificador por linha, não há como reprocessar só o que falhou nem cruzar a resposta com o registro de origem.
- **Dividir a GPU entre lote e chatbot no mesmo horário.** O lote satura a memória e degrada a latência dos usuários. Agende o lote fora do expediente ou separe GPUs.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, de workstations para medir a vazão de um piloto a servidores com várias GPUs para lotes diários de milhões de registros. Com mais de 25 anos de experiência e mais de 3.600 projetos, partimos do volume de registros, do tamanho médio de entrada e saída, da janela de processamento e dos requisitos de LGPD para dimensionar GPU, memória, storage e energia, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [vLLM – Offline Inference with the OpenAI Batch file format](https://docs.vllm.ai/en/stable/examples/features/openai_batch/)
- [OpenAI – Batch API guide](https://developers.openai.com/api/docs/guides/batch)
- [NVIDIA TensorRT-LLM – Performance Overview](https://nvidia.github.io/TensorRT-LLM/1.0.0rc6/performance/perf-overview.html)
- [Red Hat – Efficient and reproducible LLM inference: Red Hat MLPerf Inference v5.1 results](https://www.redhat.com/en/blog/efficient-and-reproducible-llm-inference-red-hat-mlperf-inference-v51-results)
