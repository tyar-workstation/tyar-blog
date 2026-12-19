---
title: "IA on-premise para bancos: hardware e regras do Banco Central"
slug: "ia-on-premise-para-bancos-e-instituicoes-financeiras"
description: "Como bancos e cooperativas rodam IA on-premise: casos de uso, regras da Resolução CMN 4.893 e 5.274, isolamento de ambientes e dimensionamento de GPU."
date: "2026-12-19"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["IA no setor financeiro", "Resolução CMN 4.893", "Resolução CMN 5.274", "LLM on-premise", "bancos e cooperativas de crédito", "detecção de fraude", "GPU para IA"]
focus_keyword: "ia on-premise para bancos"
link_terms: ["IA em bancos", "IA no setor financeiro", "instituições financeiras", "Resolução CMN 4.893"]
reading_time: 8
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Banco pode usar IA generativa na nuvem?"
    a: "Pode, mas a Resolução CMN 4.893 exige que a contratação de serviço relevante de nuvem seja comunicada ao Banco Central em até dez dias e, para dados processados em país sem convênio com o BC, pedido de autorização com no mínimo sessenta dias de antecedência."
  - q: "O Banco Central já tem uma norma específica para inteligência artificial?"
    a: "Até a data deste artigo, não. Em setembro de 2025 o BC informou que não planejava emitir regulação de IA pelo menos até o fim de 2026. As regras de segurança cibernética, nuvem e governança de dados já se aplicam aos sistemas de IA."
  - q: "Quais usos de IA são mais comuns em instituições financeiras no Brasil?"
    a: "Na pesquisa do Banco Central de 2026, os usos mais citados foram geração de scripts e automações (75,8%), criação de código-fonte (74,5%), análise de documentos (71,3%) e chatbots (64,3%)."
  - q: "Qual GPU usar para um LLM interno em uma cooperativa de crédito?"
    a: "Depende do modelo e dos usuários simultâneos. Um modelo de 70 bilhões de parâmetros em FP8 ocupa cerca de 70 GB só de pesos, o que cabe em uma GPU de 96 GB como a RTX PRO 6000 Blackwell, deixando folga limitada para o cache de contexto."
---

# IA on-premise para bancos: hardware e regras do Banco Central

Rodar IA on-premise em bancos, cooperativas de crédito e financeiras faz sentido quando o modelo trabalha com dados de clientes, documentos de crédito ou sistemas críticos, porque a instituição mantém o controle de onde os dados ficam e evita as obrigações de comunicação e autorização que a Resolução CMN 4.893 impõe à nuvem. O hardware é o mesmo de outros setores (servidores com GPU, storage e rede), mas o projeto precisa nascer com isolamento de ambientes, trilhas de auditoria e redundância, que agora são cobrados explicitamente pela Resolução CMN 5.274/2025.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Em 2026, 760 instituições responderam à pesquisa do Banco Central declarando uso de IA; cerca de 62% adotam IA generativa e 91,8% das que já usam pretendem ampliar.
- Contratar nuvem relevante exige comunicar o BC em até 10 dias; dados em país sem convênio exigem pedido de autorização com 60 dias de antecedência.
- A Resolução CMN 5.274/2025 ampliou os controles de segurança: MFA, segmentação de rede, testes de intrusão anuais e trilhas de auditoria com retenção definida.
- On-premise não dispensa as regras de segurança cibernética, mas tira o modelo do escopo de contratação de nuvem e simplifica a prova de onde os dados estão.
- Para a maior parte dos casos (análise de documentos, chatbot interno, copiloto de código), um ou dois servidores com GPUs de 48 a 141 GB resolvem a fase inicial.

## Como as instituições financeiras estão usando IA?

A pesquisa do Banco Central divulgada em dezembro de 2026 ouviu 1.365 instituições (contra 606 em 2025), o equivalente a cerca de 87% dos líderes de conglomerados prudenciais e instituições independentes. Entre as 760 que declararam usar IA, os usos mais frequentes foram:

| Uso de IA | % das instituições que usam IA |
|---|---|
| Geração de scripts e automações | 75,8% |
| Criação de código-fonte | 74,5% |
| Análise de documentos | 71,3% |
| Chatbots | 64,3% |
| Identificação de vulnerabilidades | 54,5% |
| Detecção de padrões de fraude | 54,2% |
| Detecção de atividades suspeitas | 53,6% |
| Avaliação de risco de crédito | 51,6% |

