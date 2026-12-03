---
title: "Geração de imagens com IA on-premise: hardware para FLUX e vídeo"
slug: "geracao-de-imagens-com-ia-on-premise-hardware-flux"
description: "Quanta VRAM pedem FLUX.2, Stable Diffusion 3.5 e Wan 2.2 para gerar imagem e vídeo com IA na empresa, e como escolher GPU, RAM e servidor on-premise."
date: "2026-12-03"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["IA generativa de imagens", "FLUX.2", "Stable Diffusion 3.5", "Wan 2.2", "ComfyUI", "VRAM", "FP8"]
focus_keyword: "geração de imagens com IA on-premise"
link_terms: ["geração de imagens com IA", "FLUX.2", "vídeo com IA local", "ComfyUI"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanta VRAM precisa para rodar o FLUX.2 [dev] localmente?"
    a: "Em BF16 e sem offload, o modelo de 32 bilhões de parâmetros passa de 80 GB de VRAM (a NVIDIA cita 90 GB para carregá-lo inteiro). Com quantização de 4 bits, roda em GPUs de 24 GB usando cerca de 20 GB livres."
  - q: "Dá para gerar vídeo com IA em uma GPU de 24 GB?"
    a: "Sim. O Wan 2.2 TI2V-5B gera vídeo 720p a 24 fps em uma GPU de 24 GB com offload de modelo, mas leva menos de 9 minutos por clipe de 5 segundos; com 80 GB ou mais o offload pode ser desligado e a execução fica mais rápida."
  - q: "FP8 piora a qualidade das imagens?"
    a: "Segundo a NVIDIA, os checkpoints FP8 do FLUX.2 reduzem a VRAM em 40% com qualidade comparável. No Stable Diffusion 3.5 Large, FP8 com TensorRT reduziu a memória de 19 GB para 11 GB."
  - q: "Workstation ou servidor para geração de imagens com IA?"
    a: "Workstation atende um ou poucos criativos gerando de forma interativa. Servidor com várias GPUs faz sentido quando a geração vira serviço interno, com fila, API e vários usuários simultâneos."
---

# Geração de imagens com IA on-premise: que hardware usar

Para fazer geração de imagens com IA on-premise com modelos atuais, o fator decisivo é a VRAM da GPU: o FLUX.2 [dev] passa de 80 GB em precisão BF16, cai cerca de 40% em FP8 e cabe em placas de 24 GB com quantização de 4 bits. Para vídeo com IA (Wan 2.2), 24 GB é o mínimo prático e 80 GB ou mais elimina o offload e acelera a geração.

## Resumo rápido

- **FLUX.2 [dev]** tem 32 bilhões de parâmetros e precisa de mais de 80 GB de VRAM sem offload em BF16; em 4 bits roda com ~20 GB livres.
- **Stable Diffusion 3.5 Large** usa 19 GB em BF16 e 11 GB em FP8 com TensorRT, com geração até 2,3x mais rápida.
- **Wan 2.2 TI2V-5B** gera vídeo 720p/24 fps em GPU de 24 GB, mas com offload e vários minutos por clipe.
- Offload para a RAM do sistema troca VRAM por velocidade: dimensione a memória do host junto com a GPU.
- Um ou dois criativos: workstation. Equipe inteira ou API interna: servidor com várias GPUs.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/), que cobre o tema de ponta a ponta.

## Por que gerar imagens com IA dentro da empresa?

