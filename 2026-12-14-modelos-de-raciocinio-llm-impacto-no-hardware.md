---
title: "Modelos de raciocínio (LLM): qual o impacto no hardware?"
slug: "modelos-de-raciocinio-llm-impacto-no-hardware"
description: "Modelos de raciocínio geram milhares de tokens antes de responder. Veja o impacto em GPU, KV cache e usuários por servidor e como dimensionar on-premise."
date: "2026-12-14"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["modelos de raciocínio", "reasoning effort", "thinking budget", "gpt-oss", "DeepSeek-R1", "Qwen3", "vLLM"]
focus_keyword: "modelos de raciocínio impacto no hardware"
link_terms: ["modelos de raciocínio", "reasoning effort", "thinking budget", "tokens de raciocínio"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Modelos de raciocínio precisam de GPU maior?"
    a: "Não necessariamente de mais memória para os pesos, que são os mesmos. O que cresce é o número de tokens gerados por resposta: mais KV cache por usuário, mais tempo de GPU por pergunta e menos respostas por hora no mesmo servidor."
  - q: "Quantos tokens um modelo de raciocínio gera por pergunta?"
    a: "Depende do modelo e da tarefa. No AIME, o DeepSeek-R1-0528 usa em média 23 mil tokens por questão (a versão anterior usava 12 mil), e o gpt-oss-20b passa de 20 mil tokens de cadeia de raciocínio por problema."
  - q: "Dá para limitar quanto o modelo pensa?"
    a: "Sim. O gpt-oss tem níveis de raciocínio low, medium e high definidos no prompt de sistema, o Qwen3 alterna entre modo thinking e non-thinking, e o vLLM aceita o parâmetro thinking_token_budget para limitar os tokens de raciocínio por requisição."
  - q: "Vale usar raciocínio em um chatbot interno?"
    a: "Só nas perguntas que ganham com isso, como cálculos, análise de regras e código. Para perguntas simples, o modo sem raciocínio ou o nível low responde mais rápido e consome muito menos GPU."
---

# Modelos de raciocínio (LLM): qual o impacto no hardware?

Modelos de raciocínio, como DeepSeek-R1, gpt-oss e Qwen3 em modo thinking, geram uma longa cadeia de tokens antes da resposta final. Os pesos ocupam a mesma memória, mas cada pergunta passa a consumir de dezenas a centenas de vezes mais tokens, o que aumenta o KV cache por usuário, o tempo de resposta e reduz quantas pessoas um servidor atende. Dimensionar para raciocínio é dimensionar para tokens gerados, não só para o tamanho do modelo.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- No AIME, o DeepSeek-R1-0528 usa em média **23 mil tokens por questão**, contra 12 mil da versão anterior; o gpt-oss-20b passa de **20 mil tokens** de raciocínio por problema.
- A NVIDIA estima que perguntas difíceis podem exigir **mais de 100 vezes** o processamento de uma inferência comum de LLM.
- A memória dos pesos não muda; o que cresce é o **KV cache** de cada conversa e o **tempo de GPU** por resposta.
- O controle está no software: níveis low/medium/high no gpt-oss, modo thinking/non-thinking no Qwen3 e `thinking_token_budget` no vLLM.
- Dimensione pelo mix real de perguntas: quantas precisam de raciocínio e com qual orçamento de tokens.

## O que muda quando o modelo "pensa" antes de responder?

Um LLM tradicional recebe o prompt, processa a entrada (prefill) e gera a resposta token a token (decode). Um modelo de raciocínio faz o mesmo, mas antes da resposta escreve um rascunho de passos intermediários, a cadeia de raciocínio. Esses tokens são gerados pela GPU exatamente como os da resposta: ocupam memória, consomem tempo de decode e contam no custo.

O model card do gpt-oss resume a troca: aumentar o nível de raciocínio aumenta o comprimento médio da cadeia de raciocínio, e cadeias mais longas trazem mais acerto "a um aumento relativamente grande de latência e custo da resposta final". A NVIDIA, ao explicar o escalonamento em tempo de inferência, afirma que esse processo pode levar minutos e "facilmente exigir mais de 100x de processamento" em perguntas difíceis, comparado a uma única passada de inferência em um LLM tradicional.

## Quantos tokens um modelo de raciocínio gera?

Os números publicados pelos próprios fabricantes mostram a ordem de grandeza:

| Modelo | Cenário | Tokens gerados | Acerto |
|---|---|---|---|
| DeepSeek-R1 (versão anterior) | AIME, média por questão | ~12 mil | 70,0% (AIME 2025) |
| DeepSeek-R1-0528 | AIME, média por questão | ~23 mil | 87,5% (AIME 2025) |
| gpt-oss-20b (high) | AIME, média por problema | mais de 20 mil | 91,7% (AIME 2025) |
| DeepSeek-R1-0528 | Limite usado na avaliação | até 64 mil por resposta | — |

O caso do DeepSeek é didático: a versão nova quase dobrou os tokens por questão e ganhou 17,5 pontos de acerto. Mais qualidade, mas praticamente o dobro de GPU por pergunta.

O nível de raciocínio também muda o resultado. No gpt-oss-120b, o AIME 2025 sem ferramentas vai de 50,4% (low) para 80,0% (medium) e 92,5% (high). O gpt-oss-20b vai de 37,1% para 72,1% e 91,7%. O ganho é grande em problemas difíceis; em perguntas simples de um chatbot corporativo, a diferença tende a ser pequena e o custo de tokens continua lá.

## Onde isso pesa no servidor?

### Memória dos pesos: não muda

O modelo é o mesmo. O gpt-oss-120b, com pesos MoE quantizados em MXFP4 (4,25 bits por parâmetro), cabe em uma GPU de 80 GB, e o gpt-oss-20b roda com 16 GB, ativando ou não o raciocínio. Os requisitos de memória por modelo estão em [requisitos de hardware do gpt-oss, Qwen3 e DeepSeek](https://blog.tyar.com.br/gpt-oss-qwen3-deepseek-requisitos-de-hardware/).

### KV cache: cresce com cada token de raciocínio

O KV cache guarda chaves e valores de todos os tokens da conversa, inclusive os de raciocínio enquanto são gerados. Uma resposta de 20 mil tokens ocupa, durante a geração, o mesmo KV cache de um prompt de 20 mil tokens. Com dezenas de usuários simultâneos, isso consome a memória que sobra depois dos pesos e limita o lote. A conta de memória por token está em [KV cache e contexto longo: quanta memória de GPU](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).

### Tempo de GPU e latência: crescem linearmente

O decode é feito um token por vez para cada usuário. Para ilustrar, suponha uma velocidade de 50 tokens/s por usuário (o valor real depende de GPU, modelo e carga; meça no seu ambiente):

| Resposta | Tokens gerados | Tempo até terminar (a 50 tokens/s) |
|---|---|---|
| Sem raciocínio, resposta curta | 500 | 10 s |
| Raciocínio moderado | 5.000 | 100 s |
| Raciocínio longo (média do R1-0528 no AIME) | 23.000 | 460 s |

Para o usuário, o tempo até o primeiro token útil da resposta passa a incluir todo o raciocínio. Por isso, em modelos de raciocínio, a métrica que importa é o tempo total até a resposta, não só o TTFT. Veja como medir em [benchmark de LLM: TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/).

### Capacidade: menos respostas por hora no mesmo hardware

Se o servidor sustenta uma vazão agregada fixa de tokens por segundo, respostas 10 vezes mais longas significam cerca de 10 vezes menos respostas por hora. Um servidor dimensionado para 200 usuários de chatbot sem raciocínio pode atender uma fração disso com raciocínio ligado em todas as perguntas. O método de dimensionamento por usuário está em [chatbot interno com IA: quantos usuários por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).

## Como controlar o custo do raciocínio?

O raciocínio é configurável. As alavancas principais:

| Alavanca | Como funciona | Onde |
|---|---|---|
| Nível de raciocínio | `Reasoning: low`, `medium` ou `high` no prompt de sistema | gpt-oss |
| Modo thinking / non-thinking | `enable_thinking` ou os comandos `/think` e `/no_think` | Qwen3 |
| Orçamento de raciocínio | `thinking_token_budget` por requisição; ao atingir, o vLLM força o fim do raciocínio | vLLM |
| Limite de saída | `max_tokens` limita a geração total | Qualquer servidor de inferência |
| Separação de raciocínio | `--reasoning-parser` separa o campo `reasoning` do `content` | vLLM |

A Qwen afirma que o desempenho do Qwen3 melhora de forma suave e proporcional ao orçamento de raciocínio, o que permite escolher o ponto de equilíbrio entre qualidade e custo. Na prática, muitas empresas roteiam: perguntas simples vão para modo sem raciocínio ou nível low; análise de contratos, cálculos, código e investigação de incidentes vão para nível high.

Técnicas que aceleram o decode também ajudam mais aqui, porque o decode é a maior parte do trabalho. A [decodificação especulativa](https://blog.tyar.com.br/decodificacao-especulativa-llm-acelerar-inferencia/) é uma delas.

## Exemplo de dimensionamento

Cenário hipotético: 300 colaboradores, chatbot interno, pico de 30 perguntas simultâneas.

1. **Classifique as perguntas.** Suponha que 80% sejam consultas simples (respostas de ~500 tokens, sem raciocínio) e 20% exijam análise (raciocínio com orçamento de 8 mil tokens).
2. **Calcule os tokens por pergunta média.** 0,8 × 500 + 0,2 × 8.500 = 2.100 tokens. Com raciocínio em tudo, a média seria 8.500 tokens, cerca de 4 vezes mais.
3. **Calcule o KV cache.** Some o contexto (prompt + documentos de RAG) ao orçamento de raciocínio para saber a memória por usuário simultâneo.
4. **Teste no hardware candidato.** Rode o benchmark com o mix real e o orçamento escolhido, medindo o tempo total de resposta no pico.

O resultado define se uma GPU com bastante memória resolve ou se é preciso mais GPUs para lote e redundância. Para pilotos e times técnicos, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU profissional permite medir esse mix antes de comprar o servidor de produção.

## Erros comuns

- **Dimensionar só pelo tamanho do modelo.** Os pesos cabem, mas o KV cache das respostas longas esgota a memória com poucos usuários.
- **Deixar o raciocínio ligado em tudo.** O Qwen3 vem com raciocínio ativado por padrão; sem roteamento, perguntas triviais pagam o custo máximo.
- **Medir só tokens por segundo.** O usuário percebe o tempo até a resposta final, que inclui todo o raciocínio.
- **Não limitar a saída.** Sem `max_tokens` ou orçamento de raciocínio, uma pergunta difícil pode gerar dezenas de milhares de tokens e segurar a GPU.
- **Testar com perguntas fáceis.** O consumo de tokens varia muito com a dificuldade; o piloto precisa usar perguntas reais.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations com GPU para IA, com mais de 25 anos de experiência e mais de 3.600 projetos. Partimos do seu uso real (modelos, mix de perguntas, orçamento de raciocínio e usuários simultâneos) para definir GPU, memória e topologia, com marcas homologadas e suporte pós-venda.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [OpenAI – gpt-oss-120b & gpt-oss-20b Model Card (arXiv)](https://arxiv.org/html/2508.10925v1)
- [OpenAI – Introducing gpt-oss](https://openai.com/index/introducing-gpt-oss/)
- [DeepSeek – DeepSeek-R1-0528 (Hugging Face)](https://huggingface.co/deepseek-ai/DeepSeek-R1-0528)
- [Qwen – Qwen3: Think Deeper, Act Faster](https://qwenlm.github.io/blog/qwen3/)
- [Qwen – Thinking budget](https://qwen.readthedocs.io/en/latest/getting_started/thinking_budget.html)
- [vLLM – Reasoning Outputs](https://docs.vllm.ai/en/latest/features/reasoning_outputs/)
- [NVIDIA – How Scaling Laws Drive Smarter, More Powerful AI](https://blogs.nvidia.com/blog/ai-scaling-laws/)