A mesma pesquisa mostra a lacuna de governança: 53,4% mantêm inventário das soluções de IA e só 28,3% catalogam e avaliam a confiabilidade das fontes de dados de treinamento. Some-se a isso a Resolução Conjunta BCB/CMN nº 18/2025, que trata de governança, qualidade e rastreabilidade dos dados reportados ao BC e exige um diretor estatutário responsável. Para quem vai investir em infraestrutura, isso significa que observabilidade, logs e controle de versão de modelos fazem parte do projeto tanto quanto as GPUs.

## O que as normas do Banco Central exigem de um projeto de IA?

O BC ainda não tem uma norma específica de IA. Em setembro de 2025, o chefe de Regulação do Sistema Financeiro do BC, Antonio Guimarães, afirmou que não havia plano de emitir regulação de IA pelo menos até o fim de 2026. Na prática, os sistemas de IA já são cobertos pelas regras de segurança cibernética e de nuvem.

### Resolução CMN 4.893/2021: nuvem e dados no exterior

| Exigência | O que diz a norma |
|---|---|
| Comunicação ao BC (art. 15) | Contratação de serviço relevante de nuvem comunicada em até 10 dias, com países e regiões de processamento e armazenamento |
| Dados no exterior (art. 16) | Exige convênio de troca de informações entre o BC e o país; sem convênio, pedido de autorização com no mínimo 60 dias de antecedência |
| Contrato (art. 17) | Cláusulas de países e regiões, segregação, transferência e exclusão de dados e acesso do BC |
| Documentação (art. 23) | Documentos à disposição do BC por cinco anos |

Atenção ao escopo: desde a Resolução CMN 5.117/2024, a 4.893 não se aplica a consórcios, instituições de pagamento, corretoras e distribuidoras de títulos e valores mobiliários nem a sociedades de câmbio, que seguem norma própria.

Uma API de LLM hospedada fora do Brasil, usada para analisar contratos ou dados de clientes, tende a cair nesses artigos. Um modelo rodando em servidor próprio, no datacenter da instituição ou em colocation, muda a conversa: a pergunta deixa de ser "onde o provedor processa" e passa a ser "como protegemos o nosso ambiente".

### Resolução CMN 5.274/2025: o que mudou na segurança

Publicada em dezembro de 2025, com prazo de adequação até 1º de março de 2026, a norma alterou a 4.893 e trouxe pontos que afetam diretamente a arquitetura de um servidor de IA:

- **MFA** para acesso à rede corporativa a partir de ambientes externos.
- **Segmentação de rede, firewall e perfis de configuração segura** para os sistemas.
- **Rastreabilidade**, com trilhas de auditoria e tempo de retenção definido.
- **Testes de intrusão** com periodicidade mínima anual.
- Controles aplicados também ao **desenvolvimento seguro e à adoção de novas tecnologias**, o que inclui IA.
- **Isolamento físico e lógico dos ambientes Pix e STR**, com instância dedicada quando houver nuvem.

