---
title: "IA multimodal on-premise: hardware para rodar VLMs na empresa"
slug: "ia-multimodal-on-premise-hardware-para-vlm"
description: "Como dimensionar o hardware de IA multimodal on-premise: tokens por imagem e vídeo, memória de GPU para VLMs como Qwen3-VL e ajustes no vLLM."
date: "2026-12-22"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["IA multimodal", "VLM", "Qwen3-VL", "Gemma", "tokens por imagem", "vLLM", "servidor com GPU"]
focus_keyword: "IA multimodal on-premise"
link_terms: ["IA multimodal", "modelo de visão e linguagem", "VLM on-premise", "tokens por imagem"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é um VLM (modelo de visão e linguagem)?"
    a: "É um modelo que recebe imagens, páginas de documentos ou vídeos junto com texto e responde em linguagem natural. Um codificador de visão transforma a imagem em tokens visuais, que o LLM processa como se fossem texto. Exemplos abertos são as famílias Qwen3-VL e Gemma."
  - q: "Quantos tokens uma imagem ocupa em um VLM?"
    a: "Depende do modelo e da resolução. No Qwen3-VL, cada token visual cobre 32 × 32 pixels (patches de 16 pixels agrupados 2 × 2), com teto padrão de 1.310.720 pixels, cerca de 1.280 tokens por imagem. No Gemma 3, cada recorte de 896 × 896 vira 256 tokens; no Gemma 4, o orçamento vai de 70 a 1.120 tokens."
  - q: "Rodar IA multimodal exige mais GPU do que um LLM só de texto?"
    a: "Os pesos do modelo crescem pouco, porque o codificador de visão tem centenas de milhões de parâmetros. O que pesa é o volume de tokens: cada imagem soma centenas ou milhares de tokens ao contexto, aumentando o KV cache e o tempo de prefill. Por isso o dimensionamento parte de quantas imagens e páginas chegam por minuto."
  - q: "Qual servidor usar para um VLM de 235 bilhões de parâmetros?"
    a: "Só os pesos do Qwen3-VL-235B-A22B ocupam cerca de 470 GB em BF16 ou 235 GB em FP8, sem contar o KV cache. O repositório oficial usa tensor parallel em 8 GPUs no vLLM, o que aponta para servidores HGX de 8 GPUs com memória HBM."
---

# IA multimodal on-premise: hardware para rodar VLMs na empresa

Para rodar IA multimodal on-premise, o hardware é dimensionado como o de um LLM de texto, com uma diferença decisiva: cada imagem, página escaneada ou trecho de vídeo vira centenas ou milhares de tokens no contexto. O tamanho do modelo define a memória mínima de GPU; o volume de imagens por requisição e por minuto define o KV cache, o tempo de resposta e quantas GPUs são necessárias. Um VLM de 8B roda em uma GPU de 24 a 48 GB; um de 235B pede um servidor de 8 GPUs.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Um VLM tem duas partes: o **codificador de visão** (no Qwen3-VL, um SigLIP-2 de 300M a 400M de parâmetros) e o **LLM**, que concentra quase toda a memória.
- No Qwen3-VL, cada token visual cobre 32 × 32 pixels; uma foto de 1024 × 768 vira cerca de 768 tokens, e o teto padrão é de aproximadamente 1.280 tokens por imagem.
- Os pesos seguem a regra de sempre: cerca de 2 bytes por parâmetro em BF16 e 1 byte em FP8.
- Limitar resolução (`max_pixels`) e número de imagens por requisição (`limit_mm_per_prompt`) no vLLM é a forma mais barata de caber mais usuários na mesma GPU.
- Vídeo é a carga mais pesada: um minuto pode passar de 10 mil tokens.

## O que é um modelo multimodal e por que ele muda o dimensionamento?

Um modelo de visão e linguagem (VLM) recebe texto e imagem, ou vídeo, na mesma conversa. Antes de chegar ao LLM, a imagem passa por um codificador de visão que a recorta em pequenos blocos (patches) e os converte em tokens visuais. A partir daí, o LLM trata esses tokens como trata texto: eles ocupam contexto, entram no KV cache e precisam ser processados na fase de prefill.

No relatório técnico do Qwen3-VL, a Alibaba descreve o codificador SigLIP2-SO-400M nos modelos maiores e o SigLIP2-Large (300M) nos de 2B e 4B, com um módulo que comprime cada bloco de 2 × 2 características visuais em um único token. Como a configuração oficial do processador usa patches de 16 pixels, cada token visual representa uma área de 32 × 32 pixels.

Na prática, o codificador acrescenta pouca memória. O impacto real está no número de tokens que cada imagem injeta no contexto, que é o que este artigo ajuda a calcular.

## Quantos tokens uma imagem ou um vídeo gera?

A conta muda de modelo para modelo. Os números publicados pelos fabricantes:

| Modelo | Como a imagem vira tokens | Tokens por imagem |
|---|---|---|
| Qwen3-VL | 1 token a cada 32 × 32 pixels, resolução dinâmica | Variável; teto padrão de 1.310.720 pixels (≈ 1.280 tokens) |
| Gemma 3 (4B ou maior) | Recortes de 896 × 896, com *pan-and-scan* para imagens grandes | 256 por recorte |
| Gemma 4 | Resolução variável por orçamento escolhido | 70, 140, 280, 560 ou 1.120 |

Aplicando a regra do Qwen3-VL (pixels ÷ 1.024, respeitando o teto):

| Entrada | Pixels | Tokens visuais aproximados |
|---|---|---|
| Foto de produto 1024 × 768 | 786.432 | 768 |
| Captura de tela 1280 × 720 | 921.600 | 900 |
| Página A4 escaneada a 150 dpi (1240 × 1754) | 2.174.960 | ≈ 1.280 (reduzida ao teto) |
| Contrato de 20 páginas no teto | — | ≈ 25.600 |

Em vídeo, o Qwen3-VL agrupa também no tempo: cada token cobre dois quadros, com amostragem padrão de 2 quadros por segundo. Um minuto em 640 × 352 gera 120 quadros, ou 60 grupos de 220 tokens, cerca de 13.200 tokens. É mais do que a maioria das conversas de texto inteiras.

Esses tokens se somam ao prompt e às respostas. Quanto mais contexto por usuário, mais memória de KV cache, como detalhamos em [KV cache e contexto longo na memória da GPU](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).

## Quanta memória de GPU um VLM precisa?

Para os pesos, vale a mesma regra dos LLMs de texto: parâmetros × bytes por parâmetro. A família Qwen3-VL tem versões densas (2B, 4B, 8B e 32B) e MoE (30B-A3B e 235B-A22B), com contexto nativo de 256 mil tokens, expansível a 1 milhão, e versões oficiais em FP8.

| Modelo | Pesos em BF16 (estimativa) | Pesos em FP8 (estimativa) | Ponto de partida |
|---|---|---|---|
| Qwen3-VL-8B | ≈ 16 GB | ≈ 8 GB | 1 GPU de 24 a 48 GB |
| Qwen3-VL-30B-A3B | ≈ 60 GB | ≈ 30 GB | 1 GPU de 48 a 96 GB |
| Qwen3-VL-32B | ≈ 64 GB | ≈ 32 GB | 1 GPU de 96 GB ou 2 de 48 GB |
| Qwen3-VL-235B-A22B | ≈ 470 GB | ≈ 235 GB | Servidor com 8 GPUs HBM |

A coluna "ponto de partida" já reserva espaço para KV cache, mas o número final depende de quantas imagens chegam juntas. Para o modelo de 235B, o repositório oficial do Qwen3-VL indica o vLLM com `--tensor-parallel-size 8`, paralelismo de experts e o codificador de visão em modo paralelo por dados (`--mm-encoder-tp-mode data`). A escolha entre GPUs de 96 GB, como a RTX PRO 6000 Blackwell, e GPUs HBM, como H200 e B200, segue a lógica do artigo [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).

A quantização ajuda tanto quanto em texto: em FP8 os pesos caem pela metade, e o ganho de memória vira mais usuários simultâneos. Os detalhes estão em [quantização de LLM em FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

## Exemplo de dimensionamento: leitura de documentos escaneados

Imagine um time jurídico ou financeiro que envia notas, contratos e laudos escaneados para extração de dados:

- 20 usuários simultâneos, cada um com 4 páginas por requisição;
- cada página no teto de resolução: cerca de 1.280 tokens;
- 4 páginas: ≈ 5.120 tokens visuais, mais ≈ 1.000 de instruções e resposta;
- total em memória: ≈ 20 × 6.100 = 122 mil tokens de contexto ativo.

Com um Qwen3-VL-8B em FP8 (≈ 8 GB de pesos), uma GPU de 48 GB deixa dezenas de gigabytes para esse KV cache e para a fila. Se a mesma empresa quiser o modelo de 32B para extrações mais difíceis, a referência sobe para uma GPU de 96 GB. Reduzir a resolução das páginas para 768 × 768 pixels (`max_pixels`) cortaria os tokens visuais por página para cerca de 576, menos da metade, e só deve ser feito depois de testar se a leitura de letras pequenas continua confiável.

Para entender o fluxo completo de OCR, extração e busca, veja [análise de documentos com IA on-premise](https://blog.tyar.com.br/analise-de-documentos-com-ia-on-premise-hardware/). Para testar modelos e resoluções antes de comprar o servidor, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 48 ou 96 GB é o ambiente de prova de conceito mais prático.

## Como configurar o vLLM para economizar memória com imagens

O vLLM reserva memória no arranque simulando requisições com imagens e vídeos no tamanho máximo permitido. Se você não limitar, ele presume o pior caso e sobra menos memória para o KV cache. Os principais ajustes documentados:

| Parâmetro | O que faz | Exemplo |
|---|---|---|
| `limit_mm_per_prompt` | Limita imagens e vídeos por requisição; zero desliga a modalidade | `{"image": 3, "video": 1}` ou `{"video": 0}` |
| `mm_processor_kwargs` | Ajusta a resolução máxima do processador de imagem | `{"max_pixels": 768 * 768}` |
| `max_model_len` / `max_num_seqs` | Limita contexto e requisições paralelas | contexto menor libera KV cache |
| `mm_processor_cache_gb` | Tamanho do cache de pré-processamento multimodal | padrão de 4 GiB |

Se o caso de uso é só imagem, desligar vídeo com `{"video": 0}` é o ajuste de maior retorno. Em operações grandes, o NVIDIA Dynamo permite separar a etapa de codificação de imagens em workers próprios (arquitetura E/P/D) e guardar em cache os embeddings de imagens repetidas, uma extensão da ideia descrita em [inferência desagregada: prefill e decode](https://blog.tyar.com.br/inferencia-desagregada-prefill-e-decode-quando-vale/).

## Erros comuns em projetos de IA multimodal

- **Dimensionar pelo tamanho do modelo e esquecer as imagens.** Um VLM de 8B com dezenas de páginas por requisição pode precisar de mais memória que um LLM de texto de 32B.
- **Mandar imagens em resolução máxima por padrão.** Muitas tarefas (classificar fotos, ler etiquetas grandes) funcionam com metade dos pixels e metade dos tokens.
- **Não limitar vídeo.** Sem `limit_mm_per_prompt`, o servidor reserva memória para vídeos que talvez nunca cheguem.
- **Testar com uma imagem e colocar 50 usuários em produção.** O gargalo é o prefill das imagens simultâneas; meça o tempo até o primeiro token com carga real.
- **Ignorar o caso de uso de visão clássica.** Contar peças ou detectar EPI em dezenas de câmeras é trabalho para detectores leves, não para um VLM; veja [visão computacional na indústria](https://blog.tyar.com.br/visao-computacional-na-industria-hardware/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, das workstations em que o time testa modelos multimodais aos servidores com GPU que atendem a empresa inteira. Com mais de 25 anos de experiência e mais de 3.600 projetos, partimos do seu volume real de imagens, páginas e vídeos para definir GPU, memória e storage, com marcas homologadas e suporte pós-venda.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU para inferência](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Qwen3-VL Technical Report (arXiv 2511.21631)](https://arxiv.org/abs/2511.21631v1)
- [QwenLM – repositório oficial do Qwen3-VL (GitHub)](https://github.com/qwenlm/qwen3-vl)
- [Hugging Face – preprocessor_config.json do Qwen3-VL](https://huggingface.co/Qwen/Qwen3-VL-Reranker-8B/blob/main/preprocessor_config.json)
- [Google AI for Developers – Gemma: vision understanding](https://ai.google.dev/gemma/docs/capabilities/vision)
- [vLLM – Conserving Memory](https://docs.vllm.ai/en/latest/configuration/conserving_memory/)
- [NVIDIA Dynamo – vLLM Multimodal](https://docs.nvidia.com/dynamo/knowledge-base/modular-components/backends/v-llm/vllm-multimodal)
