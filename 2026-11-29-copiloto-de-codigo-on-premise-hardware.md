---
title: "Copiloto de código on-premise: hardware para rodar na empresa"
slug: "copiloto-de-codigo-on-premise-hardware"
description: "Como dimensionar GPU e servidor para um copiloto de código on-premise: modelos de autocomplete e chat, VRAM, quantização e exemplos por tamanho de time."
date: "2026-11-29"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["copiloto de código", "assistente de código self-hosted", "Qwen3-Coder", "Tabby", "Continue", "vLLM", "autocomplete com IA"]
focus_keyword: "copiloto de código on-premise"
link_terms: ["copiloto de código on-premise", "assistente de código self-hosted", "autocomplete de código com IA"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Dá para ter um copiloto de código sem enviar o código para a nuvem?"
    a: "Sim. Ferramentas abertas como Tabby e Continue se conectam a modelos executados em servidores da própria empresa. O Tabby se descreve como alternativa on-premises e open source ao GitHub Copilot, sem necessidade de banco de dados ou serviço em nuvem."
  - q: "Qual GPU é necessária para autocomplete de código local?"
    a: "Para modelos de autocomplete de 1B a 3B parâmetros, o registro de modelos do Tabby indica pelo menos GPUs NVIDIA T4, séries 10 ou 20, ou Apple Silicon. Para modelos de 7B a 13B, recomenda V100, A100 ou GPUs das séries 30 e 40."
  - q: "Quanta memória de GPU um modelo como o Qwen3-Coder-30B-A3B ocupa?"
    a: "O modelo tem 30,5 bilhões de parâmetros. Só os pesos ocupam cerca de 61 GB em BF16 e cerca de 30,5 GB na versão FP8 oficial, antes do KV cache dos usuários simultâneos. Por isso GPUs de 48 a 96 GB são o ponto de partida para servi-lo a um time."
  - q: "Preciso de um modelo para autocomplete e outro para chat?"
    a: "Normalmente sim. O autocomplete exige resposta em milissegundos e usa modelos pequenos, como Qwen2.5-Coder de 1,5B ou 7B recomendados pela Continue. Chat e agentes de código pedem modelos maiores, com contexto longo e chamada de ferramentas."
---

# Copiloto de código on-premise: hardware para rodar na empresa

Um copiloto de código on-premise roda em GPUs da própria empresa e atende os desenvolvedores pela IDE, sem enviar código-fonte para serviços externos. O dimensionamento separa duas cargas: o autocomplete, que pede um modelo pequeno com latência muito baixa, e o chat ou agente de código, que pede um modelo maior com contexto longo. Para um time de dezenas de desenvolvedores, um servidor com uma ou duas GPUs de 48 a 96 GB costuma cobrir as duas funções.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Ferramentas abertas como Tabby e Continue ligam a IDE a modelos servidos na infraestrutura da empresa.
- Autocomplete e chat são cargas diferentes: modelo pequeno e rápido para completar linhas; modelo maior para explicar, refatorar e agir no repositório.
- O Qwen3-Coder-30B-A3B tem 30,5B de parâmetros, mas só 3,3B ativos por token, o que o torna rápido para o tamanho que ocupa na memória.
- A VRAM precisa caber os pesos dos modelos e o KV cache de todos os usuários simultâneos com contexto longo.
- Quantização FP8 ou INT4 reduz pela metade ou mais a memória dos pesos e amplia o número de usuários por GPU.

## Por que levar o copiloto de código para dentro de casa?

Código-fonte é um dos ativos mais sensíveis de uma empresa: contém regras de negócio, credenciais esquecidas em commits e integrações com sistemas internos. Rodar o assistente localmente resolve três problemas de uma vez:

- **Confidencialidade:** o código e os prompts não saem da rede. O tema de dados sensíveis está em [LLM on-premise e LGPD](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).
- **Custo previsível:** o investimento é em hardware, sem cobrança por usuário ou por token. A comparação de custos está em [GPU na nuvem ou servidor próprio para IA](https://blog.tyar.com.br/gpu-na-nuvem-ou-servidor-proprio-para-ia-tco/).
- **Controle do modelo:** a empresa escolhe o modelo, a versão e quando atualizar, e pode indexar repositórios internos para dar contexto às respostas.

## Quais ferramentas e modelos são usados?

A arquitetura típica tem três peças: a extensão da IDE, um servidor de inferência e os modelos.

| Peça | Exemplos | Papel |
|---|---|---|
| Extensão / plataforma | Tabby, Continue, Cline | Envia o contexto do editor e mostra sugestões |
| Servidor de inferência | vLLM, SGLang, Ollama, llama.cpp | Carrega o modelo na GPU e atende várias requisições |
| Modelo de autocomplete | Qwen2.5-Coder 1.5B ou 7B, StarCoder2, DeepSeek-Coder | Completa linhas e blocos em tempo real |
| Modelo de chat / agente | Qwen3-Coder-30B-A3B, Qwen2.5-Coder-32B-Instruct, Codestral-22B | Explica, refatora, gera testes, executa tarefas |

O Tabby se apresenta como alternativa open source e on-premises ao GitHub Copilot, "autocontido, sem necessidade de DBMS ou serviço em nuvem", com interface OpenAPI e suporte a GPUs de consumo. A documentação da Continue recomenda o Qwen2.5-Coder de 1,5B ou de 7B como melhores modelos abertos para autocomplete.

Para o servidor de inferência, a escolha entre vLLM (foco em muitos usuários simultâneos) e Ollama (foco em simplicidade) está detalhada em [vLLM ou Ollama: qual usar para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

## Quanta GPU o autocomplete precisa?

O autocomplete dispara a cada pausa na digitação. Se a sugestão demora, o desenvolvedor já escreveu a linha. Por isso se usam modelos pequenos, que respondem rápido mesmo com muitos usuários. O registro de modelos do Tabby traz a orientação:

| Tamanho do modelo de autocomplete | GPU indicada pelo Tabby |
|---|---|
| 1B a 3B parâmetros | NVIDIA T4, séries 10 ou 20, ou Apple Silicon (M1) |
| 7B a 13B parâmetros | NVIDIA V100, A100, séries 30 ou 40 |

Em servidor compartilhado, o modelo de autocomplete ocupa pouco: um modelo de 1,5B em BF16 tem cerca de 3 GB de pesos (2 bytes por parâmetro). O que limita é a vazão, porque cada desenvolvedor gera dezenas de requisições curtas por hora.

## E o modelo de chat e agente?

Aqui a memória pesa mais. Usando o Qwen3-Coder-30B-A3B como referência, segundo o cartão oficial do modelo:

- 30,5B de parâmetros totais, 3,3B ativos por token (arquitetura MoE com 128 especialistas, 8 ativos);
- contexto nativo de 262.144 tokens, extensível a 1M com YaRN;
- licença Apache 2.0, suporte a vLLM e SGLang e otimizado para chamada de ferramentas, o que permite uso em agentes como Cline e Qwen Code.

A conta de memória dos pesos:

| Precisão | Memória aproximada dos pesos (30,5B) |
|---|---|
| BF16 (2 bytes) | ~61 GB |
| FP8 (1 byte), versão oficial do Qwen | ~30,5 GB |
| INT4 (0,5 byte) | ~15 GB + sobrecarga da quantização |

Sobre isso entra o KV cache. Agentes de código enviam arquivos inteiros, diffs e saídas de terminal; sessões de dezenas de milhares de tokens são comuns. O próprio cartão do modelo sugere reduzir o contexto para 32.768 tokens se houver falta de memória. Ou seja: a janela de 256K existe, mas servir vários usuários com contexto longo exige VRAM de sobra. Os efeitos de FP8 e INT4 na qualidade e na memória estão em [quantização de LLM: FP8, INT4 e memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/), e o método geral de cálculo em [como dimensionar GPU em um servidor para IA on-premise](https://blog.tyar.com.br/servidor-para-ia-on-premise-como-dimensionar-gpu/).

Como só 3,3B de parâmetros são ativados por token, um modelo MoE desse tipo gera texto mais rápido que um modelo denso de 30B na mesma GPU, desde que todos os pesos caibam na memória.

## Como dimensionar por tamanho de time?

Pontos de partida para validar com piloto e métricas reais de uso:

| Time | Configuração inicial | Observação |
|---|---|---|
| Até 10 desenvolvedores | 1 workstation ou servidor com 1 GPU de 48 a 96 GB; autocomplete de 1,5B a 7B + chat 30B em FP8 ou INT4 | Os dois modelos cabem na mesma GPU; bom para piloto |
| 10 a 50 desenvolvedores | Servidor com 2 GPUs de 96 GB (ex.: RTX PRO 6000 Blackwell Server Edition); uma para autocomplete, outra para chat/agente com vLLM | Separar as cargas evita que agentes longos atrasem o autocomplete |
| 50 a 200 desenvolvedores | Servidor com 4 a 8 GPUs; réplicas de autocomplete + modelo de chat maior com contexto longo | Exige balanceamento, cotas por time e monitoramento |

Para o piloto com um time pequeno, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 96 GB permite medir latência e uso real antes de investir em servidor. A escolha da família de GPU está em [RTX PRO 6000 Blackwell ou H200](https://blog.tyar.com.br/rtx-pro-6000-blackwell-ou-h200-qual-gpu-para-ia/).

Depois da implantação, acompanhe uso de VRAM, fila de requisições e latência do primeiro token. O [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/) mostra quando é hora de adicionar GPU ou réplica.

## Erros comuns

- **Usar o mesmo modelo grande para autocomplete e chat.** O autocomplete fica lento e a experiência piora, mesmo com GPU potente.
- **Dimensionar só pelos pesos.** O KV cache de vários agentes com contexto longo pode ocupar mais memória que o próprio modelo.
- **Ignorar a concorrência real.** Nem todos digitam ao mesmo tempo, mas picos (início do expediente, sprints) existem; meça antes de cortar GPU.
- **Rodar em servidor de inferência sem batching.** Para times maiores, servidores como vLLM e SGLang atendem muito mais usuários por GPU do que execuções simples por requisição.
- **Esquecer a governança.** Defina quais repositórios são indexados, quem acessa e por quanto tempo os logs de prompts ficam guardados.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, de workstations para pilotos a servidores com várias GPUs para times inteiros de desenvolvimento. Com mais de 25 anos de experiência e mais de 3.600 projetos, partimos do tamanho do time, dos modelos escolhidos e das exigências de segurança para dimensionar GPU, memória, storage e rede, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA e virtualização](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Hugging Face – Qwen3-Coder-30B-A3B-Instruct](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct)
- [Hugging Face – Qwen3-Coder-30B-A3B-Instruct-FP8](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct-FP8)
- [Continue – Autocomplete model setup](https://docs.continue.dev/ide-extensions/autocomplete/model-setup)
- [TabbyML – Tabby (GitHub)](https://github.com/TabbyML/Tabby)
- [TabbyML – Registry de modelos](https://www.github.com/TabbyML/registry-tabby)
