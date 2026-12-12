---
title: "LLM próprio ou API: quando o custo por token compensa"
slug: "llm-proprio-ou-api-custo-por-milhao-de-tokens"
description: "LLM próprio ou API? Calcule o custo por milhão de tokens on-premise, o volume mensal de ponto de equilíbrio e por que a taxa de uso da GPU decide a conta."
date: "2026-12-12"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["custo por token", "LLM on-premise", "API de LLM", "ponto de equilíbrio", "taxa de uso da GPU", "gpt-oss-120b", "TCO de IA"]
focus_keyword: "LLM próprio ou API"
link_terms: ["custo por milhão de tokens", "LLM próprio ou API", "custo por token on-premise"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Rodar um LLM próprio é mais barato que pagar uma API?"
    a: "Só quando a GPU fica ocupada boa parte do tempo. O custo do servidor é fixo; o da API é por token. Abaixo de certo volume mensal a API sai mais barata. Num estudo com pesquisadores da Carnegie Mellon (arXiv, 2025), modelos pequenos em uma RTX 5090 empataram com APIs comerciais em até 3 meses, médios em 2,3 a 34 meses e grandes em 4,3 a 69,3 meses."
  - q: "Como calcular o custo por milhão de tokens de um servidor próprio?"
    a: "Divida o custo mensal total do servidor (depreciação, energia, refrigeração, suporte e operação) pelos tokens processados no mês, em milhões. Os tokens do mês são a vazão medida da GPU × segundos de uso efetivo. A taxa de uso pesa tanto quanto o preço do hardware."
  - q: "Qual volume de tokens justifica um servidor de IA?"
    a: "O estudo de Pan et al. (arXiv, 2025) aponta viabilidade principalmente a partir de 50 milhões de tokens por mês. Na prática, o número depende do modelo, do preço da API comparada e de quantas horas por dia a GPU realmente trabalha; calcule com o seu volume real."
  - q: "Uso só em horário comercial atrapalha a conta?"
    a: "Sim. Segundo a OpenRouter, tráfego concentrado em 40 das 168 horas da semana deixa a GPU ocupada no máximo cerca de 24% do tempo, o que multiplica o custo por token. Cargas em lote rodando 24/7 chegam perto de 70% e melhoram muito o resultado."
---

# LLM próprio ou API: quando o custo por token compensa

Rodar um LLM próprio sai mais barato que pagar uma API quando a empresa tem volume de tokens constante o bastante para manter a GPU ocupada boa parte do tempo. O servidor é um custo fixo e a API é cobrada por token; por isso a decisão depende menos do preço do hardware e mais da taxa de uso real. Com volume baixo ou concentrado em poucas horas, a API costuma vencer; com volume alto e contínuo, ou com exigências de dados que impedem a nuvem, o servidor próprio passa a compensar.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- A conta é: custo mensal do servidor ÷ tokens processados no mês = custo por milhão de tokens on-premise. Compare com o preço por milhão de tokens da API.
- A taxa de uso domina o resultado: a mesma GPU ocupada 24% do tempo custa cerca de 4 vezes mais por token do que ocupada 100%.
- Em estudo com pesquisadores da Carnegie Mellon (arXiv, 2025), modelos pequenos empataram com APIs comerciais em até 3 meses; modelos grandes levaram de 4,3 a 69,3 meses.
- A vazão por GPU varia em mais de 10 vezes conforme concorrência e latência exigida; meça com o seu modelo antes de calcular.
- Privacidade, LGPD e previsibilidade de custo podem decidir mesmo quando a conta financeira empata.

## Como comparar o custo de um LLM próprio com o de uma API?

A comparação justa coloca as duas opções na mesma unidade: dólares (ou reais) por milhão de tokens.

**Na API**, o preço é tabelado, normalmente separado em tokens de entrada e de saída. O custo mensal é: (tokens de entrada × preço de entrada) + (tokens de saída × preço de saída). Em RAG e em agentes, a entrada costuma ser muito maior que a saída, então os dois preços pesam.

**No servidor próprio**, o custo é fixo por mês e o número de tokens depende de quanto a GPU trabalha:

- **Custo mensal** = depreciação do hardware + energia + refrigeração + suporte/garantia + horas de equipe para operar.
- **Tokens no mês** = vazão da GPU (tokens/s) × 3.600 × horas de uso efetivo no mês.
- **Custo por milhão de tokens** = custo mensal ÷ (tokens no mês ÷ 1.000.000).

Se o custo por milhão do servidor ficar abaixo do preço da API no seu volume real, o servidor compensa. A OpenRouter resume a mesma ideia como uma carga de equilíbrio: custo da GPU por hora dividido pelo que a API cobraria pelos tokens que uma GPU totalmente carregada produz em uma hora. Abaixo dessa carga, a API é mais barata.

A metodologia mais completa de custo total, com depreciação e comparação com GPU alugada por hora, está em [GPU na nuvem ou servidor próprio para IA: como calcular o TCO](https://blog.tyar.com.br/gpu-na-nuvem-ou-servidor-proprio-para-ia-tco/).

## Por que a taxa de uso da GPU decide a conta?

Porque o custo do servidor não diminui quando ele fica ocioso. Veja o efeito com dados públicos do InferenceX (SemiAnalysis) para o gpt-oss-120b em uma H100 com vLLM, carga de chat de 8 mil tokens de entrada e mil de saída:

| Velocidade por usuário | Vazão por GPU | Custo por 1M tokens (GPU a US$ 2,00/h, 100% de uso) |
|---|---|---|
| 50 tokens/s | 8.973 tokens/s | US$ 0,062 |
| 100 tokens/s | 5.863 tokens/s | cerca de US$ 0,095* |
| 200 tokens/s | 2.558 tokens/s | cerca de US$ 0,22* |

*Valores com asterisco calculados por nós a partir da vazão publicada e do mesmo custo por hora (US$ 2,00 ÷ tokens por hora).

Esses números pressupõem a GPU trabalhando sem parar. Se a mesma GPU passa 76% do tempo ociosa, o custo por token sobe na mesma proporção: os US$ 0,062 viram cerca de US$ 0,26 por milhão a 24% de uso. A OpenRouter mostra por que esse cenário é comum: tráfego só em horário comercial (40 das 168 horas da semana) mantém a GPU ocupada no máximo cerca de 24% do tempo, enquanto um pipeline em lote rodando 24/7 chega a cerca de 70%.

A tabela também mostra outro ponto: exigir respostas mais rápidas por usuário reduz a vazão total. Por isso o número de usuários simultâneos e a meta de latência precisam entrar no cálculo, como detalhado em [quantos usuários um chatbot interno atende por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).

## Em quanto tempo um servidor próprio se paga?

O estudo "A Cost-Benefit Analysis of On-Premise Large Language Model Deployment", com pesquisadores da Carnegie Mellon (arXiv, versão de novembro de 2025), comparou o custo de comprar GPUs e pagar energia (US$ 0,15/kWh, 8 horas por dia, 20 dias por mês) com o preço de APIs comerciais de 2025 para o mesmo volume de tokens:

| Porte do modelo | Exemplo de configuração | Tokens/mês estimados | Ponto de equilíbrio |
|---|---|---|---|
| Pequeno (≈30B) | Qwen3-30B em 1× RTX 5090 | 114 milhões | 0,3 a 2,5 meses |
| Médio | gpt-oss-120B em 2× A100 80 GB | 139 milhões | 3,9 a 30,9 meses |
| Médio | Llama 3.3 70B em 1× A100 80 GB | 120 milhões | 2,3 a 17,8 meses |
| Grande | Qwen3-235B em 4× A100 80 GB | 253 milhões | 4,3 a 34 meses |
| Grande | Kimi-K2 em 16× A100 80 GB | 507 milhões | 8,7 a 69,3 meses |

A faixa de cada linha vai da API mais cara à mais barata comparada. Os autores concluem que o on-premise é viável principalmente a partir de 50 milhões de tokens por mês e que, em grandes empresas, fatores como autonomia e conformidade costumam pesar mais que o custo puro.

Dois cuidados ao usar esse estudo: ele não inclui depreciação, refrigeração, manutenção nem equipe (o que alonga o retorno) e assume vazões modestas por GPU (o que encurta o retorno, se a sua carga tiver alta concorrência). Use-o como ordem de grandeza, não como orçamento.

## Exemplo prático de dimensionamento

Uma empresa quer rodar um modelo da classe gpt-oss-120b para atendimento interno e análise de documentos.

1. **Volume:** levante tokens de entrada e saída por mês nos logs do piloto (ou na fatura da API atual).
2. **Vazão:** faça um [benchmark do LLM com TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/) com prompts reais e a meta de latência definida.
3. **Capacidade mensal:** uma GPU a 5.863 tokens/s, usada 160 horas no mês, processa 5.863 × 3.600 × 160 ≈ 3,4 bilhões de tokens. Se o volume real for de 300 milhões, a GPU fica ocupada menos de 10% do tempo.
4. **Decisão:** com uso tão baixo, ou se reduz o hardware (GPU menor, modelo quantizado), ou se aumenta o uso (mais aplicações, cargas em lote à noite), ou a API vence a conta.

Ao configurar o hardware, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) pode ser o primeiro passo para pilotos com modelos pequenos e médios, antes de investir em servidor com várias GPUs.

## Quando o servidor próprio compensa mesmo sem vencer no preço?

- **Dados sensíveis e LGPD:** contratos, prontuários e dados de clientes sem transferência internacional. Veja [LLM on-premise e LGPD](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).
- **Custo previsível:** agentes e RAG multiplicam tokens de entrada; na API, a fatura cresce junto. No servidor, o custo é fixo.
- **Cotação em reais:** o servidor elimina a exposição mensal ao câmbio. Opções nacionais estão em [alugar GPU no Brasil em reais ou comprar servidor](https://blog.tyar.com.br/alugar-gpu-no-brasil-em-reais-ou-comprar-servidor/).
- **Controle do modelo:** versão fixa, fine-tuning próprio e nenhuma descontinuação imposta pelo fornecedor.

A OpenRouter recomenda um modelo híbrido que muitas empresas adotam: servidor próprio para a carga base constante e API para picos.

## Erros comuns

- **Comparar com o preço de pico da vazão.** Benchmarks a 100% de uso não refletem um time que usa a IA das 9h às 18h.
- **Ignorar os tokens de entrada.** Em RAG e agentes, eles são a maior parte do volume e mudam a conta da API.
- **Esquecer equipe e energia.** Operar, atualizar e monitorar o servidor tem custo, assim como a refrigeração.
- **Superdimensionar.** Comprar 8 GPUs para um volume que cabe em uma deixa o custo por token alto por anos.
- **Usar preços de API desatualizados.** Os preços mudam com frequência; refaça a conta com a tabela vigente no dia da decisão.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU e workstations para IA, partindo do volume real de tokens, do modelo e da meta de latência da empresa. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 4.000 consultorias, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Pan et al. – A Cost-Benefit Analysis of On-Premise Large Language Model Deployment (arXiv 2509.18101v3)](https://arxiv.org/html/2509.18101v3)
- [OpenRouter – Self-Hosted LLM vs API: When Does Self-Hosting Pay Off](https://openrouter.ai/blog/insights/self-hosted-llm-vs-api/)
- [InferenceX – Running gpt-oss-120b on H100](https://inferencex.semianalysis.com/run/gptoss-120b-on-h100)