Os aspectos de proteção de dados pessoais, que se somam a essas regras, estão em [LLM on-premise e LGPD: como tratar dados sensíveis](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

## Como dimensionar o hardware por caso de uso?

O ponto de partida é o tamanho do modelo e a precisão. Uma regra prática: em FP8, cada bilhão de parâmetros ocupa cerca de 1 GB; em INT4, cerca de 0,5 GB. A isso se soma o cache de contexto (KV cache), que cresce com o número de usuários e o tamanho dos documentos. O efeito de cada formato está em [quantização de LLM: FP8, INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

| Caso de uso | Carga típica | Ponto de partida de hardware |
|---|---|---|
| Análise de documentos (contratos, laudos, KYC) | LLM de 30B a 70B + OCR/visão + RAG | Servidor com 2 a 4 GPUs de 96 GB ou H200 de 141 GB |
| Chatbot interno para colaboradores | LLM de 8B a 70B, dezenas de usuários simultâneos | 1 a 2 GPUs de 48 a 96 GB, escalando por concorrência |
| Copiloto de código para TI | Modelo de código de 30B, baixa latência | 1 a 2 GPUs de 96 GB dedicadas à equipe de desenvolvimento |
| Fraude e risco de crédito | Modelos tabulares (gradient boosting, redes pequenas) | CPU com muita RAM ou 1 GPU para treino; inferência em CPU costuma bastar |
| Laboratório de modelos | Fine-tuning com LoRA e testes | Workstation com GPU de 96 GB |

Referências de GPU usadas na tabela: a RTX PRO 6000 Blackwell tem 96 GB de GDDR7 com ECC e 1.792 GB/s de banda; a H200 tem 141 GB de HBM3e e 4,8 TB/s. Na análise de documentos, que costuma ser o primeiro projeto com retorno claro, o detalhamento por etapa está em [análise de documentos com IA on-premise](https://blog.tyar.com.br/analise-de-documentos-com-ia-on-premise-hardware/). Para a equipe de TI, o caso específico está em [copiloto de código on-premise: hardware](https://blog.tyar.com.br/copiloto-de-codigo-on-premise-hardware/).

### Exemplo: cooperativa de crédito com 400 colaboradores

Cenário: assistente interno que responde sobre normativos, produtos e procedimentos (RAG sobre a base documental), mais triagem de documentos de crédito.

- **Modelo:** um LLM de 70B em FP8 (cerca de 70 GB de pesos) ou um modelo menor de 30B quando a qualidade for suficiente nos testes.
- **Concorrência:** com 400 colaboradores, o número de requisições simultâneas costuma ser uma fração disso; a medição real no piloto define se uma GPU basta.
- **Configuração inicial:** servidor com 2 GPUs de 96 GB (uma para o LLM, outra para embeddings, reranker e OCR), 512 GB de RAM, NVMe para o banco vetorial e rede 25 GbE segmentada.
- **Ambiente de laboratório:** uma [workstation para IA sob medida](https://workstations.tyar.com.br/) para a equipe validar modelos e prompts antes de ir para produção.

## O que muda no projeto por ser uma instituição financeira?

Além do dimensionamento, quatro pontos costumam pesar mais do que em outros setores:

1. **Isolamento.** O servidor de IA fica em um segmento próprio, sem rota para ambientes Pix ou STR, com acesso administrativo por MFA. Em casos mais restritos, a opção é [LLM offline em rede isolada (air-gapped)](https://blog.tyar.com.br/llm-offline-air-gapped-ia-em-rede-isolada/).
2. **Trilhas de auditoria.** Registrar quem perguntou o quê, qual modelo e versão respondeu e quais documentos foram recuperados. Isso exige storage com retenção definida, não apenas disco local.
3. **Disponibilidade.** Se o assistente entra em um processo de atendimento, ele vira serviço relevante para continuidade. Fontes redundantes, peças de reposição e pelo menos dois nós entram no projeto; veja [alta disponibilidade para LLM on-premise](https://blog.tyar.com.br/alta-disponibilidade-llm-on-premise-redundancia/).
4. **Proteção dos dados em uso.** Para cargas com dados muito sensíveis ou ambientes compartilhados, a [computação confidencial em GPU](https://blog.tyar.com.br/confidential-computing-gpu-para-ia-on-premise/) adiciona criptografia da memória durante o processamento.

## Erros comuns

- **Tratar o piloto como produção.** Uma GPU sem redundância serve para validar; para um processo de atendimento, ela vira ponto único de falha.
- **Dimensionar só pelos pesos do modelo.** Documentos longos de crédito consomem muito cache de contexto; a VRAM acaba antes do esperado.
- **Esquecer os logs.** Sem trilha de auditoria com retenção, o projeto não acompanha a exigência de rastreabilidade da 5.274.
- **Colocar a IA na mesma rede dos sistemas críticos.** Segmentação é requisito, não detalhe de implantação.
- **Usar GPU para tudo.** Modelos de fraude e crédito tabulares geralmente rodam bem em CPU; a GPU vai para LLM, visão e embeddings.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations para IA, com mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues. A consultoria parte do caso de uso (documentos, chatbot, código), do número de usuários e das exigências de isolamento e disponibilidade da instituição para definir GPUs, memória, storage e rede, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e os [Servidores](https://tyar.com.br/produtos/servidores) da Tyar.

---

**Fontes:**

- [Resolução CMN nº 4.893/2021 (texto consolidado) – LegisWeb](https://www.legisweb.com.br/legislacao/?id=455252)
- [Resolução CMN nº 5.274/2025 – LegisWeb](https://www.legisweb.com.br/legislacao/?id=488277)
- [Finsiders Brasil – IA no setor financeiro cresce, mostra pesquisa do BC](https://finsidersbrasil.com.br/ia/ia-no-setor-financeiro-cresce-mostra-pesquisa-do-bc/)
- [Revista Oeste – Banco Central planeja regulamentação gradual da IA no setor financeiro](https://www.revistaoeste.com/economia/banco-central-planeja-regulamentacao-gradual-da-ia-no-setor-financeiro/)
- [EY – Nova resolução do BC e adoção da IA exigem gestão eficiente de dados](https://www.ey.com/pt_br/newsroom/2026/08/nova-resolucao-bc-adocao-ia-exigem-gestao-eficiente-dados-instituicoes-financeiras)
- [NVIDIA – RTX PRO 6000 Blackwell Workstation Edition](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/)
- [NVIDIA – H200 Tensor Core GPU](https://www.nvidia.com/en-us/data-center/h200/)
