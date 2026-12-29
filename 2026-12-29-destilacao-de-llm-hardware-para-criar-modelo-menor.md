---
title: "Destilação de LLM: hardware para criar um modelo menor"
slug: "destilacao-de-llm-hardware-para-criar-modelo-menor"
description: "Destilação de LLM na empresa: como o modelo professor e o aluno usam GPU, quanta VRAM cada etapa exige e quando destilar compensa mais que fine-tuning."
date: "2026-12-29"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["destilação de LLM", "knowledge distillation", "modelo professor e aluno", "Minitron", "GKD", "dados sintéticos", "fine-tuning"]
focus_keyword: "destilação de LLM"
link_terms: ["destilação de LLM", "knowledge distillation", "modelo professor"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é destilação de LLM?"
    a: "É treinar um modelo menor (aluno) para imitar um modelo maior (professor), usando as respostas ou as probabilidades de saída do professor como alvo. O resultado é um modelo mais barato de servir que preserva boa parte da qualidade do professor na tarefa escolhida."
  - q: "Preciso de um servidor maior para destilar do que para servir o modelo?"
    a: "Sim, durante o projeto. Na destilação por logits o professor roda em inferência a cada passo enquanto o aluno é treinado, então os dois ocupam GPU ao mesmo tempo. Depois de pronto, o aluno roda em hardware bem menor que o professor."
  - q: "Destilação por dados sintéticos exige o mesmo hardware que a destilação por logits?"
    a: "Não. Na destilação por dados sintéticos o professor só gera textos numa etapa separada, e o aluno é treinado depois com fine-tuning comum. As duas etapas podem usar a mesma máquina em momentos diferentes, o que reduz a VRAM exigida de uma vez."
  - q: "Quantos dados a destilação exige?"
    a: "Depende da abordagem. A DeepSeek destilou o R1 em modelos Qwen2.5 e Llama com cerca de 800 mil amostras geradas pelo professor; a NVIDIA, no Minitron, usou 94 bilhões de tokens para recuperar a qualidade de modelos podados de 15B para 8B e 4B."
---

# Destilação de LLM: hardware para criar um modelo menor

A destilação de LLM treina um modelo pequeno (o aluno) para imitar um modelo grande (o professor), e o hardware necessário depende de qual dos dois você precisa ter carregado ao mesmo tempo. Na destilação por dados sintéticos, basta um servidor que rode o professor em inferência e depois faça fine-tuning do aluno; na destilação por logits, professor e aluno ocupam as GPUs juntos a cada passo de treino, e a VRAM passa a ser o fator decisivo.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Destilar faz sentido quando um modelo grande resolve bem a tarefa, mas custa caro demais para servir em produção.
- Há dois caminhos principais: **dados sintéticos** (o professor gera respostas, o aluno faz fine-tuning) e **logits** (o aluno aprende as probabilidades do professor em tempo real).
- No caminho por logits, a VRAM precisa comportar o professor em inferência mais o aluno em treino (pesos, gradientes e estados do otimizador).
- A NVIDIA derivou modelos de 8B e 4B a partir de um de 15B com até 40× menos tokens de treino do que treinar do zero.
- O ganho aparece na inferência: o aluno roda em GPU menor, com mais usuários por placa e menor latência.

## O que é destilação de LLM e por que a empresa faria isso?

Um modelo de 70B ou maior pode responder muito bem ao seu caso de uso (classificar chamados, extrair campos de contratos, responder dúvidas internas), mas exige várias GPUs de alta memória para servir. A destilação transfere esse comportamento para um modelo de 1B a 8B, que roda numa única GPU e responde mais rápido.

Essa é a lógica por trás de vários modelos abertos conhecidos. A DeepSeek, por exemplo, usou cerca de 800 mil amostras geradas pelo DeepSeek-R1 para ajustar modelos Qwen2.5 (1,5B a 32B) e Llama (8B e 70B) por 2 a 3 épocas, transferindo a capacidade de raciocínio para modelos menores. Se o objetivo da empresa é um modelo compacto e especializado, vale ler também nosso artigo sobre [small language models (SLM) na empresa e o hardware necessário](https://blog.tyar.com.br/small-language-model-slm-na-empresa-hardware/).

## Quais são os tipos de destilação e o que cada um exige do hardware?

| Abordagem | Como funciona | Professor e aluno juntos na GPU? | Gargalo de hardware |
|---|---|---|---|
| Dados sintéticos (destilação de sequência) | O professor gera respostas para milhares de prompts; o aluno faz fine-tuning supervisionado nesses textos | Não, são etapas separadas | Throughput de inferência na geração; VRAM do fine-tuning na segunda etapa |
| Logits (KD clássica) | O aluno é treinado para aproximar a distribuição de probabilidades do professor (divergência KL) | Sim, a cada passo | VRAM total: professor em inferência + aluno em treino |
| On-policy (GKD) | O aluno gera as próprias sequências e o professor dá o retorno token a token | Sim, e o aluno também gera texto durante o treino | VRAM e tempo de geração dentro do loop de treino |
| Poda + destilação (Minitron) | O modelo grande é podado (camadas, largura) e a versão menor é retreinada com o original como professor | Sim | Compute de retreino em escala de bilhões de tokens |

### Destilação por dados sintéticos

É o caminho mais simples e o mais comum em empresas. A primeira etapa é pura inferência: o professor roda num motor como vLLM e processa um grande lote de prompts. Aqui valem as mesmas regras de [inferência em lote de LLM](https://blog.tyar.com.br/inferencia-em-lote-llm-como-dimensionar/): o que importa é tokens por segundo agregados, não latência. A segunda etapa é um fine-tuning comum do aluno, dimensionado como explicamos em [servidor para fine-tuning de LLM: GPU, VRAM e RAM](https://blog.tyar.com.br/servidor-para-fine-tuning-de-llm-gpu-vram-e-ram/).

A vantagem é que a mesma máquina pode fazer as duas etapas em momentos diferentes. O professor nunca precisa dividir memória com o aluno.

### Destilação por logits

Aqui o aluno aprende não só a resposta final, mas a distribuição inteira de probabilidades do professor para cada token. Isso transmite mais informação por exemplo, mas tem um custo: a NVIDIA observa que esse estilo exige suporte do framework de treino, porque os logits são grandes demais para armazenar. Na prática, o professor faz o forward pass junto com o aluno a cada passo.

Foi assim que a NVIDIA criou o Minitron: a partir do Nemotron-4 15B, derivou modelos de 8,3B e 4,2B com 94 bilhões de tokens de retreino, usando menos de 3% dos dados originais. Segundo o artigo, isso exigiu até 40× menos tokens por modelo do que treinar do zero, gerou economia de 1,8× no compute da família inteira e melhorou o MMLU em até 16% frente ao treino do zero. A recomendação do estudo é retreinar exclusivamente com perda de destilação (KL divergence) em vez do treino convencional.

### Destilação on-policy (GKD)

Na biblioteca TRL, da Hugging Face, o GKDTrainer recebe o modelo aluno e o `teacher_model` ao mesmo tempo. O parâmetro `lmbda` controla a fração de lotes gerados pelo próprio aluno (0,5 por padrão), e a documentação indica que dados on-policy tendem a funcionar melhor. O custo é que, além do treino, o aluno gera texto dentro do loop, o que aumenta o tempo por passo.

## Como dimensionar a VRAM para destilação por logits?

A conta tem duas parcelas:

1. **Professor em inferência:** só os pesos e as ativações do forward pass, sem gradientes. Em BF16 são 2 bytes por parâmetro; um professor de 70B ocupa cerca de 140 GB só de pesos. Quantizar o professor em FP8 reduz isso pela metade (veja nosso artigo sobre [quantização de LLM em FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/)).
2. **Aluno em treino completo:** com Adam em precisão mista, o artigo do ZeRO calcula 16 bytes por parâmetro para pesos, gradientes e estados do otimizador, sem contar ativações. Um aluno de 8B fica na casa de 128 GB antes das ativações.

Somando, um par professor 70B (BF16) + aluno 8B (treino completo) passa de 260 GB antes das ativações, o que já exige várias GPUs de 80 GB ou mais com sharding. Técnicas como ZeRO e FSDP distribuem esse estado entre as placas; detalhamos isso em [DeepSpeed ZeRO ou FSDP: memória por GPU no treino](https://blog.tyar.com.br/deepspeed-zero-ou-fsdp-memoria-por-gpu-no-treino/).

### Exemplos práticos de dimensionamento

| Cenário | Abordagem sugerida | Configuração típica |
|---|---|---|
| Classificador de chamados: professor 32B → aluno 3B | Dados sintéticos | 1 servidor com 2 a 4 GPUs de 48 GB ou mais; professor gera os dados, depois LoRA ou fine-tuning completo do aluno |
| Extração de contratos: professor 70B → aluno 8B | Dados sintéticos, depois logits se a qualidade não bastar | 4 a 8 GPUs de 80 GB ou mais; professor em FP8 para caber junto com o aluno |
| Família própria de modelos a partir de um base grande | Poda + logits | Cluster multi-nó; o Minitron usou nós DGX A100 com 8 GPUs de 80 GB |

Para a fase de prototipagem (gerar um primeiro lote de dados, testar o aluno em escala pequena), uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma ou duas GPUs de grande VRAM costuma bastar. O servidor multi-GPU entra quando o projeto vai para logits ou para alunos acima de alguns bilhões de parâmetros.

## Destilação, fine-tuning ou RAG: quando escolher cada um?

Destilação não substitui RAG: se o problema é o modelo não conhecer documentos internos atualizados, o caminho continua sendo recuperação de contexto. A destilação resolve outro problema, o custo de servir. Comparamos o impacto de cada abordagem no hardware em [fine-tuning ou RAG: impacto no hardware](https://blog.tyar.com.br/fine-tuning-ou-rag-impacto-no-hardware/).

Regra prática: se um modelo grande já atende a tarefa e o volume de requisições é alto, destilar paga o investimento em GPU de treino com economia contínua na inferência. Se o volume é baixo, servir o modelo grande quantizado pode sair mais barato do que montar o pipeline de destilação.

## Erros comuns

- **Dimensionar só pelo aluno.** Na destilação por logits, o professor ocupa memória o tempo todo. Esquecer essa parcela é o erro de dimensionamento mais frequente.
- **Pular a etapa de dados sintéticos.** Ela é mais barata e muitas vezes suficiente. Comece por ela e só avance para logits se a qualidade não atingir a meta.
- **Usar professor e aluno com tokenizadores diferentes na destilação por logits.** A comparação de probabilidades token a token pressupõe vocabulários compatíveis; com tokenizadores distintos, fique na destilação por sequência.
- **Não medir o ganho na inferência.** O objetivo é servir mais barato; compare tokens por segundo e usuários por GPU do aluno contra o professor quantizado antes de declarar sucesso.
- **Ignorar a licença do professor.** Alguns modelos abertos restringem o uso das saídas para treinar outros modelos. Confira antes de gerar o conjunto de dados.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations com GPU para todo o ciclo da destilação: a máquina para gerar dados com o professor, o servidor multi-GPU para treinar o aluno e o hardware enxuto para servir o modelo final. São mais de 25 anos de experiência e mais de 3.600 projetos, com consultoria desde o primeiro contato e suporte pós-venda.

Conheça as soluções de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores com GPU](https://tyar.com.br/produtos/servidores) para dimensionar o seu projeto.

---

**Fontes:**

- [Compact Language Models via Pruning and Knowledge Distillation (Minitron), arXiv 2407.14679](https://arxiv.org/html/2407.14679v2)
- [NVIDIA Technical Blog: How to Prune and Distill Llama-3.1 8B to an NVIDIA Llama-3.1-Minitron 4B Model](https://developer.nvidia.com/blog/how-to-prune-and-distill-llama-3-1-8b-to-an-nvidia-llama-3-1-minitron-4b-model)
- [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning, arXiv 2501.12948](https://arxiv.org/pdf/2501.12948)
- [Hugging Face TRL: Generalized Knowledge Distillation Trainer](https://huggingface.co/docs/trl/gkd_trainer)
- [ZeRO: Memory Optimizations Toward Training Trillion Parameter Models, arXiv 1910.02054](https://arxiv.org/abs/1910.02054)
