---
title: "IA para escritórios de advocacia on-premise: hardware e sigilo"
slug: "ia-para-escritorios-de-advocacia-on-premise-hardware"
description: "Que servidor e GPU usar para rodar IA generativa no escritório de advocacia sem expor dados de clientes, com base na Recomendação 001/2024 da OAB e LGPD."
date: "2026-12-17"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["IA para advogados", "IA jurídica", "Recomendação 001/2024 OAB", "sigilo profissional", "LLM on-premise", "contexto longo", "Qwen"]
focus_keyword: "IA para escritórios de advocacia"
link_terms: ["IA para escritórios de advocacia", "IA jurídica on-premise", "Recomendação 001/2024 da OAB"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "A OAB proíbe o uso de IA generativa por advogados?"
    a: "Não. A Recomendação n. 001/2024 do Conselho Federal da OAB orienta o uso: pede diligência na escolha da ferramenta, zelo pelo sigilo dos dados, observância da LGPD, supervisão humana e consentimento escrito do cliente."
  - q: "Por que rodar a IA em servidor próprio no escritório?"
    a: "Porque peças, contratos e dados de clientes não saem da rede do escritório. A recomendação da OAB pede cuidado com ferramentas que usam os dados enviados para treinamento; com o modelo on-premise, esse risco não existe."
  - q: "Qual GPU preciso para rodar um LLM de 27B no escritório?"
    a: "Segundo o guia do vLLM, o Qwen3.6-27B roda em uma GPU de 24 GB com quantização INT4, em uma GPU de 40 GB em FP8 e em 1 H200 ou 2 H100 em BF16. Para contexto longo e vários usuários, sobra de VRAM para o KV cache faz diferença."
  - q: "Usar IA on-premise dispensa o consentimento do cliente?"
    a: "Não. A recomendação da OAB pede que o uso de IA seja formalizado ao cliente antes de começar, por documento escrito assinado, independentemente de onde o modelo roda."
---

# IA para escritórios de advocacia on-premise: hardware e sigilo

Um escritório de advocacia pode rodar IA generativa on-premise com um servidor ou workstation de 1 a 2 GPUs: um modelo aberto de cerca de 27 bilhões de parâmetros cabe em uma GPU de 24 GB quantizado em INT4 ou em uma de 40 GB em FP8, e a VRAM restante sustenta o contexto longo que peças e processos exigem. Manter o modelo dentro da rede atende a principal preocupação da Recomendação n. 001/2024 da OAB: o sigilo dos dados do cliente.

## Resumo rápido

- A **Recomendação n. 001/2024 do CFOAB** pede diligência na escolha da IA, zelo pelo sigilo, observância da LGPD, supervisão humana e consentimento escrito do cliente.
- Com o modelo **on-premise**, contratos, peças e dados de clientes não são enviados a terceiros nem usados para treinar sistemas externos.
- Trabalho jurídico pede **contexto longo**: a VRAM que sobra depois dos pesos vira KV cache, e é ela que define quantas páginas e quantos advogados o servidor atende ao mesmo tempo.
- Modelos recentes como **Qwen3.6-27B** (262 mil tokens de contexto nativo) rodam em uma única GPU com quantização.
- O hardware não substitui a revisão: a OAB exige que toda saída da IA seja revisada pelo advogado.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## O que a OAB diz sobre IA generativa na advocacia?

O Conselho Pleno do Conselho Federal da OAB aprovou por unanimidade, em 11/11/2024, a Recomendação n. 001/2024, que "apresenta diretrizes para orientar o uso de Inteligência Artificial generativa na Prática Jurídica". Não é uma norma com sanção, mas é a referência ética para o tema. Os pontos que afetam a escolha da infraestrutura são estes:

| Item | O que diz | Impacto na infraestrutura |
|---|---|---|
| 2.1 | O advogado "deve zelar pela confidencialidade e sigilo profissional dos dados apresentados" | Quanto menos terceiros tocam os dados, menor o risco |
| 2.2 | "É necessária diligência na escolha do sistema de IA" e é preciso "possibilitar a não utilização dos dados fornecidos para treinamento" | Modelo próprio elimina o risco de os dados treinarem sistemas externos |
| 2.5 | "Deve ser sempre observada a Lei 13709/2018, antes de inserir dados confidenciais em ferramentas de IA" | Controle de acesso, registro e segurança previstos na LGPD |
| 3.1 e 3.7 | Sem julgamento profissional "sem supervisão humana"; revisar "integralmente todas as saídas geradas pela IA" | A IA é ferramenta de apoio; o fluxo precisa prever revisão |
| 4.1.1 e 4.3.1 | Formalizar o uso ao cliente previamente, com consentimento por documento assinado | Vale para qualquer arquitetura, inclusive on-premise |

A recomendação também lembra que ferramentas de IA "podem utilizar informações compartilhadas em seus sistemas para treinamento". Esse é o argumento central para levar o modelo para dentro do escritório. A análise da LGPD para dados sensíveis está em [LLM on-premise e LGPD](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

## Quais tarefas jurídicas a IA on-premise atende?

| Tarefa | Como funciona | Recurso que mais pesa |
|---|---|---|
| Resumo de processos e petições | LLM lê o documento inteiro | Contexto longo (VRAM para KV cache) |
| Revisão e comparação de contratos | LLM com cláusulas-modelo | Contexto longo |
| Busca em jurisprudência e acervo interno | RAG: banco vetorial + LLM | RAM, storage e VRAM |
| Minutas de peças a partir de modelos | LLM com modelos do escritório | VRAM e banda de memória |
| Transcrição de audiências e reuniões | Modelo de fala para texto | GPU de porte médio |

Para pesquisa no acervo interno de peças e pareceres, a arquitetura de [RAG na empresa](https://blog.tyar.com.br/rag-na-empresa-infraestrutura-necessaria/) evita colocar milhares de documentos no contexto. Para leitura de PDFs digitalizados, OCR e extração, os detalhes estão em [análise de documentos com IA on-premise](https://blog.tyar.com.br/analise-de-documentos-com-ia-on-premise-hardware/).

## Quanta GPU um escritório precisa?

O ponto de partida é o modelo. Os guias oficiais do vLLM, motor de inferência mais usado para servir LLMs on-premise, publicam os requisitos de dois modelos abertos recentes que servem bem a trabalho de texto em português:

| Modelo | Arquitetura | Contexto nativo | Hardware indicado pelo vLLM |
|---|---|---|---|
| Qwen3.6-27B | Denso, 27B | 262.144 tokens (até ~1 milhão com extensão) | BF16: 1x H200 ou 2x H100 · FP8: 1 GPU de 40 GB (H100, H200, L40S) · INT4: 1 GPU de 24 GB · NVFP4: 1 GPU Blackwell |
| Qwen4-35B-A3B | MoE, 35B totais e 3B ativos | 1 milhão de tokens | Checkpoint FP8: modelo de 39,7 GB na GPU + tabela de 20,5 GB na RAM do servidor; 1 B300 gera 514 tokens/s em uma requisição |

Dois detalhes desses números importam para o escritório:

- **Contexto longo custa VRAM.** No Qwen4-35B-A3B, o vLLM mantém KV cache só nas camadas de atenção esparsa e o grava em NVFP4: são 8 GiB por contexto de 1 milhão de tokens, contra 80 GiB se todas as 40 camadas usassem atenção completa em BF16. Em modelos sem esse tipo de otimização, documentos longos esgotam a VRAM rápido. O mecanismo está explicado em [KV cache e contexto longo](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).
- **RAM do servidor também conta.** A tabela de N-gramas do Qwen4-35B-A3B fica na memória do host, não na GPU. Servidor de IA com pouca RAM limita os modelos que você consegue rodar.

### Exemplos de dimensionamento

Os cenários abaixo combinam os requisitos publicados pelo vLLM com a prática de reservar VRAM para contexto e usuários simultâneos. São pontos de partida.

| Porte | Uso típico | Configuração sugerida |
|---|---|---|
| Escritório pequeno (até ~10 advogados) | Resumos, minutas, revisão de contratos | Workstation ou servidor torre com 1 GPU de 32 a 48 GB, modelo de ~27B em INT4 ou FP8, 128 GB de RAM |
| Escritório médio | Vários usuários, RAG no acervo, transcrição | Servidor com 1 a 2 GPUs de 96 GB (ex.: RTX PRO 6000 Blackwell), 256 GB+ de RAM, storage NVMe |
| Escritório grande ou departamento jurídico | Muitos usuários, contexto de centenas de milhares de tokens, vários modelos | Servidor com 2 a 4 GPUs de datacenter, rede de 25 GbE ou mais, storage central com backup |

Para uma estimativa de usuários simultâneos por GPU, veja [quantos usuários um chatbot interno atende por GPU](https://blog.tyar.com.br/chatbot-interno-com-ia-quantos-usuarios-por-gpu/). Em escritórios menores, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU profissional de 48 a 96 GB costuma resolver sem exigir sala de servidores.

## Como manter o sigilo na prática?

Rodar on-premise resolve onde o dado fica, mas não resolve sozinho quem pode vê-lo. Para cumprir os itens 2.1 e 2.5 da recomendação e a LGPD:

1. **Servidor em rede segregada**, sem acesso direto da internet, com a interface de chat publicada só na rede interna ou via VPN.
2. **Autenticação integrada** ao diretório do escritório e permissões por cliente ou área no RAG, para que um advogado não recupere documentos de casos aos quais não tem acesso.
3. **Logs de uso** (quem consultou o quê e quando), guardados com a mesma política de retenção dos demais sistemas.
4. **Criptografia de disco** no servidor e no backup, já que o acervo indexado contém cópias de documentos sigilosos.
5. **Modelo e ferramentas sem telemetria** externa: verifique as configurações da interface de chat e do motor de inferência.

## Erros comuns

1. **Comprar a GPU pelo tamanho do modelo e esquecer o contexto.** O modelo de 27B cabe em 24 GB quantizado, mas um processo longo com vários usuários pede bem mais VRAM.
2. **Colocar todo o acervo no prompt.** Para milhares de documentos, RAG é mais barato e mais preciso que contexto gigante.
3. **Achar que on-premise dispensa o cliente.** A recomendação exige consentimento escrito para uso de IA, onde quer que o modelo rode.
4. **Liberar a saída da IA sem revisão.** O item 3.7 pede revisão integral antes de qualquer protocolo.
5. **Ignorar a licença do modelo.** Cada modelo aberto tem termos próprios; confira antes de colocar em produção.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a workstations e servidores com GPU para IA, com mais de 25 anos de experiência e mais de 3.600 projetos. Dimensionamos o hardware pelo modelo, pelo tamanho dos documentos e pelo número de advogados que vão usar a IA, com os dados mantidos dentro do escritório. Conheça as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores de alta performance](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [CFOAB – Recomendação n. 001/2024 (texto integral, PDF)](https://s.oab.org.br/arquivos/2024/11/80a03f8d-e4cb-4bac-a3ea-357009f77d3f.pdf)
- [OAB – Confira versão final da recomendação do CFOAB sobre o uso de IA na prática jurídica](https://www.oab.org.br/noticia/62711)
- [Lei 13.709/2018 (LGPD) – texto compilado, Planalto](https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm)
- [vLLM Recipes – Qwen3.6-27B](https://recipes.vllm.ai/Qwen/Qwen3.6-27B)
- [vLLM Blog – Qwen4-35B-A3B on vLLM: Day-0 Support](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)
