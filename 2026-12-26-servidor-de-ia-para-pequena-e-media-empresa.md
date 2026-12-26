---
title: "Servidor de IA para pequena e média empresa: o que comprar"
slug: "servidor-de-ia-para-pequena-e-media-empresa"
description: "Qual hardware de IA uma PME precisa: três degraus de configuração (16 GB, 96 GB e 2 a 4 GPUs), modelos abertos que cabem em cada um e erros comuns."
date: "2026-12-26"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["IA para PME", "servidor de IA", "gpt-oss", "RTX PRO 6000 Max-Q", "RTX PRO 4500", "DGX Spark", "LLM on-premise"]
focus_keyword: "servidor de ia para pequena empresa"
link_terms: ["servidor de IA para pequena empresa", "IA para PME", "IA on-premise para PME"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Uma pequena empresa precisa de um servidor com várias GPUs para usar IA?"
    a: "Na maioria dos casos, não. Modelos abertos como o gpt-oss-20b rodam em 16 GB de memória, e o gpt-oss-120b cabe em uma única GPU de 80 GB ou mais. Uma ou duas GPUs atendem o uso interno típico de uma PME."
  - q: "Qual a GPU mais indicada para começar com IA na empresa?"
    a: "Depende do modelo. Para modelos até cerca de 20 bilhões de parâmetros, uma GPU de 32 GB como a RTX PRO 4500 Blackwell (200 W) já sobra. Para modelos maiores, a RTX PRO 6000 Blackwell Max-Q oferece 96 GB em 300 W."
  - q: "O DGX Spark serve como servidor de IA para uma PME?"
    a: "Serve como estação de desenvolvimento e prova de conceito: tem 128 GB de memória unificada e roda modelos de até 200 bilhões de parâmetros, mas a banda de memória de 273 GB/s limita a velocidade quando muitos usuários acessam ao mesmo tempo."
  - q: "Preciso de data center para ter um servidor de IA?"
    a: "Não necessariamente. Configurações com uma a duas GPUs de 200 a 300 W cada podem ficar em servidor torre num rack de escritório com nobreak e ar-condicionado, desde que a potência e o calor sejam calculados antes da compra."
---

# Servidor de IA para pequena e média empresa: o que comprar

Um servidor de IA para pequena empresa geralmente não precisa de 8 GPUs nem de data center: para o uso interno típico (chatbot com documentos, resumos, apoio a atendimento e a programação), uma ou duas GPUs com 32 a 96 GB de memória rodam modelos abertos de qualidade, como o gpt-oss-20b (16 GB) e o gpt-oss-120b (uma GPU de 80 GB ou mais). O ponto de partida certo é o modelo que você quer rodar e quantas pessoas vão usá-lo ao mesmo tempo, não a GPU mais cara do catálogo.

Se você está começando pelo tema, o [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/) dá a visão geral; aqui o foco é o recorte de quem tem orçamento e equipe de TI enxutos.

## Resumo rápido

- O tamanho do modelo define a memória de GPU: o gpt-oss-20b roda em 16 GB e o gpt-oss-120b cabe em uma GPU de 80 GB, segundo a OpenAI.
- Três degraus cobrem a maioria das PMEs: GPU de 32 GB, GPU de 96 GB ou servidor com 2 a 4 GPUs de 96 GB.
- RTX PRO 4500 Blackwell (32 GB, 200 W) e RTX PRO 6000 Blackwell Max-Q (96 GB, 300 W) cabem em servidores torre e racks de escritório.
- O DGX Spark (128 GB, 240 W) é ótimo para prova de conceito, mas não substitui um servidor para muitos usuários simultâneos.
- Comece com uma prova de conceito medindo uso real antes de definir a configuração final.

## A PME já usa IA ou ainda está começando?

Na indústria brasileira, a adoção acelerou rápido. Pela PINTEC Semestral do IBGE, a parcela de empresas industriais (com 100 ou mais pessoas ocupadas) que usam inteligência artificial passou de 16,9% em 2022 para 41,9% em 2024. Na mesma pesquisa, entre as empresas que adotaram tecnologias digitais avançadas, o principal obstáculo citado foi o alto custo das soluções (78,6%); entre as que não adotaram nenhuma, a falta de pessoal qualificado subiu de 46,4% para 60,6%.

Esses dois obstáculos, custo e equipe, são exatamente o que muda o projeto de IA de uma empresa menor: a configuração tem de ser enxuta, fácil de operar e dimensionada para o uso real, sem capacidade ociosa.

## Por onde começar o dimensionamento?

Três perguntas resolvem a maior parte do projeto:

1. **Qual modelo?** Modelos abertos como o gpt-oss (licença Apache 2.0) existem em dois tamanhos: o gpt-oss-20b tem 21 bilhões de parâmetros (3,6 bilhões ativos) e o gpt-oss-120b tem 117 bilhões (5,1 bilhões ativos). Por serem do tipo MoE e virem quantizados em MXFP4, ocupam bem menos memória do que o número de parâmetros sugere.
2. **Quantas pessoas ao mesmo tempo?** Usuários cadastrados não são usuários simultâneos. Uma empresa com 80 funcionários raramente tem mais que uma fração deles gerando texto no mesmo segundo. O artigo sobre [quantos usuários um chatbot interno atende por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/) mostra como fazer essa conta.
3. **Qual contexto?** Analisar contratos longos ou bases de documentos (RAG) consome memória extra com o cache de contexto, além dos pesos do modelo.

## Os três degraus de configuração para PME

| Degrau | Exemplo de GPU | Memória | Potência da GPU | Modelos que cabem | Uso típico |
|---|---|---|---|---|---|
| 1. Entrada | 1× RTX PRO 4500 Blackwell | 32 GB GDDR7, 896 GB/s | 200 W | gpt-oss-20b e modelos de até ~20 B | Chatbot interno de um time, resumos, transcrição, testes |
| 2. Intermediário | 1× RTX PRO 6000 Blackwell Max-Q | 96 GB GDDR7, 1.792 GB/s | 300 W | gpt-oss-120b com folga para contexto | Assistente para a empresa toda, RAG sobre documentos |
| 3. Crescimento | 2 a 4× RTX PRO 6000 Max-Q | 192 a 384 GB | 600 a 1.200 W (só GPUs) | Vários modelos em paralelo, modelos maiores | Vários departamentos, modelo de chat + embeddings + visão |

Os números de memória, banda e potência são da NVIDIA; a NVIDIA informa que a RTX PRO 6000 Max-Q suporta até quatro GPUs por sistema, somando 384 GB.

### Degrau 1: uma GPU de 32 GB

É o ponto de entrada sensato para validar casos de uso. O gpt-oss-20b, segundo a OpenAI, roda em 16 GB de memória, então uma GPU de 32 GB comporta o modelo e ainda sobra espaço para contexto e para um modelo pequeno de embeddings. Com 200 W, o servidor torre fica confortável num ambiente de escritório climatizado.

### Degrau 2: uma GPU de 96 GB

É o degrau que costuma atender uma PME inteira. O gpt-oss-120b cabe em uma única GPU de 80 GB; com 96 GB, sobra memória para conversas mais longas e mais usuários simultâneos. A banda de 1.792 GB/s pesa diretamente na velocidade de geração de texto. Para comparar este degrau com pagar por API, vale ler [LLM próprio ou API: custo por milhão de tokens](https://blog.tyar.com.br/llm-proprio-ou-api-custo-por-milhao-de-tokens/).

### Degrau 3: duas a quatro GPUs

Faz sentido quando a empresa passa a rodar mais de um serviço ao mesmo tempo (chat, busca em documentos, visão computacional) ou quer separar ambientes de produção e testes. Aqui, fonte de alimentação, ventilação e nobreak precisam ser projetados junto com o servidor, não depois.

Em todos os degraus, CPU, RAM, SSD NVMe e fonte precisam estar equilibrados com a GPU. É nesse ponto que uma [workstation ou servidor de IA sob medida](https://workstations.tyar.com.br/) evita gargalos e gasto com componentes que não serão usados.

## E o DGX Spark, serve para PME?

O DGX Spark tem 128 GB de memória unificada LPDDR5x, consumo de 240 W e, segundo a NVIDIA, roda modelos de até 200 bilhões de parâmetros (405 bilhões com dois Sparks interligados). É compacto e silencioso, ótimo para desenvolvedores e provas de conceito.

O limite está na banda de memória: 273 GB/s, contra 1.792 GB/s da RTX PRO 6000 Max-Q. Como a geração de texto depende muito dessa banda, o Spark entrega menos tokens por segundo e atende menos pessoas ao mesmo tempo. Detalhamos isso em [NVIDIA DGX Spark vale a pena para empresas?](https://blog.tyar.com.br/nvidia-dgx-spark-vale-a-pena-para-empresas/).

## Exemplo prático: escritório com 60 pessoas

Uma empresa de serviços com 60 funcionários quer um assistente interno que responda com base em manuais, contratos e políticas, sem enviar dados para fora.

- **Modelo:** gpt-oss-120b para respostas de maior qualidade, mais um modelo de embeddings para a busca nos documentos.
- **Uso simultâneo esperado:** poucas requisições ao mesmo tempo nos horários de pico.
- **Configuração sugerida:** degrau 2, servidor torre com 1× RTX PRO 6000 Max-Q (96 GB), RAM de sistema dimensionada para carregar os modelos, SSD NVMe para modelos e índice vetorial, nobreak dimensionado para o consumo total.
- **Software:** um servidor de inferência como vLLM ou Ollama, com interface web interna. O passo a passo de software está em [ChatGPT corporativo on-premise: como montar uma IA privada](https://blog.tyar.com.br/chatgpt-corporativo-on-premise-como-montar-ia-privada/).
- **Crescimento:** o chassi já escolhido com espaço e fonte para uma segunda GPU, caso o uso dobre.

## Erros comuns de PMEs ao comprar hardware de IA

- **Comprar pela GPU mais famosa.** GPUs como H200 e B200 são voltadas a servidores de data center, com exigências de energia e refrigeração correspondentes. Para uso interno de uma PME, normalmente são capacidade e custo além do necessário.
- **Usar placa de jogos em produção.** Funciona para testes, mas GPUs profissionais trazem memória com ECC, drivers e garantia pensados para uso contínuo.
- **Esquecer energia e calor.** Mesmo 300 W por GPU somados a CPU e discos exigem tomada, nobreak e ar-condicionado adequados.
- **Dimensionar sem medir.** Uma [prova de conceito de IA on-premise](https://blog.tyar.com.br/poc-de-ia-on-premise-como-fazer-antes-de-comprar-servidor/) de algumas semanas mostra o uso real e evita comprar a mais ou a menos.
- **Não planejar quem vai operar.** Com equipe de TI pequena, prefira software de inferência simples e um fornecedor que entregue o servidor configurado e dê suporte.

## Como a Tyar pode ajudar

A Tyar tem mais de 25 anos de experiência e mais de 18.700 máquinas entregues, com consultoria desde o primeiro contato. Para PMEs, isso significa partir do caso de uso, recomendar o degrau certo e entregar o equipamento configurado, com marcas homologadas e suporte pós-venda. Veja as soluções de [servidores e estações para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e, se o projeto pedir uma máquina de mesa, as [workstations para IA](https://tyar.com.br/produtos/workstations).

---

**Fontes:**

- [Agência Gov: de 2022 a 2024, percentual de empresas industriais utilizando IA subiu de 16,9% para 41,9% (IBGE, PINTEC Semestral)](https://agenciagov.ebc.com.br/noticias/202509/de-2022-a-2024-percentual-de-empresas-industriais-utilizando-inteligencia-artificial-subiu-de-16-9-para-41-9)
- [OpenAI gpt-oss-120b — Hugging Face](https://huggingface.co/openai/gpt-oss-120b)
- [vLLM Recipes: GPT-OSS](https://docs.vllm.ai/projects/recipes/en/stable/OpenAI/GPT-OSS.html)
- [NVIDIA RTX PRO 4500 Blackwell](https://www.nvidia.com/pt-br/products/workstations/professional-desktop-gpus/rtx-pro-4500/)
- [NVIDIA RTX PRO 6000 Blackwell Max-Q Workstation Edition](https://www.nvidia.com/pt-br/products/workstations/professional-desktop-gpus/rtx-pro-6000-max-q/)
- [NVIDIA DGX Spark — Hardware Overview](https://docs.nvidia.com/dgx/dgx-spark/hardware.html)
