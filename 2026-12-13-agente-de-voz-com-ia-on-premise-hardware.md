---
title: "Agente de voz com IA on-premise: hardware e latência"
slug: "agente-de-voz-com-ia-on-premise-hardware"
description: "Como dimensionar GPU, CPU e rede para um agente de voz com IA on-premise (STT, LLM e TTS) dentro da meta de 800 ms e com várias ligações simultâneas."
date: "2026-12-13"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["agente de voz", "voice AI", "speech-to-text", "text-to-speech", "latência", "Parakeet", "IA on-premise"]
focus_keyword: "agente de voz com IA on-premise"
link_terms: ["agente de voz com IA", "latência voz a voz", "TTS on-premise", "URA com IA"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual latência um agente de voz com IA precisa ter?"
    a: "A meta usada no mercado é de cerca de 800 ms entre o fim da fala do cliente e o primeiro som da resposta. Pessoas começam a perceber o silêncio por volta de 500 ms e tendem a falar por cima perto de 1 segundo."
  - q: "Qual parte do agente de voz mais consome GPU?"
    a: "O LLM. Nos benchmarks da NVIDIA, uma L40S atende 64 fluxos de reconhecimento de fala Parakeet com latência média de cerca de 34 ms e 32 fluxos de síntese Magpie TTS com primeiro áudio em 133 ms em média. O modelo de linguagem é que define quantas GPUs e quanta VRAM o servidor precisa."
  - q: "Dá para rodar STT, LLM e TTS na mesma GPU?"
    a: "Sim, em projetos pequenos. Modelos de voz ocupam poucos gigabytes; o Kokoro TTS usou cerca de 3 a 4 GB de VRAM numa RTX 4060 Ti. Com muitas ligações simultâneas, separar voz e LLM em GPUs diferentes evita que um pico de texto atrase o áudio."
  - q: "Por que rodar um agente de voz on-premise em vez de usar uma API?"
    a: "Ligações carregam dados pessoais, o custo por minuto em APIs cresce com o volume e cada ida e volta pela internet soma latência. Com o servidor dentro da empresa ou próximo do PABX, o áudio não sai da rede e o tempo de rede cai."
---

# Agente de voz com IA on-premise: hardware e latência

Um agente de voz com IA on-premise roda três modelos em sequência (reconhecimento de fala, LLM e síntese de voz) e precisa responder em torno de 800 ms para soar natural. Os modelos de voz são leves e atendem dezenas de ligações por GPU; quem define o tamanho do servidor é o LLM, medido pelo tempo até o primeiro token sob a concorrência de ligações esperada.

## Resumo rápido

- A meta de mercado é de cerca de 800 ms "voz a voz"; pessoas notam o silêncio a partir de uns 500 ms e começam a falar por cima perto de 1 s.
- Num orçamento típico, o LLM fica com 300 a 600 ms; reconhecimento (STT) e síntese (TTS) ficam com 100 a 250 ms cada.
- Em benchmark da NVIDIA, uma L40S atendeu 64 fluxos de STT Parakeet com latência média de ~34 ms e 32 fluxos de TTS com primeiro áudio em ~133 ms.
- O LLM é o gargalo: dimensione GPU e VRAM pelo tempo até o primeiro token com N ligações simultâneas, não pelo modelo de voz.
- Teste sempre com áudio de telefone em português brasileiro; os benchmarks públicos são quase todos em inglês.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Como funciona um agente de voz com IA?

O formato mais comum é o pipeline em cascata:

1. **Detecção de fim de fala (VAD/endpointing):** decide quando o cliente parou de falar.
2. **STT (speech-to-text):** transcreve o áudio em streaming.
3. **LLM:** gera a resposta, muitas vezes consultando sistemas internos (CRM, ERP, base de conhecimento).
4. **TTS (text-to-speech):** converte o texto em voz, começando a falar antes de a frase inteira estar pronta.

Diferente da [transcrição de áudio em lote com Whisper](https://blog.tyar.com.br/transcricao-de-audio-com-ia-on-premise-whisper-hardware/), aqui não importa só quantas horas de áudio a GPU processa por dia, e sim quanto tempo cada etapa leva com muitas conversas acontecendo ao mesmo tempo.

## Qual é o orçamento de latência de um agente de voz?

A conversa humana tem intervalo típico de cerca de 200 ms entre falas, segundo a Soniox, que cita estudo de Stivers et al. (2009). Um agente não chega a isso, mas precisa ficar perto de 800 ms. Dois orçamentos publicados em 2026:

| Etapa | Soniox (ilustrativo) | AWS Builder Center (meta de projeto) |
|---|---|---|
| Detecção de fim de fala | 200–400 ms | 150–300 ms |
| STT, transcrição final | 50–150 ms | 100–200 ms |
| LLM, primeiro token | 300–500 ms | 300–600 ms |
| TTS, primeiro áudio | 100–200 ms | 100–250 ms |
| Rede e telefonia | 100–200 ms (ida e volta) | 50–150 ms |
| **Total** | ~800 ms com etapas sobrepostas | ~800 ms a 1,5 s |

A Soniox mostra que, somando as etapas em fila, o exemplo chega a 1.180 ms. O ganho vem de sobrepor as etapas: o STT entrega parciais, o LLM começa a gerar em streaming e o TTS fala a primeira frase enquanto o resto é gerado. Por isso a métrica que importa é o **tempo até o primeiro áudio**, e o artigo da AWS observa que pipelines encadeados costumam ficar em 800 ms ou mais.

Duas consequências para o hardware:

- **O LLM tem a maior fatia do orçamento e a mais variável.** Com fila cheia, o tempo até o primeiro token (TTFT) dispara. Como medir isso está em [benchmark de LLM: TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/).
- **A rede pesa.** Servidor no mesmo data center do PABX ou do SBC elimina dezenas de milissegundos de ida e volta pela internet.

## Quanto de GPU o STT e o TTS precisam?

Pouco, comparado ao LLM. A NVIDIA publica benchmarks dos seus microsserviços de voz (Speech NIM, antigo Riva):

**STT em streaming (Parakeet 0.6B CTC, inglês, blocos de 160 ms):**

| GPU | 1 fluxo (média) | 64 fluxos (média / p90) |
|---|---|---|
| L40S | 11,5 ms | 33,9 / 39,7 ms |
| A100 | 17,8 ms | 53,6 / 61,0 ms |
| H100 | 12,4 ms | 32,0 / 35,9 ms |

Na H100, o perfil de baixa latência chegou a 270 fluxos efetivos; o de alto throughput (blocos de 960 ms), a 1.240.

**TTS (Magpie TTS Multilingual, latência até o primeiro áudio):**

| GPU | 1 fluxo (média) | Carga máxima testada (média / p99) |
|---|---|---|
| L40S | 32 ms | 32 fluxos: 133 / 162 ms |
| H100 | 35 ms | 64 fluxos: 267 / 568 ms |
| B200 | 32 ms | 64 fluxos: 239 / 445 ms |

Repare no p99 da H100 com 64 fluxos: 568 ms só no TTS estoura o orçamento. Dimensione pelo percentil alto, não pela média, e deixe folga.

Para quem prefere modelos abertos, o servidor Kokoro-FastAPI informa primeiro áudio de ~300 ms em GPU, cerca de 3 a 4 GB de VRAM e geração 35 a 100 vezes mais rápida que o tempo real numa RTX 4060 Ti de 16 GB. Do lado do STT, o artigo de transcrição compara Whisper large-v3-turbo e Parakeet em português.

## Como dimensionar o LLM do agente de voz?

Aqui está o custo real. Para cada ligação ativa, o LLM recebe um turno a cada poucos segundos, com histórico da conversa e, muitas vezes, trechos de documentos (RAG). Três decisões mandam no hardware:

- **Tamanho do modelo:** quanto menos parâmetros ativos por token, menor o TTFT. Para atendimento com roteiro e base de conhecimento, um modelo menor bem instruído costuma bastar; teste antes de partir para o maior.
- **Quantização:** FP8 ou INT4 reduz memória e acelera, com o cuidado de validar a qualidade em português. Veja [quantização de LLM: FP8, INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).
- **Motor de inferência:** batching contínuo e prefix caching (o prompt de sistema se repete em toda ligação) fazem grande diferença. A comparação está em [vLLM, SGLang ou TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

O raciocínio de usuários por GPU é o mesmo do [chatbot interno: quantos usuários por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/), com uma restrição mais dura: no chat, 2 s de espera são toleráveis; na voz, não.

## Exemplos práticos de dimensionamento

Configurações de partida, a validar com teste de carga próprio:

| Cenário | Ligações simultâneas | Configuração de partida |
|---|---|---|
| Piloto / URA de um departamento | até ~5 | 1 GPU de 48 GB com STT, LLM pequeno e TTS juntos; pode ser uma [workstation para IA sob medida](https://workstations.tyar.com.br/) |
| Atendimento de médio porte | 20 a 50 | Servidor com 2 a 4 GPUs: voz numa GPU, LLM nas demais |
| Contact center | centenas | Vários servidores com balanceamento, GPUs dedicadas por função e redundância N+1 |

Para escolher a placa nos dois primeiros cenários, a comparação entre [NVIDIA L40S e RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/) é o ponto de partida. Separar voz e LLM em GPUs distintas, ou em partições MIG, evita que um pico de geração de texto atrase o áudio de todas as ligações.

## O que mais entra no projeto além da GPU?

- **CPU:** VAD, codificação de áudio (G.711, Opus), WebRTC/SIP e a orquestração rodam na CPU. Com centenas de chamadas, isso pesa.
- **Rede e telefonia:** integração com PABX/SBC via SIP, QoS para RTP e baixa latência entre o gateway de voz e o servidor.
- **Storage:** gravações e transcrições para auditoria, com política de retenção definida.
- **LGPD:** voz, CPF e dados de saúde transitam pela ligação. Manter tudo na rede da empresa simplifica a análise de risco, como explicamos em [LLM on-premise e LGPD](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

## Erros comuns

- **Dimensionar pela média.** O cliente sente o p95/p99, não a média.
- **Escolher a GPU pelo modelo de voz.** STT e TTS cabem em poucos GB; o LLM é quem precisa de VRAM e banda de memória.
- **Testar com áudio limpo em inglês.** Áudio de telefone a 8 kHz, ruído e sotaques regionais mudam a taxa de erro e a detecção de fim de fala.
- **Endpointing longo demais.** Esperar 700 ms de silêncio para responder já consome quase todo o orçamento, como relata o artigo da AWS.
- **Esquecer o barge-in.** O cliente vai interromper o agente; o pipeline precisa cancelar TTS e LLM na hora.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations para IA, com mais de 25 anos de experiência e consultoria desde o primeiro contato. Para agentes de voz, dimensionamos GPUs, CPU e rede a partir do volume de ligações e da meta de latência. Veja as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Soniox: Voice agent latency budget](https://soniox.com/wiki/voice-agent-latency-budget)
- [AWS Builder Center: The 800ms rule — budgeting latency for a real-time voice agent](https://builder.aws.com/content/3JDFAfXBiuwPP5MPzgf4RUWSAIp/the-800ms-rule-budgeting-latency-for-a-real-time-voice-agent-on-aws)
- [NVIDIA Speech NIM: desempenho de ASR](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html)
- [NVIDIA Speech NIM: desempenho de TTS](https://docs.nvidia.com/nim/speech/latest/reference/performances/tts/performance.html)
- [Kokoro-FastAPI (GitHub)](https://github.com/remsky/Kokoro-FastAPI)
