---
title: "Decodificação especulativa: acelerar LLM sem trocar a GPU"
slug: "decodificacao-especulativa-llm-acelerar-inferencia"
description: "Decodificação especulativa (EAGLE-3, modelo rascunho) acelera LLM em até 3,5x na mesma GPU. Veja quando funciona, quando não ajuda e como configurar."
date: "2026-12-12"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["decodificação especulativa", "speculative decoding", "EAGLE-3", "modelo rascunho", "vLLM", "TensorRT-LLM", "latência de LLM"]
focus_keyword: "decodificação especulativa"
link_terms: ["decodificação especulativa", "speculative decoding", "EAGLE-3", "modelo rascunho"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é decodificação especulativa em LLM?"
    a: "É uma técnica de inferência em que um modelo pequeno (rascunho) propõe vários tokens de uma vez e o modelo principal verifica todos numa única passada. Os tokens aceitos são mantidos e a resposta final é a mesma que o modelo principal geraria sozinho, só que em menos passadas."
  - q: "Quanto a decodificação especulativa acelera um LLM?"
    a: "Depende da carga. Em testes da NVIDIA com Llama 3.3 70B numa H200 e lote de 1 requisição, a vazão passou de 51 para 182 tokens/s (3,55x). Com muitas requisições simultâneas o ganho cai: no artigo do EAGLE-3, foi de 1,38x com lote de 64 no SGLang, e a Red Hat mediu cerca de 20% a mais de vazão no gpt-oss-120b numa H200."
  - q: "Decodificação especulativa piora a qualidade das respostas?"
    a: "Não. O modelo principal verifica cada token proposto e só aceita os que ele mesmo geraria; os demais são descartados e recalculados. O que muda é a velocidade, não o conteúdo."
  - q: "Preciso de mais memória de GPU para usar decodificação especulativa?"
    a: "Um pouco. O modelo rascunho ou a cabeça EAGLE também ocupa VRAM, além do KV cache extra dos tokens propostos. Um rascunho de 1 bilhão de parâmetros em FP8 ocupa cerca de 1 GB em pesos, pouco perto dos cerca de 70 GB de um modelo de 70B em FP8."
---

# Decodificação especulativa: como acelerar um LLM sem trocar a GPU

A decodificação especulativa (speculative decoding) acelera a geração de texto de um LLM usando um modelo pequeno que "adivinha" os próximos tokens enquanto o modelo principal apenas confere o palpite. Na mesma GPU, o ganho chega a 3x ou mais quando há poucas requisições simultâneas, como em copilotos e assistentes internos, e cai para algo entre 1,2x e 1,4x quando o servidor já está cheio de usuários. A resposta final é idêntica à do modelo original: só muda a velocidade.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Um modelo rascunho (ou uma "cabeça" EAGLE) propõe vários tokens; o modelo principal verifica todos numa única passada e aceita os corretos.
- Em uma H200, a NVIDIA mediu o Llama 3.3 70B indo de 51 para 182 tokens/s com rascunho Llama 3.2 1B (3,55x, lote de 1).
- Com muitas requisições simultâneas o ganho diminui: o EAGLE-3 entregou 1,38x com lote de 64 no SGLang; a Red Hat mediu +20,7% de vazão no gpt-oss-120b em uma H200.
- Comece com 2 ou 3 tokens especulados; mais que isso reduz a taxa de aceitação.
- É o upgrade mais barato para latência: muitas vezes resolve antes de comprar outra GPU.

## Por que a geração de texto deixa a GPU ociosa?

Na fase de decodificação, o LLM gera um token por vez, e cada token exige ler todos os pesos do modelo da memória. Com poucos usuários, a GPU passa a maior parte do tempo esperando a memória, não calculando. Por isso a velocidade por usuário depende tanto da banda de memória, tema que detalhamos em [banda de memória de GPU para LLM: HBM ou GDDR7](https://blog.tyar.com.br/banda-de-memoria-gpu-para-llm-hbm-ou-gddr7/).

A decodificação especulativa aproveita essa capacidade de cálculo ociosa. Em vez de uma passada por token, o modelo principal confere vários tokens propostos de uma vez. Se o rascunho acertou 3 tokens, o sistema avança 3 posições (mais o token de correção) pelo custo de uma leitura dos pesos.

## Como funciona, passo a passo?

1. **Proposta:** um modelo pequeno gera *k* tokens candidatos (por exemplo, 3).
2. **Verificação:** o modelo principal processa os *k* tokens em paralelo, como faz com um prompt.
3. **Aceitação:** os tokens que coincidem com o que o modelo principal geraria são aceitos; no primeiro erro, o restante é descartado e o modelo principal fornece o token correto.
4. O ciclo recomeça a partir do último token aceito.

Como o modelo principal sempre tem a palavra final, a qualidade não muda. O que define o ganho é a **taxa de aceitação**: quanto mais o rascunho acerta, mais tokens por passada.

## Quais são os métodos disponíveis?

| Método | O que é o rascunho | Vantagem | Limitação |
|---|---|---|---|
| Modelo rascunho (draft-target) | Um LLM menor da mesma família (ex.: Llama 3.2 1B para Llama 3.3 70B) | Fácil de montar com modelos prontos | Ocupa VRAM de um segundo modelo; precisa do mesmo tokenizador |
| EAGLE / EAGLE-3 | Uma camada de decodificador treinada sobre os estados internos do modelo principal | Maior aceitação e menor custo de rascunho | Cada cabeça só serve ao modelo para o qual foi treinada |
| Medusa | Cabeças extras que preveem tokens futuros | Sem segundo modelo | Precisa de treino das cabeças |
| Lookahead / n-gram | Sequências repetidas do próprio texto ou do prompt | Sem treino nem modelo extra | Funciona bem só com texto repetitivo (código, extração) |

O EAGLE-3 é hoje a opção mais usada em produção. Segundo o artigo original (NeurIPS 2025), ele chega a até 6,5x de aceleração em lote unitário, cerca de 1,4x acima do EAGLE-2. Com temperatura 0, a média medida foi de 4,12x no Llama 3.3 70B e 4,44x no Llama 3.1 8B. O vLLM, o SGLang e o TensorRT-LLM suportam a técnica; a escolha do motor está em [vLLM, SGLang ou TensorRT-LLM: qual motor de inferência usar](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

## Quanto acelera na prática?

O ganho depende de quantas requisições o servidor atende ao mesmo tempo. Os números publicados mostram bem essa curva:

| Teste | Hardware | Carga | Sem especulação | Com especulação | Ganho |
|---|---|---|---|---|---|
| Llama 3.3 70B + rascunho Llama 3.2 1B (NVIDIA, TensorRT-LLM) | 1× H200, FP8 | Lote de 1 | 51,1 tokens/s | 181,7 tokens/s | 3,55x |
| Llama 3.1 405B + rascunho Llama 3.2 3B (NVIDIA) | 4× H200, FP8 | Lote não informado | 33,5 tokens/s | 120,8 tokens/s | 3,61x |
| Llama 3.1 8B + EAGLE-3 (SGLang) | 1× H100 | Lote de 1 | 158 tokens/s | 373 tokens/s | 2,4x |
| Llama 3.1 8B + EAGLE-3 (SGLang) | 1× H100 | Lote de 64 | — | — | 1,38x |
| gpt-oss-120b + EAGLE-3 (Red Hat, vLLM) | 1× H200 PCIe | Concorrência de 1 a 200 (média geométrica) | 970,9 tokens/s | 1.171,7 tokens/s | +20,7% |

Dois aprendizados para o dimensionamento:

- **Com poucos usuários, o efeito é grande.** Copiloto de código, assistente de um departamento e agentes que rodam em sequência se beneficiam muito. Veja os perfis em [copiloto de código on-premise: hardware](https://blog.tyar.com.br/copiloto-de-codigo-on-premise-hardware/).
- **Com muitos usuários, o efeito encolhe.** Com lotes grandes a GPU já está ocupada calculando, e sobra pouca capacidade ociosa para verificar palpites. A Red Hat observou que, no Llama 3.3 70B em quatro A100, a latência caiu até 1,6x em taxas baixas de requisição, mas *aumentou* nas taxas altas por saturação de cálculo.

Mesmo assim, ganhos moderados têm valor econômico: no teste do gpt-oss-120b, a Red Hat calculou redução de 19,4% no custo por milhão de tokens de saída, com o ganho mantido até 200 requisições simultâneas.

## Quanta memória a mais a GPU precisa?

O custo extra vem de duas partes:

- **Pesos do rascunho.** Um modelo de 1 bilhão de parâmetros em FP8 ocupa cerca de 1 GB; uma cabeça EAGLE é ainda menor. Perto de um modelo de 70B em FP8 (cerca de 70 GB), é pouco.
- **KV cache dos tokens propostos.** Cada token especulado também ocupa KV cache durante a verificação. Com 2 ou 3 tokens por passo, o acréscimo é pequeno em relação ao contexto, mas reduz um pouco a folga para usuários simultâneos. A conta completa está em [KV cache: quanta memória de GPU o contexto longo consome](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).

Na prática, reserve alguns gigabytes de folga na VRAM ao planejar o servidor. Para quem está configurando o hardware de um piloto, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 48 a 96 GB comporta modelos de 8B a 70B quantizados com rascunho, antes de partir para um servidor multi-GPU.

## Como configurar sem errar?

**Quantos tokens especular?** No teste do gpt-oss-120b, a taxa de aceitação caiu de 45,4% com 2 tokens para 28,3% com 4, e a vazão máxima foi melhor com 3 (2.574 tokens/s) do que com 4 (2.240 tokens/s). A recomendação do autor: 2 ou 3 tokens. A Red Hat também sugere rascunhos mais longos com pouca carga e mais curtos com muita carga.

**Qual tarefa ganha mais?** Respostas previsíveis aceitam mais tokens. A Red Hat mediu até 2,1x de melhora de latência em RAG e matemática, enquanto tradução teve desempenho ruim, com rascunho ideal de 1 ou até 0 token.

**Como validar?** Meça antes e depois com o seu tráfego real: tokens/s por usuário, vazão total e TTFT no percentil 95. No teste com prompts longos (cerca de 5 mil tokens), a Red Hat registrou piora de 9,3% no TTFT P95 com TP=2, mesmo com vazão maior. O método de medição está em [benchmark de LLM: como medir TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/).

## Erros comuns

- **Esperar 3x com o servidor lotado.** Os números altos são de lote 1. Com dezenas de usuários simultâneos, planeje 1,2x a 1,4x.
- **Usar cabeça EAGLE de outro modelo.** Ela só funciona com o modelo exato para o qual foi treinada, inclusive versão.
- **Ignorar o limite de contexto do rascunho.** A Red Hat cita rascunhos limitados a 2.048 tokens de contexto, o que atrapalha RAG com documentos longos.
- **Especular tokens demais.** Acima de 3 ou 4, a aceitação cai e a vazão piora.
- **Comprar GPU para resolver latência sem testar software.** Em cargas de baixa concorrência, a técnica pode entregar o ganho que uma GPU nova entregaria.

## Quando a decodificação especulativa não substitui hardware?

Ela melhora a velocidade por usuário, mas não cria memória. Se o modelo não cabe na VRAM, se o KV cache dos usuários simultâneos estoura a memória ou se a GPU já está saturada de cálculo, a saída é dimensionar mais GPU. Para estimar essa capacidade, veja [quantos usuários um chatbot interno atende por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations para IA, partindo do modelo, do número de usuários simultâneos e da meta de latência de cada empresa. Com mais de 25 anos de experiência, mais de 3.600 projetos e mais de 4.000 consultorias, ajudamos a definir quando o ganho vem de configuração e quando vem de hardware.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU para inferência](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – TensorRT-LLM Speculative Decoding Boosts Inference Throughput by up to 3.6x](https://developer.nvidia.com/blog/tensorrt-llm-speculative-decoding-boosts-inference-throughput-by-up-to-3-6x/)
- [NVIDIA – Boost Llama 3.3 70B Inference Throughput 3x with TensorRT-LLM Speculative Decoding](https://developer.nvidia.com/blog/boost-llama-3-3-70b-inference-throughput-3x-with-nvidia-tensorrt-llm-speculative-decoding)
- [Li et al. – EAGLE-3: Scaling up Inference Acceleration of Large Language Models via Training-Time Test (arXiv 2503.01840)](https://arxiv.org/html/2503.01840v3)
- [Red Hat Developer – Fly Eagle(3) fly: faster inference with vLLM and speculative decoding](https://developers.redhat.com/articles/2025/07/01/fly-eagle3-fly-faster-inference-vllm-speculative-decoding)
- [Red Hat Developer – Performance improvements with speculative decoding in vLLM for gpt-oss](https://developers.redhat.com/articles/2026/04/16/performance-improvements-speculative-decoding-vllm-gpt-oss)
- [NVIDIA Dynamo – Speculative Decoding](https://docs.nvidia.com/dynamo/v1.3.0/additional-resources/speculative-decoding.md)