Agências, estúdios, varejo, indústria e arquitetura já usam modelos de difusão para mockups, variações de produto, storyboards e peças de campanha. Rodar localmente resolve três problemas dos serviços em nuvem: custo por imagem que cresce com o volume, envio de briefings, fotos de produto e material ainda não lançado para terceiros, e falta de controle sobre versões de modelo e fluxos. Na questão de dados, vale a mesma lógica descrita em [LLM on-premise e LGPD com dados sensíveis](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

Os modelos abertos mais usados hoje para isso são o FLUX.2 (Black Forest Labs), o Stable Diffusion 3.5 (Stability AI) e, para vídeo, o Wan 2.2. Quase todos rodam em fluxos do ComfyUI ou da biblioteca Diffusers.

## Quanta VRAM cada modelo precisa?

A tabela reúne os números publicados pelos próprios desenvolvedores e pela NVIDIA.

| Modelo | Tamanho | Precisão / modo | VRAM informada |
|---|---|---|---|
| FLUX.2 [dev] | 32B parâmetros | BF16, modelo inteiro carregado | 90 GB (NVIDIA) / mais de 80 GB (Hugging Face) |
| FLUX.2 [dev] | 32B | BF16 com CPU offload (teste em H100) | ~62 GB |
| FLUX.2 [dev] | 32B | FP8 | 40% menos que BF16 |
| FLUX.2 [dev] | 32B | 4 bits (NF4), DiT e text encoder | ~20 GB livres (GPU de 24 GB) |
| FLUX.2 [dev] | 32B | group offloading | 8 GB livres + 32 GB de RAM |
| SD 3.5 Large | — | BF16 (PyTorch) | 19 GB |
| SD 3.5 Large | — | FP8 (TensorRT) | 11 GB |
| Wan 2.2 TI2V-5B | 5B | com offload e T5 na CPU | 24 GB |
| Wan 2.2 TI2V-5B | 5B | sem offload | 80 GB ou mais |

Dois pontos chamam atenção. Primeiro, o FLUX.2 usa como codificador de texto o Mistral Small 3.1, um LLM inteiro, o que explica boa parte do consumo de memória. Segundo, quase todo modelo "cabe" em pouca VRAM quando se aceita offload ou quantização agressiva; a questão para a empresa é quanto tempo isso custa por imagem.

### O que é offload e por que ele pesa

Offload (ou *weight streaming*, no ComfyUI) move partes do modelo para a RAM do sistema e as traz para a GPU conforme a necessidade. A NVIDIA descreve o recurso como útil, "com alguma perda de desempenho". Na prática, o barramento PCIe vira gargalo: o que deveria ficar parado na VRAM passa a trafegar a cada passo de difusão. Por isso, offload é bom para testar modelos, não para produção com prazo.

### FP8 e 4 bits: quanto se ganha

Quantizar reduz o espaço de cada peso. No FLUX.2, a versão FP8 corta 40% da VRAM com qualidade comparável e, segundo a NVIDIA, melhora o desempenho em 40% nas GPUs RTX. No SD 3.5 Large, FP8 com TensorRT levou a memória de 19 GB para 11 GB e a velocidade a até 2,3x a da versão BF16 em PyTorch. Os conceitos são os mesmos explicados em [quantização FP8 e INT4 e o efeito na memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/); a diferença é que, em imagem, artefatos visuais aparecem antes de perdas de "raciocínio", então vale validar com peças reais da marca antes de padronizar.

Para usar FP8 com aceleração, a GPU precisa de compute capability 8.9 ou superior (gerações Ada Lovelace, Hopper e Blackwell), requisito citado pela Hugging Face para o treino FP8 do FLUX.2.

## E para vídeo com IA?

Vídeo multiplica a demanda porque o modelo gera dezenas de quadros coerentes entre si. O Wan 2.2 tem duas linhas: o TI2V-5B, denso, que gera 720p (1280×704) a 24 fps, e os modelos A14B, que usam arquitetura MoE com dois especialistas de cerca de 14B parâmetros cada (27B no total, 14B ativos por passo).

O TI2V-5B roda em uma GPU de 24 GB, com offload, conversão de tipo e o codificador T5 na CPU, e gera um vídeo de 5 segundos em 720p em menos de 9 minutos em uma GPU de consumo, segundo o próprio repositório. Com 80 GB ou mais, essas opções podem ser removidas para acelerar a execução, e o projeto também oferece execução distribuída em 8 GPUs. Ou seja: 24 GB permitem experimentar; produzir vídeo em volume pede GPUs de 80 GB ou mais, ou várias GPUs trabalhando juntas.

## Como dimensionar por cenário

| Cenário | Uso típico | Configuração sugerida |
|---|---|---|
| Criativo individual testando modelos | SD 3.5, FLUX.2 em 4 bits ou FP8 | Workstation com GPU de 24 a 32 GB e 64 GB+ de RAM |
| Designer/estúdio em produção diária com FLUX.2 | FLUX.2 em FP8 ou BF16 sem offload, ComfyUI | Workstation com GPU de 96 GB e 128 GB+ de RAM |
| Equipe de marketing (5 a 20 pessoas) via fila/API | Vários fluxos simultâneos, imagem e vídeo curto | Servidor com 2 a 4 GPUs de 48 a 96 GB, fila no ComfyUI ou API própria |
| Produção de vídeo com IA | Wan 2.2 sem offload, clipes em lote | Servidor com GPUs de 80 GB+ ou múltiplas GPUs |

Uma GPU de 96 GB, como a RTX PRO 6000 Blackwell, comporta o FLUX.2 em FP8 inteiro na VRAM com folga para resoluções maiores e LoRAs. A comparação entre ela e a L40S para cargas de inferência está em [L40S ou RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/), e o raciocínio geral de escolher placa pela memória está em [como escolher GPU para IA pela VRAM](https://blog.tyar.com.br/melhor-gpu-para-treinar-ia-como-escolher-pela-vram/).

Para quem vai começar pela mesa do criativo, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) permite equilibrar VRAM, RAM para offload e NVMe para a biblioteca de modelos sem pagar por componentes que o fluxo não usa.

### Não esqueça RAM, armazenamento e compartilhamento

- **RAM do sistema:** o próprio exemplo de group offloading do FLUX.2 pede 32 GB de RAM livre só para o modelo. Em produção, deixe margem para o ComfyUI, o sistema e outros aplicativos.
- **Armazenamento:** checkpoints, LoRAs, codificadores e VAEs se acumulam rápido, e cada imagem ou vídeo gerado também. NVMe local acelera o carregamento dos modelos; um storage central guarda o acervo. Os critérios estão em [como dimensionar storage para IA](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).
- **Vários usuários em uma GPU grande:** em GPUs de data center compatíveis, é possível particionar a placa, como explicado em [MIG da NVIDIA para dividir a GPU entre usuários](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/). Para geração de imagem pesada, porém, muitas vezes é melhor uma fila que entrega a GPU inteira a cada job.

## Erros comuns

1. **Comprar pela VRAM mínima do tutorial.** "Roda em 8 GB" quase sempre significa offload agressivo e geração lenta. Dimensione pelo modo que será usado em produção.
2. **Ignorar o codificador de texto.** No FLUX.2, ele é um LLM de porte considerável e ocupa memória junto com o modelo de difusão.
3. **Subdimensionar a RAM.** Offload e troca de modelos dependem da memória do host; pouca RAM gera travamentos e swap.
4. **Tratar vídeo como imagem.** Clipes de poucos segundos podem levar minutos mesmo em GPUs boas; calcule o volume diário antes de definir a configuração.
5. **Não verificar a licença do modelo.** Pesos abertos não significam uso comercial livre; confira os termos de cada modelo antes de colocar em produção.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega workstations e servidores com GPU para IA, com mais de 25 anos de experiência e mais de 18.700 máquinas entregues. Podemos dimensionar desde a workstation de um designer até um servidor com várias GPUs para atender a equipe toda com geração de imagens e vídeo. Veja as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e as [workstations de alta performance](https://tyar.com.br/produtos/workstations).

---

**Fontes:**

- [NVIDIA: FLUX.2 Image Generation Models Now Released, Optimized for NVIDIA RTX GPUs](https://blogs.nvidia.com/blog/rtx-ai-garage-flux-2-comfyui)
- [Hugging Face: Welcome FLUX.2 – BFL's new open image generation model](https://huggingface.co/blog/flux-2)
- [Hugging Face: Wan-AI/Wan2.2-TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)
- [Stability AI: Stable Diffusion 3.5 Models Optimized with TensorRT](https://stability.ai/news/stable-diffusion-35-models-optimized-with-tensorrt-deliver-2x-faster-performance-and-40-less-memory-on-nvidia-rtx-gpus)
