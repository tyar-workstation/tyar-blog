---
title: "PoC de IA on-premise: como testar antes de comprar o servidor"
slug: "poc-de-ia-on-premise-como-fazer-antes-de-comprar-servidor"
description: "Como fazer uma prova de conceito (PoC) de IA on-premise: escopo, hardware para testar, métricas como TTFT e critérios para decidir a compra do servidor."
date: "2026-12-23"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["prova de conceito", "PoC de IA", "LLM on-premise", "vllm bench serve", "TTFT", "DGX Spark", "dimensionamento de GPU"]
focus_keyword: "PoC de IA on-premise"
link_terms: ["prova de conceito de IA", "PoC de IA on-premise", "piloto de IA antes de comprar servidor"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanto tempo deve durar uma PoC de IA on-premise?"
    a: "O suficiente para rodar o caso de uso com dados e usuários reais e medir as métricas combinadas. O que define o fim não é o calendário, e sim ter respostas para qualidade, latência sob carga, custo e segurança. Sem critérios de sucesso escritos antes, a PoC tende a se arrastar."
  - q: "Preciso comprar o servidor definitivo para fazer a PoC?"
    a: "Não. A PoC pode rodar em uma workstation com GPU de 96 GB, em um DGX Spark (128 GB de memória unificada) ou em GPU alugada. O objetivo é medir o consumo real de memória e a vazão do modelo escolhido para então dimensionar o servidor de produção."
  - q: "Quais métricas medir em uma PoC de LLM?"
    a: "Qualidade das respostas em um conjunto de perguntas reais, tempo até o primeiro token (TTFT), tempo por token de saída (TPOT), vazão em tokens por segundo com a concorrência esperada, uso de VRAM e taxa de respostas aceitas pelos usuários."
  - q: "Por que tantos projetos de IA param depois da PoC?"
    a: "O Gartner previu em 2024 que ao menos 30% dos projetos de IA generativa seriam abandonados após a prova de conceito até o fim de 2025, citando dados de baixa qualidade, controles de risco fracos, custos crescentes e valor de negócio pouco claro."
---

# PoC de IA on-premise: como testar antes de comprar o servidor

Uma PoC de IA on-premise é um teste curto e controlado em que a empresa roda o caso de uso real (chatbot interno, análise de documentos, copiloto) com seus próprios dados, mede qualidade, latência e consumo de GPU, e só então dimensiona e compra o servidor de produção. Ela pode rodar em hardware menor ou alugado; o que não pode faltar são critérios de sucesso definidos antes do início.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Defina antes um caso de uso, um conjunto de perguntas reais e critérios de aprovação mensuráveis (qualidade, TTFT, vazão, custo).
- A PoC não precisa do servidor definitivo: workstation com GPU de 96 GB, DGX Spark ou GPU alugada resolvem a maioria dos testes de inferência.
- Meça com carga simulada (por exemplo, `vllm bench serve`) e não só com um usuário digitando no chat.
- O resultado da PoC deve virar números de dimensionamento: tamanho do modelo, precisão, VRAM por usuário e concorrência de pico.
- Uma PoC bem feita também é a melhor base para o termo de referência e para o teste de aceitação do servidor.

## Por que fazer uma PoC antes de comprar hardware de IA?

Porque o custo de errar o dimensionamento é alto nos dois sentidos: GPU de menos deixa o sistema lento e o projeto desacreditado; GPU de mais imobiliza capital em placas ociosas. Em julho de 2024 o Gartner previu que pelo menos 30% dos projetos de IA generativa seriam abandonados depois da prova de conceito até o fim de 2025, por "dados de baixa qualidade, controles de risco inadequados, custos crescentes ou valor de negócio pouco claro". A mesma análise cita abordagens de implantação com custos entre US$ 5 milhões e US$ 20 milhões.

Nenhum desses motivos é resolvido comprando um servidor maior. Eles aparecem justamente na PoC, quando o modelo encontra os documentos reais da empresa, as permissões de acesso e o volume de usuários. Por isso a PoC tem dois objetivos: validar o valor de negócio e gerar os números que vão dimensionar o hardware.

## Quais são as etapas de uma PoC de IA on-premise?

### 1. Escolha um caso de uso estreito

Um único fluxo, com dono e usuário final identificados: "responder dúvidas do RH a partir das políticas internas" é testável; "IA para a empresa toda" não é. Casos típicos são chatbot interno, busca em documentos com RAG, copiloto de código e extração de dados de contratos.

### 2. Monte o conjunto de avaliação

Reúna de 50 a 200 perguntas reais com as respostas esperadas, escritas por quem conhece o assunto. É esse conjunto que permite comparar modelos, precisões (FP8, INT4) e configurações de RAG de forma objetiva, em vez de impressões soltas.

### 3. Escreva os critérios de aprovação

Antes de ligar a GPU, registre o que precisa acontecer para o projeto seguir. Exemplo:

| Dimensão | Critério de exemplo | Como medir |
|---|---|---|
| Qualidade | ≥ 85% das respostas aprovadas pelos especialistas | Conjunto de avaliação |
| Latência | TTFT p99 abaixo de 2 s com 20 usuários simultâneos | `vllm bench serve` |
| Vazão | Tokens/s suficientes para o pico estimado | Benchmark com `--max-concurrency` |
| Segurança | Nenhum documento retornado fora da permissão do usuário | Testes de acesso no RAG |
| Custo | Custo por usuário/mês abaixo da alternativa em API ou nuvem | Planilha de TCO |

Os valores são ilustrativos: cada empresa define os seus. O importante é que existam por escrito.

### 4. Rode, meça e documente

Execute o caso de uso com usuários piloto e, em paralelo, testes de carga. Registre modelo, precisão, tamanho de contexto, versão do motor de inferência e uso de VRAM em cada rodada.

### 5. Converta os resultados em especificação

O relatório final da PoC deve dizer: qual modelo e precisão passaram nos critérios, quanta memória de GPU o modelo mais o KV cache consumiram na concorrência de pico, e quantas GPUs são necessárias para a produção com folga e redundância.

## Em qual hardware rodar a PoC?

A PoC de inferência raramente exige o servidor final. O que ela exige é memória de GPU suficiente para o modelo candidato na precisão que será usada em produção.

| Opção | Memória | Quando faz sentido |
|---|---|---|
| Workstation com RTX PRO 6000 Blackwell | 96 GB GDDR7, 1.792 GB/s, até 600 W | Testar modelos de até ~70B em FP8 com poucos usuários, RAG e fine-tuning leve; a máquina continua útil depois |
| NVIDIA DGX Spark | 128 GB LPDDR5x unificada, 273 GB/s | Validar modelos grandes (a NVIDIA indica até 200B parâmetros; 405B com dois Spark ligados), com vazão menor por causa da banda de memória |
| GPU alugada na nuvem | Conforme a instância | Testar H200/B200 ou várias GPUs por poucos dias, sem compra; atenção à LGPD e à transferência de dados |
| Servidor de demonstração do fornecedor | Conforme a configuração | Validar a configuração exata que será comprada |

Uma conta rápida ajuda a escolher: o peso do modelo ocupa aproximadamente parâmetros × bytes por parâmetro. Um modelo de 70B ocupa cerca de 140 GB em FP16, 70 GB em FP8 e 35 GB em 4 bits, antes do KV cache. Ou seja, um 70B em FP8 cabe em uma GPU de 96 GB, mas sobra pouca memória para contexto longo e muitos usuários simultâneos. É exatamente esse tipo de limite que a PoC precisa revelar. Avaliamos o perfil do DGX Spark em detalhes no artigo sobre [se o DGX Spark vale a pena para empresas](https://blog.tyar.com.br/nvidia-dgx-spark-vale-a-pena-para-empresas/), e a decisão de alugar ou comprar está em [alugar GPU no Brasil ou comprar servidor](https://blog.tyar.com.br/alugar-gpu-no-brasil-em-reais-ou-comprar-servidor/).

Se a PoC vai rodar localmente, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 96 GB costuma ser o ponto de partida mais versátil: serve à PoC, depois a desenvolvimento, fine-tuning e testes de novos modelos.

## Como medir desempenho na PoC sem se enganar?

O erro mais frequente é avaliar velocidade com uma pessoa digitando no chat. Com um usuário, quase qualquer GPU parece rápida. O que importa é o comportamento com a concorrência de pico.

O vLLM traz o comando `vllm bench serve`, que simula carga contra o servidor de inferência e reporta:

- **TTFT** (time to first token): tempo entre o envio da requisição e o primeiro token recebido;
- **TPOT** (time per output token) e **ITL** (inter-token latency): ritmo de geração depois do primeiro token;
- **vazão** em requisições por segundo e em tokens de saída por segundo.

Parâmetros como `--max-concurrency` (limita requisições simultâneas) e `--request-rate` (taxa de chegada) permitem reproduzir o pico esperado, e `--dataset-name custom` aceita um arquivo com os prompts reais da empresa. Olhe para o p99, não só para a média: é o usuário mais lento que liga para o suporte. A metodologia completa está no nosso guia de [benchmark de LLM: como medir TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/).

## Exemplo prático de dimensionamento a partir da PoC

Cenário: assistente interno com RAG para 300 funcionários, rodando um modelo de cerca de 30B parâmetros em FP8.

1. **Na PoC (1 GPU de 96 GB):** o time mede que o modelo ocupa cerca de 30 GB de pesos e que, com o contexto médio do RAG, a GPU sustenta N usuários simultâneos dentro do critério de TTFT p99.
2. **Estimativa de pico:** pelo histórico de uso do piloto, a empresa calcula quantos desses 300 funcionários fazem perguntas ao mesmo tempo no horário de pico.
3. **Produção:** número de GPUs = pico simultâneo ÷ N, arredondado para cima, mais uma GPU (ou um segundo servidor) se o serviço precisar continuar funcionando durante manutenção.

O valor de N só sai da medição; ele varia com modelo, precisão, tamanho do contexto e motor de inferência. Por isso não existe tabela pronta que substitua a PoC.

## Erros comuns em PoC de IA

- **Testar com dados de exemplo.** Os problemas de qualidade aparecem nos PDFs escaneados, planilhas e permissões reais.
- **Trocar o modelo de produção depois da PoC.** Se a PoC aprovou um modelo de 8B e a produção vai usar um de 70B, os números de hardware não valem mais.
- **Medir em FP16 e implantar em INT4 (ou o contrário).** Qualidade e memória mudam com a precisão; teste a precisão que vai para produção.
- **Ignorar a concorrência.** Benchmark com um usuário não dimensiona nada.
- **Não definir quem aprova.** Sem dono do negócio e critérios escritos, a PoC vira um piloto eterno.
- **Deixar segurança para depois.** Controle de acesso no RAG, logs e isolamento de rede precisam ser testados na PoC, não descobertos na auditoria.

## Da PoC à compra: o que levar para o fornecedor

Ao fim da PoC, a empresa deve ter em mãos: modelo e precisão aprovados, contexto médio e máximo, concorrência de pico, VRAM medida, métricas de TTFT e vazão obtidas e requisitos de disponibilidade. Com isso o pedido de cotação fica objetivo, e o mesmo conjunto de testes serve para conferir a entrega. Veja como transformar esses dados em especificação no artigo sobre [termo de referência para servidor de IA](https://blog.tyar.com.br/termo-de-referencia-servidor-de-ia-como-especificar/) e como validar a máquina recebida no [teste de aceitação com burn-in de GPU](https://blog.tyar.com.br/teste-de-aceitacao-servidor-de-ia-burn-in-gpu/).

## Como a Tyar pode ajudar

A Tyar acompanha o projeto desde o primeiro contato: ajuda a definir o caso de uso e as métricas da PoC, configura a workstation ou o servidor de teste e, com os números medidos, dimensiona o hardware de produção. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas e suporte pós-venda. Conheça as soluções de [servidores e infraestrutura para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e as [workstations para IA e desenvolvimento](https://tyar.com.br/produtos/workstations).

---

**Fontes:**

- [Gartner: 30% of Generative AI Projects Will Be Abandoned After Proof of Concept By End of 2025](https://www.gartner.com/en/newsroom/press-releases/2024-07-29-gartner-predicts-30-percent-of-generative-ai-projects-will-be-abandoned-after-proof-of-concept-by-end-of-2025)
- [vLLM: Benchmark CLI (vllm bench serve)](https://docs.vllm.ai/en/stable/benchmarking/cli/)
- [NVIDIA DGX Spark: Hardware Overview](https://docs.nvidia.com/dgx/dgx-spark/hardware.html)
- [NVIDIA RTX PRO 6000 Blackwell Workstation Edition](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/)
