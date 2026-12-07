---
title: "vLLM, SGLang ou TensorRT-LLM: qual motor de inferência usar"
slug: "vllm-sglang-ou-tensorrt-llm-motor-de-inferencia"
description: "vLLM, SGLang, TensorRT-LLM, TGI ou llama.cpp? Compare motores de inferência LLM com benchmarks em H100, hardware suportado e quando usar cada um."
date: "2026-12-07"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["motor de inferência LLM", "vLLM", "SGLang", "TensorRT-LLM", "TGI", "llama.cpp", "RadixAttention"]
focus_keyword: "motor de inferência LLM"
link_terms: ["motor de inferência", "SGLang", "TensorRT-LLM", "RadixAttention"]
reading_time: 8
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual o melhor motor de inferência LLM para servidor on-premise?"
    a: "Não existe um vencedor universal. Em benchmarks públicos de 2026 em H100, vLLM, SGLang e TensorRT-LLM ficaram próximos e se alternaram na liderança conforme modelo, contexto e concorrência. vLLM é o padrão mais versátil, SGLang se destaca em cargas com prefixo compartilhado e TensorRT-LLM extrai o máximo de GPUs NVIDIA em troca de mais tempo de preparo."
  - q: "O Hugging Face TGI ainda é uma boa opção?"
    a: "Para projetos novos, não. O repositório oficial informa que o text-generation-inference está em modo de manutenção, aceitando apenas correções pequenas, e recomenda vLLM, SGLang ou motores locais como llama.cpp e MLX."
  - q: "TensorRT-LLM roda em GPU AMD?"
    a: "Não. A documentação define o TensorRT-LLM como biblioteca para acelerar inferência em GPUs NVIDIA. Para GPUs AMD, vLLM e SGLang têm suporte, e o llama.cpp oferece backend HIP."
  - q: "Trocar de motor de inferência muda o hardware que preciso comprar?"
    a: "Em geral, muda menos do que o modelo, a quantização e o número de usuários simultâneos. Mas o motor restringe o fabricante de GPU (TensorRT-LLM é só NVIDIA), os formatos de quantização disponíveis e quanto da VRAM livre vira capacidade de atendimento."
---

# vLLM, SGLang ou TensorRT-LLM: qual motor de inferência usar

O motor de inferência LLM é o software que carrega o modelo na GPU e atende as requisições. Em 2026, a escolha prática para servidores on-premise está entre **vLLM** (padrão versátil e multiplataforma), **SGLang** (forte em cargas com prefixo compartilhado, como RAG e agentes) e **TensorRT-LLM** (máximo desempenho em GPUs NVIDIA, com mais tempo de preparo). O TGI entrou em modo de manutenção, e o llama.cpp segue como opção para workstations e borda.

Este artigo aprofunda um dos pontos do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Em dois benchmarks independentes de 2026 em H100, vLLM, SGLang e TensorRT-LLM ficaram próximos; o vencedor mudou conforme modelo, contexto e concorrência.
- TensorRT-LLM liderou vazão com Llama 3.3 70B em FP8, mas levou cerca de 28 minutos para compilar o engine, contra cerca de 1 minuto de vLLM e SGLang.
- O Hugging Face TGI está em modo de manutenção; o próprio projeto recomenda vLLM, SGLang, llama.cpp ou MLX.
- TensorRT-LLM é exclusivo de GPUs NVIDIA; vLLM e SGLang também rodam em AMD e outras plataformas.
- Escolha o motor antes de fechar o hardware: ele define fabricante de GPU, formatos de quantização e o teste de carga que valida o projeto.

## O que um motor de inferência faz e por que ele importa?

Entre o modelo e o usuário existe uma camada que decide como as requisições são agrupadas na GPU, como a memória do KV cache é dividida entre conversas e como o modelo é repartido entre várias placas. É essa camada que transforma uma GPU de 80 GB em um servidor que atende 5 ou 100 pessoas ao mesmo tempo.

Os motores de produção compartilham três ideias centrais:

