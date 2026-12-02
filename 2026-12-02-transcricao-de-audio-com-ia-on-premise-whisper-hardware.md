---
title: "Transcrição de áudio com IA on-premise: hardware para Whisper"
slug: "transcricao-de-audio-com-ia-on-premise-whisper-hardware"
description: "Quanto de GPU, VRAM e CPU é preciso para transcrever áudio com Whisper ou Parakeet no próprio servidor, com benchmarks e exemplos de dimensionamento."
date: "2026-12-02"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["transcrição de áudio", "Whisper", "faster-whisper", "Parakeet", "speech-to-text", "IA on-premise", "VRAM"]
focus_keyword: "transcrição de áudio com IA on-premise"
link_terms: ["transcrição de áudio on-premise", "Whisper on-premise", "faster-whisper", "speech-to-text local"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanto de VRAM o Whisper large precisa?"
    a: "No benchmark oficial do faster-whisper, o modelo large-v2 usou cerca de 4,5 GB de VRAM em FP16 e 2,9 GB em INT8 sem lote; com lote de 8, subiu para 6,1 GB (FP16) e 4,5 GB (INT8). Uma GPU de 8 GB já roda o modelo grande."
  - q: "Dá para transcrever áudio com IA só com CPU?"
    a: "Sim, para volumes baixos. O faster-whisper com o modelo small em INT8 e lote de 8 transcreveu 13 minutos de áudio em 51 segundos num Core i7-12700K. Modelos grandes e volumes de call center pedem GPU."
  - q: "Whisper ou Parakeet: qual usar em português?"
    a: "O Whisper large-v3-turbo cobre 99 idiomas e tem licença MIT. O Parakeet TDT 0.6B v3 da NVIDIA cobre 25 idiomas europeus, inclusive português, é bem mais rápido, mas foi treinado com português europeu; vale testar com áudios reais da empresa."
  - q: "Por que transcrever no próprio servidor em vez de usar uma API?"
    a: "Gravações de atendimento, reuniões e audiências costumam ter dados pessoais. Rodar on-premise mantém o áudio dentro da empresa, facilita a conformidade com a LGPD e torna o custo previsível em volumes altos."
---

# Transcrição de áudio com IA on-premise: hardware para Whisper

Para transcrever áudio com IA on-premise, uma única GPU de 8 a 16 GB de VRAM já roda o Whisper large com folga e processa dezenas de vezes mais rápido que o tempo real quando se usa o faster-whisper com lotes. O que define o servidor é o volume diário de horas de áudio, o nível de concorrência e se a transcrição alimenta outras etapas, como resumo por LLM ou busca em documentos.

## Resumo rápido

- O Whisper large-v2 ocupa cerca de 4,5 GB de VRAM em FP16 e 2,9 GB em INT8 no faster-whisper; a VRAM raramente é o gargalo.
- Com lote de 8, o faster-whisper transcreveu 13 minutos de áudio em 16 a 17 segundos numa RTX 3070 Ti de 8 GB.
- O Whisper large-v3-turbo tem 809 milhões de parâmetros (contra 1.550 milhões do large-v3) e só 4 camadas de decodificação, o que acelera bastante a inferência.
- O NVIDIA Parakeet TDT 0.6B v3 suporta português e é muito mais rápido, mas foi treinado com português europeu.
- Se a transcrição vai alimentar um LLM no mesmo servidor, dimensione a GPU pelo LLM, não pelo modelo de voz.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Por que transcrever áudio no próprio servidor?

Gravações de call center, reuniões de diretoria, consultas médicas e audiências trazem nomes, CPFs, dados de saúde e informações estratégicas. Enviar esse material para uma API externa significa transferir dados pessoais a um operador terceiro, com os cuidados que isso exige. Rodar o modelo internamente simplifica a análise de risco, como explicamos em [LLM on-premise e LGPD com dados sensíveis](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

O segundo motivo é custo. Transcrição é uma carga contínua e previsível: um call center gera horas de áudio todos os dias. Em cargas assim, o hardware próprio costuma se pagar mais rápido do que em projetos experimentais, mas o cálculo depende do volume; o método está em [GPU na nuvem ou servidor próprio para IA: TCO](https://blog.tyar.com.br/gpu-na-nuvem-ou-servidor-proprio-para-ia-tco/).

## Quais modelos de transcrição usar?

| Modelo | Parâmetros | Idiomas | Licença | Observação |
|---|---|---|---|---|
| Whisper large-v3 | 1.550 M | 99 | MIT | Referência de qualidade, mais lento |
| Whisper large-v3-turbo | 809 M | 99 | MIT | Decodificador reduzido de 32 para 4 camadas; leve perda de qualidade |
| NVIDIA Parakeet TDT 0.6B v3 | 600 M | 25 europeus (inclui pt) | CC-BY-4.0 | Muito rápido; treinado com português europeu |

Nos resultados publicados nos cards do Open ASR Leaderboard, o Parakeet v3 aparece com RTFx (velocidade em relação ao tempo real) de cerca de 3.333, contra cerca de 200 do Whisper large-v3-turbo.

Dois pontos práticos para quem atende no Brasil. Primeiro, o card do Parakeet avisa que os resultados em português podem variar porque o treino usou português europeu, enquanto a maioria dos benchmarks usa português brasileiro. Segundo, o próprio card do Whisper turbo admite "leve degradação de qualidade" em troca de velocidade. Em ambos os casos, a decisão certa sai de um teste com 1 ou 2 horas de áudio real da empresa, medindo a taxa de erro por palavra (WER) e o tempo de processamento.

## Quanto de GPU e VRAM a transcrição precisa?

O benchmark do repositório do faster-whisper (áudio de 13 minutos, RTX 3070 Ti de 8 GB, CUDA 12.4, modelo large-v2, beam 5) dá uma boa noção:

| Implementação | Precisão | Tempo | VRAM |
|---|---|---|---|
| openai/whisper | FP16 | 2 min 23 s | 4.708 MB |
| whisper.cpp (Flash Attention) | FP16 | 1 min 05 s | 4.127 MB |
| faster-whisper | FP16 | 1 min 03 s | 4.525 MB |
| faster-whisper, lote 8 | FP16 | 17 s | 6.090 MB |
| faster-whisper | INT8 | 59 s | 2.926 MB |
| faster-whisper, lote 8 | INT8 | 16 s | 4.500 MB |

Três conclusões saem dessa tabela:

1. **A implementação importa mais que a GPU.** Trocar o Whisper original pelo faster-whisper com lote reduz o tempo de 143 s para 16 s na mesma placa.
2. **A VRAM do modelo de voz é pequena.** Mesmo com lote, ficou abaixo de 6,1 GB. Uma GPU de 24 ou 48 GB pode rodar várias instâncias em paralelo ou dividir espaço com um LLM.
3. **INT8 quase não muda a velocidade, mas economiza memória.** É útil quando a GPU é compartilhada. O efeito da quantização em modelos maiores está em [quantização de LLM: FP8, INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

A biblioteca atual do faster-whisper (CTranslate2) exige CUDA 12 e cuDNN 9, o que deve ser levado em conta na escolha do sistema operacional e dos drivers.

## E sem GPU, só com CPU?

Funciona para volumes pequenos. No mesmo repositório, o modelo **small** em INT8 com lote de 8 processou os 13 minutos em 51 segundos num Intel Core i7-12700K com 8 threads, usando 3,6 GB de RAM. Isso serve para um departamento que transcreve algumas reuniões por dia. Para modelos grandes ou centenas de horas por mês, a CPU vira gargalo, a mesma lógica discutida em [LLM em CPU sem GPU: quando vale a pena](https://blog.tyar.com.br/llm-em-cpu-sem-gpu-quando-vale-a-pena/).

## Como dimensionar: exemplos práticos

Os números abaixo partem do benchmark citado (13 min em cerca de 16 s, ou seja, aproximadamente 49 vezes o tempo real numa GPU de entrada). GPUs de data center tendem a ser mais rápidas, mas confirme sempre com um teste próprio, porque idioma, qualidade do áudio, diarização (identificação de quem fala) e beam size mudam o resultado.

| Cenário | Volume estimado | Configuração de partida |
|---|---|---|
| Jurídico ou RH, reuniões e entrevistas | até 10 h de áudio/dia | Workstation com 1 GPU de 16 a 24 GB, ou CPU robusta com modelo small/medium |
| Call center médio | 100 a 300 h/dia | Servidor com 1 ou 2 GPUs de 48 GB, fila de jobs e storage para os áudios |
| Transcrição + resumo por LLM + busca | volume variável | Servidor com GPUs dimensionadas pelo LLM; o modelo de voz ocupa uma fração da VRAM |
| Legendagem ao vivo / tempo real | baixa latência por fluxo | GPU dedicada, streaming com janelas curtas e testes de latência |

Na conta do call center: 300 horas de áudio a 49 vezes o tempo real dão pouco mais de 6 horas de GPU por dia. Uma única placa daria conta em teoria, mas a segunda GPU garante folga para picos, reprocessamentos e redundância. Para cenários com análise posterior dos textos, veja também [análise de documentos com IA on-premise](https://blog.tyar.com.br/analise-de-documentos-com-ia-on-premise-hardware/).

Para escolher a placa, a comparação entre [NVIDIA L40S e RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/) ajuda quando o servidor vai rodar voz e LLM juntos. Em projetos menores, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma GPU profissional costuma ser o ponto de partida mais econômico.

## O que mais entra no servidor além da GPU?

- **Storage:** áudio comprimido ocupa pouco, mas WAV sem compressão de call center acumula terabytes por ano. Defina retenção e use um tier mais barato para o arquivo.
- **CPU e RAM:** decodificação de áudio, detecção de voz (VAD) e a fila de jobs rodam na CPU. Para várias instâncias em paralelo, reserve núcleos suficientes.
- **Rede:** se as gravações vêm do PABX ou de outra unidade, a banda até o servidor define a rapidez com que os arquivos chegam.
- **Orquestração:** uma fila (por exemplo, com uma API em FastAPI e workers) evita que um pico de envios trave a GPU.

## Erros comuns

- **Escolher a GPU pelo modelo de voz e depois adicionar um LLM.** O modelo de voz cabe em 8 GB; um LLM de resumo pode precisar de dezenas de GB.
- **Comparar modelos só por benchmark em inglês.** A taxa de erro em português brasileiro, com ruído de telefone, pode ser bem diferente.
- **Rodar sem lote.** O ganho de cerca de 4 vezes com batch é o ajuste mais barato que existe.
- **Ignorar a diarização.** Separar quem fala é essencial em atendimento e audiência, e acrescenta processamento ao pipeline.
- **Não planejar a retenção dos áudios,** o que pesa tanto no storage quanto na LGPD.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations para IA, com consultoria desde o primeiro contato e suporte pós-venda. Para transcrição em escala, combinada ou não com LLMs, veja as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [SYSTRAN faster-whisper (benchmarks e requisitos)](https://github.com/SYSTRAN/faster-whisper)
- [OpenAI Whisper large-v3-turbo (Hugging Face)](https://huggingface.co/openai/whisper-large-v3-turbo)
- [NVIDIA Parakeet TDT 0.6B v3 (Hugging Face)](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)
