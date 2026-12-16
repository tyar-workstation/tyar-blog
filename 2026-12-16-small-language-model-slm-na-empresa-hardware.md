---
title: "Small language model (SLM): quando basta e qual hardware usar"
slug: "small-language-model-slm-na-empresa-hardware"
description: "O que é um small language model (SLM), quando ele substitui um LLM grande na empresa e quanta VRAM pedem Gemma 3, Phi-4-mini e Qwen3 de 1B a 32B."
date: "2026-12-16"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["small language model", "SLM", "Gemma 3", "Phi-4-mini", "Qwen3", "VRAM", "agentes de IA"]
focus_keyword: "small language model"
link_terms: ["small language model", "SLM", "modelos de linguagem pequenos", "modelo pequeno especializado"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é um small language model (SLM)?"
    a: "É um modelo de linguagem pequeno o bastante para rodar em um equipamento comum, como uma workstation ou notebook, com latência adequada para um usuário. Pesquisadores da NVIDIA consideram SLM a maioria dos modelos abaixo de 10 bilhões de parâmetros."
  - q: "Quanta VRAM um SLM precisa?"
    a: "Depende do tamanho e da precisão. Segundo o Google, os pesos do Gemma 3 4B ocupam 8 GB em BF16 e 2,6 GB em int4; o Gemma 3 12B ocupa 24 GB em BF16 e 6,6 GB em int4. O KV cache do contexto e dos usuários simultâneos vem por cima desses valores."
  - q: "Um SLM substitui o ChatGPT ou um LLM grande na empresa?"
    a: "Em tarefas delimitadas e repetitivas, como classificação, extração de dados, chamadas de ferramentas e resumo de formatos conhecidos, muitas vezes sim, principalmente após ajuste fino. Para raciocínio aberto e conversas gerais, o LLM grande continua melhor. A arquitetura mais comum combina os dois."
  - q: "Quanto custa rodar um SLM em comparação com um LLM?"
    a: "O artigo da NVIDIA Research afirma que servir um SLM de 7B é de 10 a 30 vezes mais barato, em latência, energia e FLOPs, do que um LLM de 70B a 175B. Isso permite usar GPUs menores ou atender mais usuários por GPU."
---

# Small language model (SLM): quando basta e qual hardware usar

Um small language model (SLM) é um modelo de linguagem pequeno, em geral abaixo de 10 bilhões de parâmetros, que roda em uma única GPU de workstation com baixa latência. Ele basta quando a tarefa é delimitada e repetitiva, como extrair dados, classificar, chamar ferramentas ou resumir documentos de formato conhecido. Nesses casos, segundo a NVIDIA Research, custa de 10 a 30 vezes menos para servir que um LLM de 70B a 175B.

Este artigo aprofunda um ponto do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Definição prática:** SLM é o modelo que cabe em um equipamento comum e responde rápido para um usuário; a NVIDIA Research enquadra a maioria dos modelos abaixo de 10B nessa categoria.
- **Memória:** os pesos do Gemma 3 4B ocupam 2,6 GB em int4; o 12B, 6,6 GB; o 27B, 14,1 GB, segundo o Google. Some o KV cache.
- **Custo:** servir um modelo de 7B é de 10 a 30 vezes mais barato que um de 70B a 175B, em latência, energia e FLOPs.
- **Ajuste fino barato:** ensinar uma habilidade nova a um SLM leva poucas horas de GPU, contra dias ou semanas em um LLM grande.
- **Arquitetura recomendada:** SLMs fazem o grosso das tarefas e um LLM grande é chamado só quando necessário.

## O que é um small language model?

Não existe um limite oficial de parâmetros. O artigo "Small Language Models are the Future of Agentic AI", de pesquisadores da NVIDIA Research, define SLM como um modelo que "cabe em um dispositivo eletrônico comum" e faz inferência com latência baixa o bastante para atender as requisições de um usuário. Os autores acrescentam que, em 2025, a maioria dos modelos abaixo de 10 bilhões de parâmetros se encaixa nessa definição.

Para quem compra hardware, a definição funcional importa mais que o número: um SLM é o modelo que roda inteiro em uma GPU de workstation, sem precisar de servidor multi-GPU, e ainda deixa memória para contexto e usuários simultâneos.

## Quais SLMs estão disponíveis com pesos abertos?

| Família | Tamanhos | Contexto | Licença |
|---|---|---|---|
| Qwen3 (densos) | 0,6B · 1,7B · 4B | 32K | Apache 2.0 |
| Qwen3 (densos) | 8B · 14B · 32B | 128K | Apache 2.0 |
| Phi-4-mini-instruct | 3,8B | 128K | MIT |
| Gemma 3 | 1B · 4B · 12B · 27B | — | Termos de uso do Gemma |
| NVIDIA Nemotron Nano 2 | 9B (Mamba-Transformer) | 128K | Pesos abertos (NVIDIA) |

Os modelos de 12B a 32B ficam na fronteira: não são "pequenos" pelo critério de 10B, mas ainda cabem em uma única GPU quando quantizados. Para modelos maiores, do tipo MoE, veja [requisitos de hardware do gpt-oss, Qwen3 e DeepSeek](https://blog.tyar.com.br/gpt-oss-qwen3-deepseek-requisitos-de-hardware/).

## Quanta VRAM um SLM precisa?

O Google publicou a memória dos pesos do Gemma 3 em BF16 e em int4 com treinamento consciente de quantização (QAT). Os números valem só para os pesos; o KV cache vem por cima.

| Modelo | Pesos em BF16 | Pesos em int4 (QAT) | Referência de GPU citada pelo Google |
|---|---|---|---|
| Gemma 3 1B | 2 GB | 0,5 GB | Dispositivos com poucos recursos |
| Gemma 3 4B | 8 GB | 2,6 GB | Dispositivos com poucos recursos |
| Gemma 3 12B | 24 GB | 6,6 GB | GPU de notebook com 8 GB (int4) |
| Gemma 3 27B | 54 GB | 14,1 GB | GPU desktop de 24 GB (int4) |

A regra por trás da tabela é simples: cerca de 2 bytes por parâmetro em BF16 e cerca de meio byte em 4 bits. Por ela, o Phi-4-mini (3,8B) ocupa perto de 7,6 GB em BF16, e o Qwen3-8B fica perto de 16 GB em BF16 ou 4 a 5 GB em 4 bits. As perdas de qualidade de cada formato estão em [quantização de LLM: FP8, INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

### E o KV cache?

É ele que define quantas conversas cabem ao mesmo tempo. Com contexto de 128K, uma única sessão longa pode ocupar vários GB. Por isso, um SLM que "cabe em 8 GB" para um usuário pode precisar de 24 a 48 GB para atender um departamento inteiro com documentos longos. A conta de concorrência está em [chatbot interno com IA: quantos usuários por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).

## Quando um SLM basta (e quando não basta)?

| Tarefa | SLM | LLM grande |
|---|---|---|
| Extração de campos de notas, contratos e formulários | Indicado (de preferência ajustado) | Excesso de capacidade |
| Classificação e roteamento de chamados ou e-mails | Indicado | Excesso de capacidade |
| Chamada de ferramentas e APIs em agentes | Indicado para passos repetitivos | Para planejamento complexo |
| Resumo de documentos de formato conhecido | Indicado | Opcional |
| Text-to-SQL em esquema fixo | Viável com ajuste fino | Para esquemas grandes e perguntas abertas |
| Conversa geral e raciocínio aberto | Limitado | Indicado |
| Código em bases grandes | Autocompletar | Geração e revisão complexas |

O argumento central da NVIDIA é que, em sistemas de agentes, a maior parte das chamadas ao modelo são tarefas estreitas e repetidas: formatar uma saída, escolher uma ferramenta, preencher um JSON. Para elas, um SLM especializado é suficiente e muito mais barato. A proposta é uma arquitetura heterogênea: SLMs fazem a maior parte das subtarefas e um LLM é chamado seletivamente. Detalhamos a infraestrutura desse tipo de sistema em [agentes de IA on-premise: infraestrutura e hardware](https://blog.tyar.com.br/agentes-de-ia-on-premise-infraestrutura-e-hardware/).

## Por que o ajuste fino muda a conta

Um SLM genérico erra mais que um LLM grande. Um SLM ajustado para uma tarefa específica frequentemente alcança o LLM nessa tarefa. A NVIDIA afirma que adicionar uma habilidade ou corrigir um comportamento em um SLM leva poucas horas de GPU, contra dias ou semanas em um LLM grande.

Na prática, isso significa que o mesmo servidor pode treinar e servir. Com adaptadores LoRA, dá até para manter várias versões especializadas sobre um único modelo base, como mostramos em [multi-LoRA: vários LLMs ajustados na mesma GPU](https://blog.tyar.com.br/multi-lora-varios-llms-ajustados-na-mesma-gpu/).

## Exemplos de dimensionamento

Valores de pesos pela regra de bytes por parâmetro e pelos números do Google. Ajuste o KV cache conforme contexto e concorrência reais.

| Cenário | Modelo e formato | Pesos (aprox.) | Configuração sugerida |
|---|---|---|---|
| Piloto de extração de dados, 1 a 5 usuários | Phi-4-mini ou Qwen3-4B (BF16) | ~8 GB | Workstation com GPU de 16 a 24 GB |
| Classificação de chamados em lote | Gemma 3 12B (int4) | 6,6 GB | GPU de 16 GB; vazão alta em lote |
| Agente interno com chamadas de ferramentas, ~50 usuários | Qwen3-8B (FP8) | ~8 GB | GPU de 48 GB, com folga para KV cache |
| Vários SLMs especializados + um LLM de apoio | 3 SLMs de 4B a 8B + LLM MoE | variável | Servidor com 2 GPUs de 96 GB ou mais |
| Ajuste fino e serviço na mesma máquina | SLM de 8B com LoRA | ~16 GB em BF16 | Workstation com GPU de 48 a 96 GB |

Para pilotos e para o time que ajusta os modelos, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma GPU de 48 a 96 GB costuma atender treino e inferência ao mesmo tempo. Quando o uso cresce para muitos departamentos, o caminho é um servidor com GPU dimensionado pela concorrência. Em casos de baixíssima demanda, um SLM quantizado roda até em CPU, como mostramos em [LLM em CPU, sem GPU](https://blog.tyar.com.br/llm-em-cpu-sem-gpu-quando-vale-a-pena/).

## Como escolher um SLM para a empresa

1. **Liste as tarefas, não o modelo.** Separe o que é estreito e repetitivo (candidato a SLM) do que é aberto (candidato a LLM).
2. **Monte um conjunto de teste com dados reais.** Compare dois ou três SLMs com o LLM de referência na mesma tarefa.
3. **Teste a versão ajustada.** Muitas vezes o SLM só empata com o LLM depois do ajuste fino.
4. **Confira contexto e licença.** Qwen3 de 0,6B a 4B tem 32K de contexto; o Phi-4-mini tem 128K e licença MIT.
5. **Dimensione a GPU pela concorrência.** Pesos pequenos liberam memória para KV cache; é ela que define quantos usuários cabem.

## Erros comuns

- **Comparar SLM genérico com LLM grande e descartar o SLM.** A comparação justa é na tarefa específica, de preferência após ajuste fino.
- **Comprar GPU pela memória dos pesos.** Um modelo de 3 GB com 50 usuários e contexto longo pode precisar de dezenas de GB.
- **Usar um único modelo grande para tudo.** Classificação e extração em massa ficam caras e lentas quando passam pelo LLM de maior porte.
- **Ignorar o contexto máximo.** Um SLM de 32K não processa um contrato longo inteiro de uma vez; ou se divide o texto ou se escolhe um modelo de 128K.
- **Esquecer a licença.** Apache 2.0, MIT e termos próprios têm condições diferentes para uso comercial.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega workstations e servidores para IA a partir das tarefas, do modelo e do número de usuários de cada projeto. Com mais de 25 anos de experiência, mais de 3.600 projetos e marcas homologadas, nossa consultoria ajuda a decidir onde um SLM basta e onde vale um LLM maior, e acompanha a operação com suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e as [workstations para IA](https://tyar.com.br/produtos/workstations).

---

**Fontes:**

- [Belcak et al. (NVIDIA Research) – Small Language Models are the Future of Agentic AI (arXiv)](https://arxiv.org/html/2506.02153v2)
- [NVIDIA Technical Blog – How Small Language Models Are Key to Scalable Agentic AI](https://developer.nvidia.com/blog/how-small-language-models-are-key-to-scalable-agentic-ai)
- [Google Developers Blog – Gemma 3 QAT Models](https://developers.googleblog.com/en/gemma-3-quantized-aware-trained-state-of-the-art-ai-to-consumer-gpus/)
- [Microsoft – Phi-4-mini-instruct (Hugging Face)](https://huggingface.co/microsoft/Phi-4-mini-instruct)
- [Qwen – Qwen3: Think Deeper, Act Faster](https://qwenlm.github.io/blog/qwen3/)
