---
title: "Tradução automática com IA on-premise: hardware necessário"
slug: "traducao-automatica-com-ia-on-premise-hardware"
description: "Tradução automática com IA on-premise: modelos (TranslateGemma, Hunyuan-MT, OPUS-MT), quanta VRAM cada um pede e como dimensionar GPU e servidor."
date: "2026-12-23"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["tradução automática on-premise", "TranslateGemma", "Hunyuan-MT-7B", "NLLB-200", "CTranslate2", "OPUS-MT", "GPU para tradução"]
focus_keyword: "tradução automática on-premise"
link_terms: ["tradução automática on-premise", "TranslateGemma", "tradução com IA local"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Dá para fazer tradução automática com IA sem enviar documentos para a nuvem?"
    a: "Sim. Modelos abertos como TranslateGemma (4B, 12B e 27B), Hunyuan-MT-7B e OPUS-MT rodam em servidor ou workstation da própria empresa, sem que o texto saia da rede interna."
  - q: "Qual GPU preciso para rodar o TranslateGemma 27B?"
    a: "Em BF16 os pesos ocupam cerca de 54 GB; o Google indica que o modelo roda em uma única H100. Com quantização FP8 ou INT4 ele cabe em GPUs de 32 a 48 GB, como RTX PRO 5000 ou L40S."
  - q: "NLLB-200 pode ser usado em produção na empresa?"
    a: "Não sem cuidado: a Meta publica o NLLB-200 sob licença CC-BY-NC (não comercial) e o descreve como modelo de pesquisa, não liberado para produção. Para uso comercial, prefira modelos com licença permissiva."
  - q: "Tradução automática roda em CPU?"
    a: "Modelos pequenos, sim. No benchmark do CTranslate2, um modelo OPUS-MT chegou a cerca de 700 tokens/s em 4 threads de CPU com INT8, contra mais de 9.000 tokens/s em uma GPU A10G. Para volume alto ou LLMs de tradução, GPU é o caminho."
---

# Tradução automática com IA on-premise: hardware necessário

Tradução automática on-premise roda bem com uma única GPU de 24 a 48 GB para modelos de tradução de 4B a 12B parâmetros, e com uma GPU de 80 GB (ou duas menores) para modelos de 27B em precisão cheia. Modelos especializados pequenos, como OPUS-MT, rodam até em CPU, mas para volume corporativo e qualidade de LLM a GPU é o que define a velocidade. O dimensionamento depende de três fatores: tamanho do modelo, volume de texto por dia e quantos usuários traduzem ao mesmo tempo.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Há duas famílias de modelos: tradutores dedicados pequenos (OPUS-MT, NLLB) e LLMs ajustados para tradução (TranslateGemma, Hunyuan-MT-7B).
- O TranslateGemma 12B supera o Gemma 3 27B genérico no benchmark WMT24++, segundo o Google, com menos da metade dos parâmetros.
- Regra de memória: cerca de 2 GB de VRAM por bilhão de parâmetros em BF16, 1 GB em FP8 e 0,5 GB em INT4, mais folga para o KV cache.
- NLLB-200 tem licença não comercial (CC-BY-NC) e não é liberado para produção; confira a licença antes de escolher.
- Para a maioria das empresas, um servidor ou workstation com uma GPU de 48 GB atende um departamento inteiro.

## Por que levar a tradução para dentro da empresa?

Contratos, laudos, prontuários, documentação técnica de produto e correspondência com clientes estrangeiros carregam dados pessoais e segredos comerciais. Colar esse texto em um tradutor público significa enviá-lo a terceiros. Com o modelo rodando no próprio servidor, o texto não sai da rede, o que simplifica a conformidade com a LGPD (detalhamos isso em [LLM on-premise e LGPD com dados sensíveis](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/)).

Outros motivos práticos: custo previsível em vez de cobrança por caractere, glossário e terminologia da empresa aplicados de forma consistente (via prompt ou fine-tuning) e integração direta com o pipeline de documentos, por exemplo junto de uma solução de [análise de documentos com IA on-premise](https://blog.tyar.com.br/analise-de-documentos-com-ia-on-premise-hardware/).

## Quais modelos abertos de tradução existem hoje?

| Modelo | Tamanho | Idiomas | Licença / observação |
|---|---|---|---|
| OPUS-MT (Marian) | dezenas a centenas de milhões de parâmetros, um modelo por par de idiomas | por par | Leve, roda em CPU; qualidade inferior a LLMs em textos longos |
| NLLB-200 | 600M a 3,3B (denso) e versão MoE com checkpoint de ~350 GB | ~200 | CC-BY-NC, "não liberado para produção", entrada de até 512 tokens |
| Hunyuan-MT-7B | 7B | 33 idiomas, bidirecional | 1º lugar em 30 de 31 pares no WMT25; versão Chimera-7B combina várias saídas |
| TranslateGemma | 4B, 12B e 27B (base Gemma 3) | 55 idiomas avaliados | Lançado em jan/2026; 12B supera Gemma 3 27B no WMT24++ |
| LLM generalista (Qwen, Gemma, gpt-oss etc.) | 4B a 120B+ | dezenas | Traduz bem, mas consome mais hardware por palavra traduzida |

Dois pontos merecem atenção. Primeiro, a licença: o NLLB-200 é muito citado, mas o próprio model card da Meta diz que é um modelo de pesquisa, não destinado a produção, e sem uso para domínios médico ou jurídico. Segundo, o contexto: modelos dedicados antigos traduzem frase a frase, enquanto os LLMs de tradução mantêm coerência em parágrafos e documentos inteiros.

O Google posiciona cada tamanho do TranslateGemma assim: o 4B para dispositivos móveis e edge, o 12B para notebooks, e o 27B para uma única GPU H100 ou TPU na nuvem. Isso dá uma boa pista do hardware on-premise equivalente.

## Quanta VRAM cada modelo precisa?

A conta dos pesos é direta: parâmetros × bytes por parâmetro. Sobre esse valor, reserve de 20% a 40% para KV cache e lotes de requisições. A tabela abaixo é um ponto de partida (os valores de precisão reduzida pressupõem quantização; veja [quantização FP8 e INT4 e o impacto na memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/)).

| Modelo | Pesos em BF16 | Pesos em FP8 | Pesos em INT4 | GPU sugerida |
|---|---|---|---|---|
| TranslateGemma 4B | ~8 GB | ~4 GB | ~2 GB | 16–24 GB (RTX PRO 4000/4500) |
| Hunyuan-MT-7B | ~14 GB | ~7 GB | ~3,5 GB | 24 GB |
| TranslateGemma 12B | ~24 GB | ~12 GB | ~6 GB | 32–48 GB (RTX PRO 5000, L40S) |
| TranslateGemma 27B | ~54 GB | ~27 GB | ~14 GB | 80 GB+ em BF16; 48 GB em FP8 |
| NLLB-200 3.3B | ~6,6 GB | — | — | 16 GB (uso de pesquisa) |

Para comparar as placas de entrada e intermediárias, temos um artigo específico sobre [RTX PRO 4000, 4500 ou 5000 Blackwell para IA](https://blog.tyar.com.br/rtx-pro-4000-4500-ou-5000-blackwell-qual-gpu-para-ia/).

## Tradução em CPU funciona?

Para modelos dedicados pequenos, sim. O benchmark publicado pelo projeto CTranslate2 (motor de inferência otimizado para Transformers, que suporta OPUS-MT, NLLB, M2M-100 e MADLAD-400) mostra a diferença de forma clara, na tradução inglês→alemão do newstest2014:

| Ambiente | Configuração | Tokens/s | Memória |
|---|---|---|---|
| CPU Xeon 8275CL, 4 threads | Transformers (sem otimização) | 147 | 2,3 GB RAM |
| CPU Xeon 8275CL, 4 threads | CTranslate2 INT8 | 696 | 516 MB RAM |
| GPU NVIDIA A10G | Transformers | 1.023 | 4,1 GB VRAM |
| GPU NVIDIA A10G | CTranslate2 FP16 | 9.297 | 909 MB VRAM |

Duas lições: o motor de inferência importa tanto quanto o hardware (o CTranslate2 multiplicou por quase 5 a velocidade em CPU e por 9 em GPU, com BLEU praticamente igual), e a GPU entrega uma ordem de grandeza a mais de vazão. O projeto alerta que os números valem só para aquela configuração e versão, então trate-os como referência relativa. Para LLMs de tradução (7B a 27B), CPU só faz sentido em uso esporádico; os limites estão em [LLM em CPU sem GPU: quando vale a pena](https://blog.tyar.com.br/llm-em-cpu-sem-gpu-quando-vale-a-pena/).

## Como dimensionar: três cenários práticos

**1. Escritório jurídico ou consultoria (5 a 15 tradutores, documentos sigilosos).** TranslateGemma 12B ou Hunyuan-MT-7B em FP8, servido por vLLM ou Ollama, em uma workstation ou servidor torre com uma GPU de 32 a 48 GB, 128 GB de RAM e SSD NVMe de 2 TB. Atende pedidos simultâneos com folga e mantém tudo na rede interna.

**2. Indústria exportadora (documentação técnica, manuais, catálogos em vários idiomas).** O volume é em lote, não interativo. Um servidor com 2 GPUs de 48 GB permite rodar o TranslateGemma 27B em FP8 com lotes grandes durante a noite, ou dois modelos lado a lado (um geral e um ajustado ao glossário da empresa). Planeje storage para o acervo de originais e traduções e um modelo pequeno de OCR se houver PDFs escaneados.

**3. Portal ou atendimento com tradução em tempo real (centenas de usuários).** Aqui pesa a latência. Use um modelo menor (4B ou 7B) quantizado, várias réplicas e balanceamento entre GPUs. Um servidor rack com 4 GPUs costuma ser o ponto de partida; meça tokens por segundo e tempo até o primeiro token com a carga real antes de fechar a compra.

Na hora de transformar esses cenários em configuração (GPU, RAM, disco, fonte e refrigeração), vale pedir uma [workstation para IA sob medida](https://workstations.tyar.com.br/) quando o uso é departamental, ou um servidor quando há muitos usuários simultâneos.

## Erros comuns

- **Escolher o modelo pelo nome famoso, não pela licença.** NLLB-200 é CC-BY-NC; usá-lo em produto ou serviço comercial pode violar a licença.
- **Dimensionar só pelos pesos.** Traduzir documentos longos consome KV cache; sem folga de memória, o servidor perde vazão ou recusa requisições.
- **Ignorar o motor de inferência.** Rodar o modelo "cru" no Transformers desperdiça a maior parte da capacidade da GPU, como mostram os números do CTranslate2.
- **Comprar um modelo grande quando um modelo pequeno especializado resolve.** O TranslateGemma 12B bate um LLM genérico de 27B na tradução; menos parâmetros significa GPU mais barata e mais usuários por placa. O raciocínio é o mesmo de [small language models na empresa](https://blog.tyar.com.br/small-language-model-slm-na-empresa-hardware/).
- **Não validar a qualidade nos pares de idioma reais.** Os benchmarks medem pares e domínios específicos; teste com seus contratos, manuais e glossário antes de padronizar.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations para IA, com marcas homologadas e consultoria desde o primeiro contato. Para um projeto de tradução automática on-premise, ajudamos a escolher entre workstation e servidor, definir a GPU pelo modelo e pelo volume de texto e entregar o equipamento pronto para rodar. Veja as opções em [soluções de hardware para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e [servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Google — TranslateGemma: A new suite of open translation models](https://blog.google/innovation-and-ai/technology/developers-tools/translategemma/)
- [Hugging Face — facebook/nllb-200-3.3B (model card)](https://huggingface.co/facebook/nllb-200-3.3B)
- [Hugging Face — facebook/nllb-moe-54b](https://huggingface.co/facebook/nllb-moe-54b)
- [arXiv — Hunyuan-MT Technical Report](https://arxiv.org/abs/2509.05209)
- [GitHub — OpenNMT/CTranslate2 (benchmarks)](https://github.com/OpenNMT/CTranslate2)
