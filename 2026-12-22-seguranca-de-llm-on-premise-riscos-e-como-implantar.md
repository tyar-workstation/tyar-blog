---
title: "Segurança de LLM on-premise: riscos e como implantar"
slug: "seguranca-de-llm-on-premise-riscos-e-como-implantar"
description: "Segurança de LLM on-premise: riscos do OWASP Top 10 para LLMs, servidores Ollama e vLLM expostos e os controles de rede, acesso e hardware para implantar."
date: "2026-12-22"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["segurança de LLM", "OWASP Top 10 LLM", "prompt injection", "Ollama exposto", "vLLM api-key", "segmentação de rede", "RAG"]
focus_keyword: "segurança de LLM"
link_terms: ["segurança de LLM", "implantação segura de LLM", "prompt injection", "servidor Ollama exposto"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Rodar o LLM on-premise já garante a segurança dos dados?"
    a: "Não. On-premise resolve onde os dados ficam, mas não resolve prompt injection, vazamento entre usuários no RAG, permissões excessivas de agentes nem servidores de inferência sem autenticação. Esses riscos dependem de arquitetura, rede e controle de acesso."
  - q: "Quais são os principais riscos de segurança de um LLM?"
    a: "A referência mais usada é o OWASP Top 10 for LLM Applications 2025: prompt injection, vazamento de informação sensível, cadeia de suprimentos, envenenamento de dados e modelo, tratamento inadequado de saídas, agência excessiva, vazamento do system prompt, fraquezas em vetores e embeddings, desinformação e consumo ilimitado."
  - q: "O parâmetro --api-key do vLLM protege todo o servidor?"
    a: "Não. Segundo a documentação de segurança do vLLM, a chave cobre as rotas da API como /v1, mas outros endpoints operacionais, como /metrics, /health e /tokenize, ficam fora dela. A recomendação é não depender só da chave e colocar o servidor atrás de um proxy autenticado em rede isolada."
  - q: "Quantos servidores de LLM estão expostos na internet?"
    a: "A Cisco Talos encontrou 1.139 servidores Ollama expostos via Shodan em 2025, cerca de 18,8% deles com modelos ativos respondendo sem autenticação. Em novembro de 2026, a Rapid7 encontrou artefatos de terceiros em 4.209 de 7.675 servidores Ollama expostos (54,8%) de uma amostra."
---

# Segurança de LLM on-premise: riscos e como implantar

Segurança de LLM on-premise é o conjunto de controles que impede que um modelo de linguagem instalado na empresa vaze dados, execute ações indevidas ou fique aberto a terceiros. Manter o modelo dentro de casa resolve onde os dados ficam, mas não resolve prompt injection, permissões erradas no RAG nem servidores de inferência sem autenticação. A implantação segura combina rede isolada, proxy autenticado, permissões por usuário, limites de consumo e registro de logs.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O OWASP Top 10 for LLM Applications 2025 lista os riscos de referência: de prompt injection (LLM01) a consumo ilimitado (LLM10).
- A Cisco Talos achou 1.139 servidores Ollama expostos na internet; cerca de 18,8% respondiam com modelos ativos sem autenticação.
- Em 2026, a Rapid7 encontrou artefatos de terceiros em 54,8% dos servidores Ollama expostos de sua amostra.
- No vLLM, o `--api-key` não cobre todos os endpoints e a comunicação entre nós é insegura por padrão: a rede precisa ser isolada.
- O system prompt não é segredo nem controle de segurança; a permissão precisa ser aplicada fora do modelo.

## Por que on-premise não é sinônimo de seguro?

A principal razão para levar o LLM para dentro da empresa costuma ser privacidade: documentos, contratos e dados de clientes não saem para uma API de terceiros. Esse ponto, e o que a LGPD exige, está em [LLM on-premise e LGPD: como tratar dados sensíveis](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

Só que o modelo instalado localmente continua sendo uma aplicação que recebe texto não confiável, consulta bases internas e, cada vez mais, executa ações. A superfície de ataque muda de lugar: sai do contrato com o provedor e vai para a sua rede, o seu servidor de inferência e as permissões da sua aplicação.

## Quais são os riscos do OWASP Top 10 para LLMs?

O OWASP publicou em novembro de 2024 a versão 2025 da lista, que é a referência mais citada em segurança de aplicações com LLM (uma edição 2026 foi publicada em agosto de 2026). Os dez riscos e como cada um aparece numa implantação on-premise:

| Código | Risco | Como aparece on-premise |
|---|---|---|
| LLM01 | Prompt Injection | Documento ou e-mail com instruções ocultas altera o comportamento do assistente |
| LLM02 | Sensitive Information Disclosure | Respostas trazem dados de clientes, RH ou financeiro a quem não deveria ver |
| LLM03 | Supply Chain | Modelo, adaptador LoRA ou imagem de contêiner de origem não verificada |
| LLM04 | Data and Model Poisoning | Base de fine-tuning ou de RAG contaminada |
| LLM05 | Improper Output Handling | Saída do modelo vai direto para SQL, shell ou HTML sem validação |
| LLM06 | Excessive Agency | Agente com permissão de escrita ou envio que não precisava ter |
| LLM07 | System Prompt Leakage | Senhas, regras internas ou nomes de sistemas expostos no prompt |
| LLM08 | Vector and Embedding Weaknesses | Busca vetorial devolve trechos de documentos sem checar a permissão do usuário |
| LLM09 | Misinformation | Respostas erradas tratadas como verdade em decisões |
| LLM10 | Unbounded Consumption | Requisições longas ou em massa esgotam GPU e derrubam o serviço |

Três pontos merecem atenção especial. O OWASP define prompt injection como entradas que "alteram o comportamento ou a saída do LLM de forma não intencional", inclusive quando são imperceptíveis para humanos. Sobre o LLM07, o texto é direto: o system prompt não deve ser considerado segredo nem usado como controle de segurança. E o LLM08 foi criado justamente para cobrir RAG, com dois riscos: entregar informação a usuários não autorizados e misturar contextos de usuários diferentes.

## O que acontece quando o servidor de inferência fica exposto?

Esse é o risco mais básico e, pelos dados, o mais comum. Em setembro de 2025, a Cisco Talos usou o Shodan para localizar servidores LLM em portas padrão (Ollama na 11434, vLLM e llama.cpp na 8000/8080, entre outros) e encontrou 1.139 instâncias Ollama expostas. Delas, 214 (cerca de 18,8%) tinham modelos ativos respondendo a um prompt sem pedir autenticação, e 88,89% usavam rotas compatíveis com a API da OpenAI.

Em novembro de 2026, uma nota da Cloud Security Alliance reuniu os dados da Rapid7: em uma amostra de 7.675 servidores Ollama expostos, 4.209 (54,8%) já tinham artefatos de terceiros, como modelos "marcadores" deixados por invasores (40,3%), modelos baixados de registries não oficiais (34,7%) e aliases com nomes de modelos comerciais (15,5%). Apenas 0,3% dos achados usavam HTTPS. A mesma nota cita duas vulnerabilidades do Ollama já corrigidas (CVE-2024-37032, na versão 0.1.34, e CVE-2026-7482, na 0.17.1), o que reforça a necessidade de manter a versão atualizada.

A lição para quem monta um servidor interno: ferramentas pensadas para uso local sobem, por padrão, sem autenticação. Se a porta ficar acessível fora da rede da equipe, qualquer um usa a GPU, troca os modelos ou consulta o que estiver carregado.

### E o vLLM?

A documentação de segurança do vLLM traz três alertas que afetam o projeto do servidor:

- **A chave `--api-key` cobre apenas parte das rotas** (como `/v1`). Endpoints operacionais como `/metrics`, `/health` e `/tokenize` ficam fora dela, e a documentação recomenda não depender só da chave.
- **A comunicação entre nós é insegura por padrão.** Em inferência multi-nó (paralelismo de tensor ou pipeline, transferência de KV cache), o tráfego precisa ficar em rede isolada.
- **Não há isolamento entre inquilinos no mesmo processo.** Para áreas que não podem compartilhar dados, a orientação é uma instância por inquilino.

A escolha do motor de inferência e seus recursos é tema de [vLLM ou Ollama: qual usar para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

## Como implantar um LLM on-premise com segurança?

### 1. Rede e acesso

- Servidor de inferência em VLAN própria, escutando só em interface privada (nunca `0.0.0.0` exposto).
- Acesso dos usuários apenas por um gateway ou proxy reverso com autenticação corporativa (SSO/LDAP), TLS e controle por grupo.
- Rede dedicada entre os nós de GPU para tráfego de inferência distribuída e de storage, separada da rede de usuários.
- Saída para a internet bloqueada ou restrita a registries aprovados. Em ambientes críticos, o modelo pode rodar sem conexão externa nenhuma, como descrito em [LLM offline e air-gapped: IA em rede isolada](https://blog.tyar.com.br/llm-offline-air-gapped-ia-em-rede-isolada/).

### 2. Dados e RAG

- Aplicar a permissão do usuário **na busca**, filtrando os documentos antes de chegarem ao prompt. O modelo não decide o que o usuário pode ver.
- Indexar só o que precisa estar no assistente; separar índices por área quando a sensibilidade for diferente.
- Tratar documentos importados como entrada não confiável (risco de prompt injection indireto).

### 3. Ações e agentes

- Ferramentas com o menor privilégio possível: leitura antes de escrita, contas de serviço dedicadas.
- Confirmação humana para ações irreversíveis (enviar, apagar, pagar).
- Validar a saída do modelo antes de executá-la em SQL, shell ou outro sistema. Arquiteturas de agentes estão em [agentes de IA on-premise: infraestrutura e hardware](https://blog.tyar.com.br/agentes-de-ia-on-premise-infraestrutura-e-hardware/).

### 4. Modelos e cadeia de suprimentos

- Baixar modelos e adaptadores de fontes oficiais e conferir hashes.
- Manter um repositório interno de modelos aprovados e versões fixas de imagens de contêiner.
- Atualizar Ollama, vLLM e drivers dentro de uma rotina de patches.

### 5. Consumo, logs e monitoramento

- Limite de tokens por requisição e de requisições por usuário no gateway.
- Logs de prompts e respostas com retenção definida (e alinhada à política de privacidade).
- Alertas de uso anormal de GPU, que costumam ser o primeiro sinal de abuso. A pilha de métricas está em [monitoramento de GPU em servidor de IA com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## O que a segurança muda no hardware?

Segurança de LLM é, em grande parte, software e processo, mas tem reflexos diretos na configuração:

| Decisão de segurança | Impacto na infraestrutura |
|---|---|
| Instância separada por área ou inquilino | Mais VRAM total ou GPU particionada (MIG) |
| Rede isolada para inferência multi-nó | NICs e switch dedicados além da rede de usuários |
| Gateway com autenticação e limites | Servidor ou VM extra (CPU, sem GPU) |
| Guardrails e classificadores de entrada/saída | Modelo adicional, com VRAM e latência próprias |
| Logs de prompts e respostas | Capacidade de storage e política de retenção |
| Ambiente air-gapped | Repositório local de modelos e pacotes |

Na prática, um projeto que nasceu como "um servidor com GPU rodando o modelo" passa a ter gateway, rede segregada, storage para logs e folga de VRAM para guardrails. Vale prever isso no dimensionamento inicial. Para a fase de piloto, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) permite testar modelo, guardrails e controles de acesso com dados reais antes de fechar a configuração do servidor.

## Erros comuns

- **Abrir a porta do Ollama ou do vLLM para "facilitar o acesso".** É exatamente o cenário dos milhares de servidores expostos.
- **Confiar no system prompt para esconder dados ou impor regras.** O OWASP é explícito: o prompt não é controle de segurança.
- **Indexar todo o file server no RAG sem filtro de permissão.** O assistente passa a responder com documentos que o usuário não abriria.
- **Dar ao agente a mesma conta de um administrador.** Uma injeção bem-sucedida herda todos os privilégios.
- **Não limitar consumo.** Uma única integração mal configurada pode ocupar a GPU inteira.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations para IA já pensando na separação de redes, na capacidade para múltiplas instâncias e no storage de logs, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [OWASP – Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/)
- [OWASP – LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [OWASP – LLM07:2025 System Prompt Leakage](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/)
- [OWASP – LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
- [Tenable – What you must know about the OWASP Top 10 for LLM Applications 2025 update](https://www.tenable.com/blog/what-you-must-know-about-the-owasp-top-10-for-llm-applications-2025-update)
- [Cisco – Detecting exposed LLM servers: a Shodan case study on Ollama](https://blogs.cisco.com/security/detecting-exposed-llm-servers-shodan-case-study-on-ollama)
- [Cloud Security Alliance – Open by Default, Already Occupied: Exposed Self-Hosted Model Servers](https://labs.cloudsecurityalliance.org/research/csa-research-note-exposed-ollama-third-party-occupation-2026/)
- [vLLM – Security](https://docs.vllm.ai/en/latest/usage/security/)