- **Batching contínuo** (no TensorRT-LLM, *in-flight batching*): novas requisições entram no lote sem esperar as anteriores terminarem.
- **KV cache paginado**: a memória de contexto é alocada em blocos, o que reduz desperdício e aumenta a concorrência.
- **Paralelismo multi-GPU**: tensor, pipeline e, em modelos MoE, expert parallelism, tema que detalhamos em [como rodar LLM em várias GPUs](https://blog.tyar.com.br/llm-em-varias-gpus-tensor-pipeline-expert-parallelism/).

Se a dúvida é entre um motor de produção e uma ferramenta local, o comparativo [vLLM ou Ollama](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/) cobre esse degrau anterior. Aqui o foco é a escolha entre os motores de produção.

## Comparativo: vLLM, SGLang, TensorRT-LLM, TGI e llama.cpp

| Motor | Destaques técnicos | Hardware | Situação | Melhor para |
|---|---|---|---|---|
| vLLM | PagedAttention, batching contínuo, prefix caching, speculative decoding, API compatível com OpenAI | GPUs NVIDIA e AMD, CPUs, Intel Gaudi, TPU, entre outros | Ativo | Padrão para a maioria dos servidores |
| SGLang | RadixAttention (reuso de prefixo), prefix caching, paralelismo multi-GPU | NVIDIA, AMD, Intel Xeon, Google TPU, Ascend, Moore Threads | Ativo; projeto declara uso em mais de 400 mil GPUs | RAG, agentes, prompts com prefixo repetido |
| TensorRT-LLM | In-flight batching, KV cache paginado com reuso de blocos, FP8 (H100+) e FP4 (B200), speculative decoding (EAGLE, MTP, NGram), base PyTorch | Somente GPUs NVIDIA | Ativo | Extrair o máximo de GPUs NVIDIA em produção estável |
| TGI (Hugging Face) | Servidor de inferência do ecossistema Hugging Face | NVIDIA e outros | Modo de manutenção | Só ambientes legados |
| llama.cpp | Quantização inteira de 1,5 a 8 bits (GGUF), servidor compatível com OpenAI | CUDA, HIP, Metal, SYCL, Vulkan e CPU (AVX/AVX512/AMX) | Ativo | Workstation, borda, prototipagem |

Dois pontos dessa tabela costumam pesar na compra. Primeiro, **TensorRT-LLM amarra o projeto à NVIDIA**; quem avalia GPUs AMD, como discutido em [AMD Instinct ou NVIDIA para IA](https://blog.tyar.com.br/amd-instinct-ou-nvidia-para-ia-mi355x/), precisa planejar com vLLM ou SGLang. Segundo, **os formatos de quantização dependem do motor e da geração da GPU**: o TensorRT-LLM informa FP8 a partir da H100 e FP4 na B200; a compatibilidade completa por formato está em [quantização de LLM: FP8, INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

### Por que o TGI saiu da lista?

O README oficial do projeto informa: o text-generation-inference "está agora em modo de manutenção" e passará a aceitar apenas correções pequenas, melhorias de documentação e manutenção leve. O próprio Hugging Face recomenda vLLM e SGLang, além de motores locais como llama.cpp e MLX. Para quem ainda roda TGI, a migração para vLLM ou SGLang é o caminho natural, já que os dois expõem API compatível com OpenAI.

## O que os benchmarks de 2026 mostram?

Os dois testes abaixo são públicos, recentes e usam H100. Ambos foram publicados por empresas que alugam GPU, então valem como referência, não como veredito.

### Teste 1: Llama 3.3 70B em FP8, uma H100 SXM5 (Spheron)

Versões: vLLM v0.18.0, TensorRT-LLM v1.2.0 e SGLang v0.5.9. Entrada média de 512 tokens e saída de 256.

| Requisições simultâneas | vLLM (tok/s) | TensorRT-LLM (tok/s) | SGLang (tok/s) |
|---|---|---|---|
| 1 | 120 | 130 | 125 |
| 10 | 650 | 710 | 680 |
| 50 | 1.850 | 2.100 | 1.920 |
| 100 | 2.400 | 2.780 | 2.460 |

Com 100 requisições, o TTFT p95 foi de 1.450 ms no vLLM, 1.280 ms no TensorRT-LLM e 1.380 ms no SGLang, com uso de VRAM praticamente igual (78 a 79 GB). A diferença operacional apareceu na partida: cerca de 62 s para o vLLM, 58 s para o SGLang e **cerca de 28 minutos** para o TensorRT-LLM, por causa da compilação do engine.

### Teste 2: Qwen em uma e duas H100 (Jarvis Labs)

Com Qwen2.5-7B em uma H100 e Qwen3-30B-A3B e Qwen3-32B em duas, o resultado foi outro. Na carga ShareGPT, o vLLM teve a maior vazão nos três modelos (por exemplo, 9.361 tok/s contra 6.091 do SGLang e 5.569 do TensorRT-LLM no Qwen3-30B-A3B com 360 requisições). Com contexto longo (RULER 16K), as vazões ficaram próximas, e o SGLang teve a menor latência entre tokens nos modelos de 7B e 30B-A3B. A conclusão do autor: o vLLM é "a escolha padrão mais forte", com a ressalva de que os resultados dependem da carga e da configuração.

**Leitura prática:** os motores estão a poucos pontos percentuais um do outro na maioria dos cenários. A diferença real vem do seu modelo, do tamanho do contexto e da concorrência. Por isso, o teste de carga no hardware candidato, com as métricas descritas em [benchmark de LLM: como medir TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/), vale mais que qualquer ranking.

## Como escolher o motor de inferência

1. **Comece pelo vLLM** se não houver um motivo forte para outro. É o mais versátil, roda em vários fabricantes e liderou ou empatou na maior parte dos testes.
2. **Teste o SGLang** se a carga repete prefixos longos: prompts de sistema extensos, RAG com os mesmos documentos, agentes com várias chamadas encadeadas. É o cenário para o qual a RadixAttention foi pensada.
3. **Considere o TensorRT-LLM** quando a GPU é NVIDIA, o modelo é estável e cada ponto de vazão importa. Planeje o tempo de compilação no processo de atualização de modelos.
4. **Use llama.cpp (ou Ollama)** em workstations, notebooks e borda, onde quantização GGUF e suporte a CPU, Metal e Vulkan contam mais que concorrência.
5. **Evite iniciar projetos em TGI**, que está em manutenção.

### Exemplo de dimensionamento

Um assistente interno com RAG, modelo de 70B em FP8 e pico de 50 usuários simultâneos com perguntas curtas: no teste da Spheron, uma H100 entregou de 1.850 a 2.100 tok/s nesse nível de concorrência, ou cerca de 37 a 42 tok/s por usuário, dependendo do motor. Se os documentos recuperados aumentam muito o contexto, a vazão cai e o KV cache cresce; aí a decisão passa a ser entre mais VRAM por GPU ou mais GPUs, não entre motores.

Para validar motor, modelo e quantização antes de investir em servidor, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 48 a 96 GB permite rodar vLLM e SGLang com os dados reais da empresa e medir latência e qualidade.

## Erros comuns

- **Escolher o motor por ranking de terceiros.** Os dois benchmarks deste artigo apontam vencedores diferentes; o resultado muda com modelo e carga.
- **Comprar GPU AMD e planejar TensorRT-LLM.** Ele é exclusivo de GPUs NVIDIA.
- **Ignorar o tempo de preparo.** Os 28 minutos de compilação do TensorRT-LLM pesam em ambientes que trocam de modelo com frequência.
- **Começar um projeto novo em TGI.** O projeto está em modo de manutenção.
- **Não fixar versões.** Desempenho e padrões mudam a cada release; documente versão do motor, driver e parâmetros do teste.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations para IA, com consultoria desde o primeiro contato para casar motor de inferência, modelo, quantização e número de usuários com a GPU certa. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e, para ambientes multi-GPU, os [Servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Hugging Face – text-generation-inference README (modo de manutenção)](https://raw.githubusercontent.com/huggingface/text-generation-inference/main/README.md)
- [Hugging Face – Text Generation Inference documentation](https://huggingface.co/docs/text-generation-inference/index)
- [SGLang Documentation](https://docs.sglang.ai)
- [NVIDIA – TensorRT-LLM Overview](https://nvidia.github.io/TensorRT-LLM/latest/overview.html)
- [ggml-org – llama.cpp (GitHub)](https://github.com/ggml-org/llama.cpp)
- [vLLM – documentação oficial](https://docs.vllm.ai/en/v0.6.6/index.html)
- [Spheron – TensorRT-LLM vs vLLM vs SGLang: H100 Benchmarks (2026)](https://www.spheron.network/blog/vllm-vs-tensorrt-llm-vs-sglang-benchmarks/)
- [Jarvis Labs – SGLang vs vLLM: H100 Benchmarks, with TensorRT-LLM](https://jarvislabs.ai/blog/vllm-sglang-trtllm-comparison)
