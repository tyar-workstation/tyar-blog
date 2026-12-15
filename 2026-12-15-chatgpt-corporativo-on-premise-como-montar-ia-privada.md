---
title: "ChatGPT corporativo on-premise: como montar uma IA privada"
slug: "chatgpt-corporativo-on-premise-como-montar-ia-privada"
description: "Como montar um ChatGPT corporativo on-premise: interface (Open WebUI), motor de inferência (vLLM), login SSO/LDAP, RAG, segurança e hardware necessário."
date: "2026-12-15"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["ChatGPT corporativo", "IA privada", "Open WebUI", "vLLM", "SSO e LDAP", "LLM on-premise", "licença Open WebUI"]
focus_keyword: "chatgpt corporativo on-premise"
link_terms: ["ChatGPT corporativo", "IA privada na empresa", "Open WebUI"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é um ChatGPT corporativo on-premise?"
    a: "É um assistente de IA no estilo do ChatGPT que roda em servidores da própria empresa: a interface web, o modelo de linguagem e os documentos ficam dentro da rede corporativa, com login dos funcionários pelo diretório da empresa e sem enviar perguntas a um provedor externo."
  - q: "Quais softwares são usados para montar um ChatGPT privado?"
    a: "Uma combinação comum é o Open WebUI como interface, com login via SSO/OIDC, LDAP e grupos de permissão, e o vLLM como motor de inferência, que expõe uma API compatível com a da OpenAI. Para testes e uso individual, o Ollama também se conecta ao Open WebUI."
  - q: "O Open WebUI é gratuito para empresas?"
    a: "O uso é gratuito, mas desde a versão 0.6.6 (abril de 2025) a licença proíbe alterar a marca Open WebUI em instalações com mais de 50 usuários em um período de 30 dias, a menos que a empresa tenha licença enterprise. Se a ideia é personalizar a interface com a marca própria, isso precisa entrar no orçamento."
  - q: "Que hardware é preciso para um ChatGPT corporativo?"
    a: "O que define o servidor é a GPU: a memória precisa comportar os pesos do modelo (cerca de 1 GB por bilhão de parâmetros em FP8) e o cache de cada conversa simultânea. Um piloto com modelo de 8B roda em uma GPU de 48 GB; um modelo de 70B para a empresa inteira costuma exigir duas ou mais GPUs de 96 a 141 GB."
---

# ChatGPT corporativo on-premise: como montar uma IA privada

Um ChatGPT corporativo on-premise é montado em quatro camadas: uma interface web com login corporativo (como o Open WebUI), um motor de inferência que serve o modelo por API (como o vLLM), uma base de conhecimento com RAG para os documentos internos e um servidor com GPU dimensionado para o modelo e o número de usuários simultâneos. Com tudo dentro da rede da empresa, perguntas e documentos não saem para um provedor externo.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- A arquitetura típica separa **interface** (Open WebUI), **motor de inferência** (vLLM, com API compatível com a da OpenAI), **RAG** (documentos e banco vetorial) e **hardware** (GPU, storage e rede).
- O Open WebUI já traz login por SSO/OIDC, LDAP e SCIM 2.0, MFA, grupos e permissões por modelo e por base de conhecimento.
- Atenção à licença: desde a v0.6.6 do Open WebUI, trocar a marca da interface só é permitido com até 50 usuários em 30 dias ou com licença enterprise.
- A chave de API do vLLM não protege todos os endpoints; o motor de inferência deve ficar em rede isolada, acessível só pela interface.
- A GPU é dimensionada pelo modelo e pelas conversas simultâneas no pico, não pelo total de funcionários.

## Por que montar um ChatGPT privado em vez de usar o público?

Os motivos mais comuns em empresas brasileiras são três: dados sensíveis (contratos, dados de clientes, código-fonte, prontuários) que não podem ir para fora, previsibilidade de custo com uso intenso e controle sobre qual modelo é usado e como ele se comporta. O primeiro ponto tem ligação direta com a LGPD, tema que detalhamos em [LLM on-premise e LGPD para dados sensíveis](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/). A conta financeira entre API e infraestrutura própria está em [LLM próprio ou API: custo por milhão de tokens](https://blog.tyar.com.br/llm-proprio-ou-api-custo-por-milhao-de-tokens/).

## Quais são as camadas de um ChatGPT corporativo?

| Camada | Função | Exemplos de software |
|---|---|---|
| Interface web | Tela de chat, histórico, login, grupos, upload de arquivos | Open WebUI, LibreChat |
| Motor de inferência | Carrega o modelo na GPU e atende várias requisições em lote | vLLM (produção), Ollama (testes e uso individual) |
| Modelos | LLM de conversa, modelo de embeddings, reranker | Modelos abertos de 8B a 70B ou maiores |
| Conhecimento (RAG) | Indexa documentos internos e injeta trechos relevantes no prompt | Bases de conhecimento do Open WebUI ou pipeline próprio com banco vetorial |
| Identidade | Login único e controle de acesso | Active Directory/LDAP, Entra ID, Keycloak, Okta |
| Hardware | GPU, CPU, RAM, storage e rede | Servidor com uma ou mais GPUs de data center |

## Interface: o que o Open WebUI entrega para empresas?

O Open WebUI é uma das interfaces auto-hospedadas mais usadas para esse fim (cerca de 159 mil estrelas no GitHub). Segundo o próprio projeto, ele conecta modelos locais via Ollama ou qualquer API compatível com a da OpenAI. Para um ambiente corporativo, os recursos que mais importam, conforme a documentação oficial:

- **Autenticação:** SSO via OIDC (Google, Microsoft, Okta, Keycloak ou qualquer provedor OIDC), LDAP para usar o diretório existente, provisionamento automático de usuários e grupos via SCIM 2.0, MFA por aplicativo autenticador e chaves de API para integrações. O login local por senha pode ser desligado para forçar o SSO.
- **Papéis e grupos:** papéis Admin, User e Pending (cadastro aguardando aprovação), grupos aninhados e modelo padrão por grupo. As permissões são somadas: o usuário recebe a união do que o papel e os grupos concedem.
- **Acesso por recurso:** modelos, bases de conhecimento e ferramentas são privados por padrão e podem ser liberados para usuários, grupos ou para todos. Na prática, o jurídico vê a base de contratos e o suporte vê a base de manuais.
- **Conhecimento e ferramentas:** bases de conhecimento com documentos, pesquisa na web, ferramentas via MCP ou OpenAPI e um painel de uso com consumo de tokens e comparação de modelos.

### O ponto de atenção: a licença

A partir da versão 0.6.6, de abril de 2025, o Open WebUI passou a usar uma licença própria, que o projeto declara não ser uma licença open source aprovada pela OSI. O uso continua gratuito, mas a interface só pode ter a marca alterada em três casos: até 50 usuários em um período de 30 dias, permissão escrita para contribuidores relevantes ou licença enterprise que autorize. O código até a v0.6.5 segue sob BSD-3.

Para a maioria das empresas isso só importa se a ideia for colocar o logotipo e o nome internos na tela ("Assistente da Empresa X"). Se for, inclua a licença enterprise no orçamento ou avalie outra interface.

## Motor de inferência: vLLM ou Ollama?

A documentação do vLLM descreve um servidor HTTP que implementa as APIs de Completions e Chat da OpenAI, além de endpoints de embeddings e transcrição de áudio. Isso permite apontar o Open WebUI, ou qualquer aplicação interna feita para a API da OpenAI, para o servidor local apenas trocando o endereço.

Para produção com dezenas de usuários, o vLLM é a escolha mais comum pelo batching contínuo e pelo gerenciamento de memória do cache de contexto. O Ollama é mais simples de instalar e bom para pilotos e uso individual. A comparação completa está em [vLLM ou Ollama: qual usar para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/), e a preparação do servidor (driver, CUDA, contêineres) em [como configurar o servidor de IA com driver NVIDIA, CUDA e Docker](https://blog.tyar.com.br/configurar-servidor-de-ia-driver-nvidia-cuda-e-docker/).

### Segurança do motor de inferência

O vLLM aceita uma chave de API (`--api-key`), mas a própria documentação avisa para não depender só dela: a chave protege os endpoints sob `/v1` e alguns outros prefixos, e o endpoint `/invocations` fica sem autenticação, com a mesma capacidade de inferência. A arquitetura recomendada é:

1. vLLM em rede interna isolada, acessível apenas pelo servidor da interface;
2. Open WebUI atrás de proxy reverso com HTTPS, publicado só na rede corporativa ou VPN;
3. login exclusivamente por SSO/LDAP, com o login local desativado;
4. acesso administrativo restrito e registro das conversas conforme a política de retenção definida com o jurídico.

## Como dimensionar o hardware?

O servidor é dimensionado por três números: o tamanho do modelo, a precisão (FP16, FP8, 4 bits) e as conversas simultâneas no pico. Em FP8, os pesos ocupam cerca de 1 GB por bilhão de parâmetros, como explicamos em [quantização de LLM: FP8, INT4 e memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/). O que sobra de memória vira cache das conversas ativas, e é isso que limita quantas pessoas são atendidas ao mesmo tempo. A conta detalhada, com exemplos de 8B e 70B, está em [chatbot interno com IA: quantos usuários atende uma GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/).

Pontos de partida, a validar com teste de carga:

| Cenário | Modelo | Configuração inicial |
|---|---|---|
| Piloto com um departamento | 8B em FP8 | 1 GPU de 48 GB, ou uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 48 a 96 GB |
| Empresa média, vários departamentos, RAG | 8B a 32B em FP8 | 1 a 2 GPUs de 96 GB em servidor |
| Assistente com respostas elaboradas para a empresa toda | 70B em FP8 | 2 ou mais GPUs de 96 a 141 GB |
| Uso crítico, sem interrupção | Qualquer | Dois servidores de inferência com balanceamento |

Além da GPU, considere CPU e RAM para processar documentos do RAG, SSD NVMe para modelos e índices, e nobreak e refrigeração compatíveis com o consumo das placas. Se o assistente virar ferramenta de trabalho diária, a redundância passa a ser requisito; veja [alta disponibilidade de LLM on-premise](https://blog.tyar.com.br/alta-disponibilidade-llm-on-premise-redundancia/).

## RAG: como o assistente passa a conhecer os documentos da empresa?

Sem RAG, o modelo só sabe o que aprendeu no treinamento. Com RAG, os documentos internos são divididos em trechos, convertidos em vetores por um modelo de embeddings e consultados a cada pergunta, e os trechos relevantes entram no prompt. O Open WebUI faz isso nas bases de conhecimento integradas; projetos maiores costumam usar um pipeline próprio com banco vetorial dedicado. A arquitetura está em [RAG na empresa: qual infraestrutura é necessária](https://blog.tyar.com.br/rag-na-empresa-infraestrutura-necessaria/), e a memória de GPU para embeddings e reranker em [GPU para RAG: VRAM para embeddings, reranker e LLM](https://blog.tyar.com.br/gpu-para-rag-vram-embeddings-reranker-llm/).

## Erros comuns

- **Expor o motor de inferência na rede.** A chave de API do vLLM não cobre todos os endpoints; isole o servidor.
- **Manter login local com senha.** Sem SSO/LDAP, contas de ex-funcionários continuam ativas. Use SCIM ou LDAP para desprovisionar automaticamente.
- **Uma base de conhecimento para todos.** Sem permissões por grupo, o estagiário pode consultar documentos da diretoria pelo chat.
- **Dimensionar pelo número de funcionários.** O que pesa é a concorrência no pico; meça em um piloto.
- **Começar pelo maior modelo.** Para perguntas sobre documentos internos, um modelo menor com bom RAG costuma atender mais pessoas por GPU.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, das workstations usadas em pilotos aos servidores com várias GPUs que atendem a empresa inteira. Com mais de 25 anos de experiência e mais de 3.600 projetos, dimensionamos GPU, memória, storage e rede a partir do modelo escolhido, do número de usuários e do nível de disponibilidade exigido, com marcas homologadas e suporte pós-venda.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA on-premise](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Open WebUI – License](https://docs.openwebui.com/license/)
- [Open WebUI – Authentication & Access](https://docs.openwebui.com/features/authentication-access/)
- [Open WebUI – Features](https://docs.openwebui.com/features/)
- [Open WebUI – repositório no GitHub](https://github.com/open-webui/open-webui)
- [vLLM – OpenAI-Compatible Server](https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/)
