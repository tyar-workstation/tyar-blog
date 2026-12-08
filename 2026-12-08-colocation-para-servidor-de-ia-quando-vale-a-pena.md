---
title: "Colocation para servidor de IA: quando vale e o que exigir"
slug: "colocation-para-servidor-de-ia-quando-vale-a-pena"
description: "Colocation para servidor de IA: quando compensa frente à sala própria, quantos kW por rack pedir, Tier, refrigeração líquida e o que colocar no contrato."
date: "2026-12-08"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["colocation para IA", "data center para IA", "kW por rack", "refrigeração líquida", "Tier III", "DGX B200", "CDU"]
focus_keyword: "colocation para servidor de IA"
link_terms: ["colocation para IA", "colocation para servidor de IA", "data center de terceiros para IA"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quando vale a pena colocar um servidor de IA em colocation?"
    a: "Quando a sala própria não entrega a energia, a refrigeração ou a redundância que o servidor exige. Um DGX B200 consome até 14,3 kW, enquanto a densidade média dos racks em data centers fica abaixo de 8 kW. Se adequar o CPD sai caro ou demora, o colocation resolve sem abrir mão de ter o hardware próprio."
  - q: "Quantos kW por rack devo pedir ao provedor de colocation?"
    a: "Some o consumo máximo de ficha técnica de todos os servidores do rack e acrescente margem de expansão. Um DGX H100/H200 consome até 10,2 kW e um DGX B200 até 14,3 kW; quatro DGX H100 no mesmo rack somam 40,8 kW. Peça a densidade por escrito, com a condição de refrigeração em que ela é garantida."
  - q: "Colocation Tier III é suficiente para IA?"
    a: "Para a maioria dos projetos de inferência em produção, sim. O Tier III tem meta de 99,982% de disponibilidade (cerca de 1,6 hora de parada por ano) e permite manutenção sem desligar a carga. Tier I e II exigem parada para manutenção programada e não são indicados para cargas críticas."
  - q: "Colocation tem o mesmo efeito de LGPD que manter o servidor na empresa?"
    a: "O hardware e os dados continuam sendo da empresa e, num data center no Brasil, não há transferência internacional de dados. Mas o provedor tem acesso físico ao equipamento, então o contrato deve tratar controle de acesso, registros e responsabilidades de segurança."
---

# Colocation para servidor de IA: quando vale a pena e o que exigir

Colocation para servidor de IA vale a pena quando a empresa quer ter o próprio hardware de GPU, mas a sala de servidores não entrega a energia, a refrigeração ou a redundância que ele exige. Um único NVIDIA DGX B200 consome até 14,3 kW, quase o dobro da densidade média de um rack em data center, que segundo o Uptime Institute ainda fica abaixo de 8 kW. Nesse cenário, alugar espaço, energia e refrigeração num data center preparado costuma ser mais rápido e previsível do que reformar o CPD.

Este artigo detalha um dos capítulos do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- No colocation, o servidor é seu; o data center fornece espaço, energia, refrigeração, conectividade e segurança física.
- Faz sentido quando a carga passa da capacidade da sala própria: um DGX B200 sozinho pede 14,3 kW e pesa até 142,4 kg.
- Peça a densidade por rack **por escrito e com a condição de refrigeração** que a garante, não só um número de kW.
- Para produção, prefira Tier III: 99,982% de meta de disponibilidade e manutenção sem parada.
- Racks de IA estão saindo da faixa de 40–100 kW para 100–250 kW (Vertiv); confirme se o provedor suporta refrigeração líquida antes de assinar.

## O que é colocation e como difere de GPU na nuvem?

No colocation, a empresa compra o servidor e o instala num data center de terceiros, pagando pelo espaço (rack, meio rack ou gaiola), pela energia contratada em kW e pelos serviços de conectividade. É diferente da GPU na nuvem, em que se aluga capacidade por hora sem possuir o hardware.

| Modelo | Hardware | Infraestrutura física | Custo típico | Melhor para |
|---|---|---|---|---|
| Sala própria (on-premise) | Próprio | Própria | Capex do servidor + adequação da sala | Cargas que cabem no CPD atual |
| Colocation | Próprio | Do provedor | Capex do servidor + mensalidade de espaço e energia | Alta densidade sem reformar o CPD |
| GPU na nuvem | Alugado | Do provedor | Opex por hora | Picos, testes e uso esporádico |

A comparação de custo entre comprar e alugar GPU, com cálculo de ponto de equilíbrio, está em [GPU na nuvem ou servidor próprio para IA: TCO](https://blog.tyar.com.br/gpu-na-nuvem-ou-servidor-proprio-para-ia-tco/). O colocation entra nessa conta como um terceiro caminho: mantém a lógica de compra do hardware, mas troca o custo de adequar a sala por uma mensalidade.

## Quando o colocation vale mais que a sala própria?

O gatilho quase sempre é físico. Alguns sinais claros:

- **A energia do rack não fecha.** Um DGX H100/H200 consome até 10,2 kW; o DGX B200, até 14,3 kW. Quatro DGX H100 por rack, a densidade de referência da NVIDIA, somam 40,8 kW.
- **O ar-condicionado não tem capacidade nem redundância.** Cada 14,3 kW viram cerca de 48.800 BTU/h de calor contínuo. As contas estão em [energia e refrigeração para servidor com GPU](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/).
- **O piso não suporta o peso.** O DGX B200 pesa até 142,4 kg em 10U; vários por rack exigem laje e piso elevado dimensionados.
- **Não há nobreak, gerador nem dois ramais de energia** para uma carga que não pode cair.
- **O prazo é curto.** Uma reforma elétrica e de climatização envolve projeto, obra e comissionamento; num data center com posição de alta densidade disponível, o servidor só precisa ser instalado.

Por outro lado, a sala própria continua sendo a melhor opção quando a carga é moderada. Um servidor com 2 a 4 GPUs PCIe para inferência ou RAG costuma caber num rack corporativo bem ventilado, e uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma ou duas GPUs pode ficar no próprio escritório, sem contrato de data center.

## Quantos kW por rack pedir?

Some o consumo máximo de ficha técnica de cada servidor (não a potência nominal das fontes) e acrescente margem para crescer. Exemplos:

| Configuração no rack | Consumo máximo | Comentário |
|---|---|---|
| 1 servidor com 4 GPUs PCIe de 600 W | 2,4 kW só nas GPUs, mais CPU, RAM e discos | Cabe em rack convencional |
| 1 × DGX H100/H200 | 10,2 kW | Já passa da média de rack (< 8 kW) |
| 1 × DGX B200 | 14,3 kW | Pede posição de alta densidade |
| 4 × DGX H100/H200 | 40,8 kW | Exige contenção de corredor ou trocador na porta |
| Rack inteiro tipo GB200 NVL72 | 125 a 135 kW | Só com refrigeração líquida direct-to-chip |

O mercado está se movendo rápido nessa direção. A Ascenty, ao anunciar em 2026 um investimento de US$ 1,2 bilhão em quatro estruturas de alta densidade em São Paulo, comparou um rack de nuvem tradicional, de cerca de 8 kW, com o novo campus de Sumaré, projetado para IA, onde o mínimo será de 60 kW por rack, com refrigeração líquida direct-to-chip. A entrega está prevista para o terceiro trimestre de 2027, ou seja: nem todo data center brasileiro tem hoje posições de dezenas de kW disponíveis, e é preciso confirmar a capacidade real no site escolhido.

## Que nível de Tier escolher?

A classificação do Uptime Institute descreve a infraestrutura do prédio, não do seu servidor:

| Tier | Meta de disponibilidade | Parada estimada por ano | Manutenção |
|---|---|---|---|
| I | 99,671% | ~28,8 h | Exige parada |
| II | 99,741% | ~22,7 h | Exige parada |
| III | 99,982% | ~1,6 h | Sem parada (concurrently maintainable) |
| IV | 99,995% | ~26 min | Sem parada, com sistemas fisicamente isolados |

Para inferência em produção (chatbot interno, RAG, copiloto de código), Tier III é o ponto de partida sensato. Para treinamento que pode ser retomado a partir de checkpoints, Tier inferior pode ser aceitável se o preço compensar. Lembre que a redundância do prédio só ajuda se o servidor tiver fontes redundantes ligadas a dois circuitos independentes.

## Refrigeração líquida: o que perguntar ao provedor?

Quando a densidade passa do que o ar resolve, entra a refrigeração líquida, e aqui está a maior armadilha dos contratos. Como resume um texto técnico da Schneider Electric, um número de densidade de rack só é útil junto com as condições em que a refrigeração consegue entregá-lo. Peça por escrito:

- Temperaturas de suprimento e retorno do líquido, vazão e limites de pressão.
- Quanto do calor sai pelo líquido e quanto continua indo para o ar da sala (o direct-to-chip retira mais de 70% do calor do rack, segundo a Vertiv; o resto ainda precisa de ar).
- Quem é dono e responsável por CDU, manifolds, mangueiras, monitoramento do fluido e resposta a vazamentos.
- O que acontece em alarme: fechamento de válvula, desligamento da carga, isolamento de um rack sem afetar os vizinhos.
- Uma definição mensurável de falha do serviço de refrigeração no SLA (temperatura, vazão, pressão e tempo fora da faixa).

Se o equipamento usa trocador de calor na porta do rack, confirme que o ar da sala consegue assumir 100% da carga enquanto o trocador está em manutenção, ponto destacado pela Vertiv.

## Checklist do contrato de colocation para IA

1. **Energia:** kW contratados por rack, se há cobrança por consumo medido ou por capacidade reservada, redundância (A+B) e autonomia de nobreak e gerador.
2. **Densidade e expansão:** direito de crescer no mesmo corredor sem migrar de sala.
3. **Rede:** operadoras disponíveis, portas de 100/400 GbE e cross-connects para outros sites; veja [rede para servidor de IA](https://blog.tyar.com.br/rede-para-servidor-de-ia-nics-e-banda-por-gpu/).
4. **Acesso e mãos remotas:** horário de acesso da sua equipe, custo do serviço de remote hands e tempo de resposta.
5. **Segurança e dados:** controle de acesso físico, registros de entrada e cláusulas de confidencialidade. Num data center no Brasil não há transferência internacional, mas o provedor tem acesso físico ao equipamento, ponto a tratar no contrato, como discutimos em [LLM on-premise e LGPD](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).
6. **Aceite:** reserve janela para o burn-in das GPUs no próprio site antes de colocar em produção, conforme o roteiro de [teste de aceitação de servidor de IA](https://blog.tyar.com.br/teste-de-aceitacao-servidor-de-ia-burn-in-gpu/).

## Erros comuns

- **Contratar pela potência média, não pela máxima.** Um servidor de GPU em treinamento opera perto do limite por dias; o disjuntor do rack precisa suportar o pico.
- **Aceitar "alta densidade" sem número.** Muitos sites anunciam alta densidade sem especificar kW por rack nem condições.
- **Esquecer o peso.** Quatro DGX B200 somam cerca de 570 kg só em servidores, antes do rack, PDUs e cabos.
- **Ignorar a logística.** Docas, elevadores e corredores precisam comportar a entrega de equipamentos de 140 kg.
- **Não prever monitoramento remoto.** Sem BMC acessível e telemetria de GPU, cada problema vira uma visita ao data center.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU e clusters para IA, partindo do consumo, da carga térmica e do ambiente onde o equipamento vai operar, seja a sala da empresa ou um data center de terceiros. São mais de 25 anos de experiência, mais de 3.600 projetos e consultoria desde o primeiro contato.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [clusters de GPU](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [NVIDIA DGX B200 – especificações](https://www.nvidia.com/en-us/data-center/dgx-b200/)
- [NVIDIA DGX B200 User Guide – introdução e especificações](https://docs.nvidia.com/dgx/dgxb200-user-guide/introduction-to-dgxb200.html)
- [NVIDIA DGX H100/H200 User Guide – introdução e especificações](https://docs.nvidia.com/dgx/dgxh100-user-guide/introduction-to-dgxh100.html)
- [NVIDIA DGX SuperPOD – Planning a Data Center Deployment](https://docs.nvidia.com/dgx-superpod/design-guides/dgx-superpod-data-center-design-h100/latest/planning.html)
- [Upsite – Data Center Trends (Uptime Institute Global Data Center Survey 2024)](https://www.upsite.com/blog/data-center-trends-rack-density-rises-while-pue-and-outage-frequency-remain-flat/)
- [Vertiv – Transforming colocation facilities to meet demand for AI compute (white paper)](https://www.vertiv.com/495e4c/globalassets/documents/white-papers/transforming-colocation-facilities-to-meet-demand-for-ai-compute_white-paper_english.pdf)
- [Schneider Electric – AI colocation cooling: how neoclouds specify liquid-cooled multi-tenant capacity](https://blog.se.com/datacenter/2026/10/29/ai-colocation-cooling-how-us-neoclouds-specify-liquid-cooled-multi-tenant-capacity/)
- [TechTarget – What data center Tier levels can and cannot tell you about uptime](https://www.techtarget.com/searchdatacenter/tip/What-data-center-Tier-levels-can-and-cannot-tell-you-about-uptime)
- [Bloomberg Línea – Ascenty investe US$ 1,2 bilhão para avançar em data centers para IA no Brasil](https://www.bloomberglinea.com.br/tech/ascenty-investe-us-12-bilhao-para-avancar-em-data-centers-para-ia-no-brasil/)
- [Supermicro SuperCluster GB200 NVL72 – datasheet](https://www.supermicro.com/datasheet/datasheet_SuperCluster_GB200_NVL72.pdf)
