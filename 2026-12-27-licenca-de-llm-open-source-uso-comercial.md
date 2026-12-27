---
title: "Licença de LLM open source para uso comercial: o que checar"
slug: "licenca-de-llm-open-source-uso-comercial"
description: "Llama, Gemma 4, Qwen, Mistral, gpt-oss e DeepSeek: o que cada licença permite no uso comercial on-premise e o que checar antes de colocar em produção."
date: "2026-12-27"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["licença de LLM", "Apache 2.0", "Llama 4 Community License", "Gemma 4", "gpt-oss", "Qwen", "LLM on-premise"]
focus_keyword: "licença de llm para uso comercial"
link_terms: ["licença de LLM", "Llama 4 Community License", "modelos com licença Apache 2.0"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Posso usar um LLM open source comercialmente na minha empresa?"
    a: "Depende da licença de cada modelo. Modelos sob Apache 2.0 ou MIT, como Gemma 4, gpt-oss e DeepSeek, permitem uso comercial com poucas obrigações. Licenças próprias, como a do Llama 4 e algumas do Qwen e da Mistral, impõem condições extras."
  - q: "O Llama 4 pode ser usado comercialmente?"
    a: "Sim, desde que a empresa e suas afiliadas não passem de 700 milhões de usuários ativos mensais na data de lançamento do modelo, exiba 'Built with Llama' ao distribuir o produto e siga a política de uso aceitável da Meta."
  - q: "Todo modelo Qwen é Apache 2.0?"
    a: "Não. Vários modelos Qwen são Apache 2.0, mas há versões sob a Qwen License (com limite de 100 milhões de usuários mensais), licença de pesquisa ou licenças próprias. É preciso conferir o arquivo LICENSE de cada checkpoint."
  - q: "A licença muda o hardware que preciso comprar?"
    a: "Não diretamente, mas restringe a lista de modelos que você pode usar. Como cada modelo tem um tamanho e uma exigência de VRAM, decidir a licença antes evita comprar GPU para um modelo que o jurídico depois veta."
---

# Licença de LLM open source para uso comercial: o que checar

Nem todo LLM de pesos abertos pode ser usado livremente pela sua empresa: modelos sob Apache 2.0 ou MIT (como Gemma 4, gpt-oss e DeepSeek) permitem uso comercial com poucas obrigações, enquanto licenças próprias como a Llama 4 Community License e algumas licenças do Qwen e da Mistral trazem limites de usuários, exigências de atribuição ou restrições de uso. Antes de dimensionar o servidor, confirme a licença do checkpoint exato que vai rodar em produção.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Apache 2.0 e MIT** são as licenças mais simples para uso comercial on-premise: permitem usar, modificar e distribuir, mantendo avisos de copyright.
- **Gemma 4** passou a ser Apache 2.0 em abril de 2026; as gerações anteriores do Gemma seguem os "Gemma Terms of Use".
- **Llama 4** permite uso comercial, mas exige "Built with Llama", nome iniciado por "Llama" em modelos derivados distribuídos e licença à parte acima de 700 milhões de usuários mensais.
- **Qwen e Mistral** têm licenças diferentes por modelo: alguns são Apache 2.0, outros são só para pesquisa ou exigem acordo comercial.
- A licença vale **por checkpoint**, não por família. Leia o arquivo LICENSE do repositório do modelo que você vai baixar.

## Por que a licença do LLM importa para quem compra infraestrutura?

Quem roda IA on-premise normalmente escolhe o modelo primeiro e depois dimensiona GPU, memória e storage. Se o jurídico vetar o modelo depois da compra, o servidor pode ficar superdimensionado (ou subdimensionado) para a alternativa permitida. Um modelo de 31B parâmetros e outro com centenas de bilhões de parâmetros pedem máquinas completamente diferentes, como mostramos nos artigos de [requisitos de hardware do gpt-oss, Qwen3 e DeepSeek](https://blog.tyar.com.br/gpt-oss-qwen3-deepseek-requisitos-de-hardware/) e de [requisitos do Gemma 4](https://blog.tyar.com.br/gemma-4-requisitos-de-hardware-qual-gpu/).

Também há o lado da conformidade. Rodar o modelo internamente resolve boa parte das questões de [LLM on-premise e LGPD](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/), mas não dispensa cumprir os termos de quem publicou os pesos.

## Quais são as licenças dos principais LLMs abertos?

| Família / modelo | Licença | Uso comercial | Principais condições |
|---|---|---|---|
| Gemma 4 | Apache 2.0 | Sim | Manter avisos de licença; sem política de uso adicional |
| Gemma 3 e anteriores | Gemma Terms of Use | Sim, com regras | Política de uso proibido; restrições repassadas em contratos |
| gpt-oss (20b e 120b) | Apache 2.0 + política de uso | Sim | Política curta: cumprir a legislação aplicável |
| DeepSeek (R1, V4) | MIT | Sim | Manter aviso de copyright; destilados herdam a licença do modelo-base |
| Llama 4 (Scout, Maverick) | Llama 4 Community License | Sim, com condições | 700 mi de MAU, "Built with Llama", política de uso aceitável, lei da Califórnia |
| Qwen (vários) | Apache 2.0 em muitos modelos | Depende do modelo | Alguns sob Qwen License (100 mi de MAU) ou licença de pesquisa |
| Mistral (vários) | Apache 2.0, MIT modificado ou Non-Production | Depende do modelo | Alguns exigem acordo para modelo como serviço ou proíbem produção |

### Apache 2.0 e MIT: o caminho mais simples

As licenças Apache 2.0 e MIT são aprovadas pela OSI e permitem uso, modificação e redistribuição comercial. A principal obrigação é preservar os avisos de licença e copyright ao redistribuir. A Apache 2.0 ainda inclui concessão explícita de patentes, o que costuma agradar departamentos jurídicos.

O Google anunciou que o Gemma 4 é a primeira geração da família publicada sob Apache 2.0, com modelos que vão de versões para dispositivos de borda até 31B parâmetros. Os modelos gpt-oss da OpenAI também saíram em Apache 2.0, acompanhados de uma política de uso curta que pede, essencialmente, o cumprimento da lei. A DeepSeek publica modelos como o R1 sob MIT, mas atenção: os checkpoints destilados herdam a licença do modelo-base (Qwen ou Llama).

### Llama 4 Community License: comercial, com condições

A licença do Llama 4 permite uso comercial, mas não é uma licença open source no sentido da OSI. Os pontos que mais afetam empresas:

- **Limite de 700 milhões de usuários ativos mensais**: se, na data de lançamento da versão, os produtos da empresa e de suas afiliadas passavam desse número, é preciso pedir licença à Meta. Para quase todas as empresas brasileiras, esse limite não é um problema.
- **Atribuição**: ao distribuir ou disponibilizar um produto com o modelo, é obrigatório exibir "Built with Llama" de forma visível.
- **Modelos derivados**: se você usar o Llama ou suas saídas para treinar ou ajustar um modelo distribuído, o nome precisa começar com "Llama".
- **Política de uso aceitável**: incorporada por referência e hospedada pela Meta, podendo mudar.
- **Foro**: leis do estado da Califórnia.

Fontes secundárias também apontam que a política de uso do Llama 4 não concede os direitos de uso de modelos multimodais a empresas com sede na União Europeia. Para empresas brasileiras com matriz ou subsidiárias na UE, vale consulta jurídica específica.

### Qwen e Mistral: verifique modelo por modelo

As famílias Qwen e Mistral misturam licenças. Há modelos Qwen sob Apache 2.0, mas também versões sob a "Qwen License" (que exige licença separada acima de 100 milhões de usuários mensais e foro na China) e sob licença de pesquisa, que proíbe uso comercial. Na Mistral, vários modelos são Apache 2.0, outros usam MIT modificado com limite de receita ou exigência de acordo para quem vende o modelo como serviço, e há modelos sob a "Mistral AI Non-Production License", restrita a teste, pesquisa e avaliação. Se a escolha for por um modelo recente da Mistral, nosso artigo sobre [requisitos de hardware do Mistral 5](https://blog.tyar.com.br/mistral-5-requisitos-de-hardware-flash-e-nano/) ajuda a dimensionar.

## Como escolher o modelo pela licença antes de comprar hardware

1. **Liste os casos de uso**: chatbot interno, análise de documentos, copiloto de código, produto vendido a clientes. Uso interno costuma ter menos obrigações que um produto distribuído.
2. **Defina se o modelo será redistribuído**: oferecer o modelo a clientes (SaaS, aplicativo, equipamento) aciona cláusulas de atribuição e, em algumas licenças, de modelo como serviço.
3. **Pré-selecione modelos com licença compatível**: para a maioria dos projetos corporativos, começar por Apache 2.0 ou MIT reduz o trabalho jurídico.
4. **Leia o LICENSE do checkpoint exato**: versões quantizadas, destiladas ou ajustadas por terceiros podem ter licença diferente da original.
5. **Só então dimensione o hardware**: com o modelo definido, calcule VRAM, quantização e concorrência. Para equipes que vão testar vários modelos antes de decidir, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) é um bom ambiente de avaliação antes do servidor de produção.

Para montar um assistente corporativo completo com o modelo escolhido, veja como [montar um ChatGPT corporativo on-premise](https://blog.tyar.com.br/chatgpt-corporativo-on-premise-como-montar-ia-privada/).

## Erros comuns

- **Tratar "pesos abertos" como "open source"**: a Llama 4 Community License, por exemplo, tem restrições que uma licença OSI não teria.
- **Assumir a licença pela família**: "o Qwen é Apache 2.0" não vale para todos os modelos Qwen.
- **Esquecer a licença do modelo-base**: destilados e fine-tunes herdam obrigações do modelo de origem.
- **Ignorar mudanças na política de uso**: políticas incorporadas por referência, como a da Meta, podem ser atualizadas.
- **Comprar o servidor antes da validação jurídica**: o veto a um modelo grande pode deixar GPUs ociosas.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations para IA on-premise, com consultoria desde o primeiro contato. Com o modelo e a licença definidos pela sua equipe, dimensionamos GPU, memória, storage e rede para o caso de uso real. Conheça as soluções de [infraestrutura para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores da Tyar](https://tyar.com.br/produtos/servidores).

Este conteúdo é informativo e não substitui análise jurídica das licenças aplicáveis ao seu projeto.

---

**Fontes:**

- [Llama 4 Community License Agreement (Meta, GitHub)](https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama4/LICENSE)
- [Gemma 4: Expanding the Gemmaverse with Apache 2.0 (Google Open Source Blog)](https://opensource.googleblog.com/2026/03/gemma-4-expanding-the-gemmaverse-with-apache-20.html)
- [Open LLM licences for commercial use: Apache 2.0, MIT, Llama, Qwen, Mistral (WZ-IT)](https://wz-it.com/en/knowledge/ki/open-llm-licenses-commercial-use/)
- [Compare Llama 4, Gemma 4, Qwen3 and gpt-oss Licenses for SaaS (Beri)](https://www.beri.net/article/open-weight-model-licenses-llama-gemma-4-apache-2-0-qwen-gpt-oss-mau-acceptable-use-checklist)
