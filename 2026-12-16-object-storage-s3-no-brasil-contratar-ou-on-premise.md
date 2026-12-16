---
title: "Object storage S3 no Brasil: contratar ou ter on-premise?"
slug: "object-storage-s3-no-brasil-contratar-ou-on-premise"
description: "Onde contratar object storage S3 com dados no Brasil, quanto custa por TB, egress, LGPD e quando vale montar um storage de objetos on-premise próprio."
date: "2026-12-16"
author: "Equipe Tyar"
category: "Decisão de compra"
tags: ["object storage S3 Brasil", "object storage empresarial", "região São Paulo", "egress", "LGPD transferência internacional", "MinIO", "storage on-premise"]
focus_keyword: "object storage S3 Brasil"
link_terms: ["object storage S3 no Brasil", "contratar object storage", "custo de egress"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/storage"
faq:
  - q: "Existe object storage compatível com S3 com dados armazenados no Brasil?"
    a: "Sim. Há provedores nacionais que declaram data centers no Brasil e cobram em reais (a Locaweb anuncia R$ 0,30 por GB/mês, com egress gratuito, em São Paulo), nuvens globais com região em São Paulo, como AWS e Akamai, e a opção de montar um storage de objetos próprio com software compatível com S3."
  - q: "Quanto custa guardar 1 TB em object storage na região de São Paulo?"
    a: "Pelos preços públicos consultados em dezembro de 2026, cerca de US$ 40,50 por TB/mês no Amazon S3 Standard em São Paulo, US$ 20 por TB/mês na Akamai e R$ 300 por TB/mês na Locaweb. Transferência de saída e requisições podem ser cobradas à parte, conforme o provedor."
  - q: "Guardar dados em um bucket fora do Brasil é transferência internacional pela LGPD?"
    a: "Sim. Armazenamento em nuvem com servidores no exterior é exemplo típico de transferência internacional. Desde 23 de agosto de 2025, ela precisa de um mecanismo previsto na Resolução CD/ANPD 19/2024, como as cláusulas-padrão contratuais."
  - q: "Quando vale a pena ter object storage on-premise?"
    a: "Quando o volume é grande e estável, os dados são lidos com frequência (backup com restauração, IA, mídia) e a empresa precisa de restauração na velocidade da rede local. Nesses casos, a mensalidade por TB somada a egress tende a superar o custo do hardware em poucos anos."
---

# Object storage S3 no Brasil: contratar ou ter on-premise?

Dá para ter object storage S3 com dados no Brasil de três formas: contratar um provedor nacional que cobra em reais, usar a região São Paulo de uma nuvem global ou montar um storage de objetos próprio, compatível com a API S3. Contratar compensa para volumes pequenos ou que crescem de forma imprevisível; on-premise compensa quando o volume passa de dezenas de terabytes, os dados são lidos com frequência e o custo de saída (egress) ou a velocidade de restauração pesam.

## Resumo rápido

- Provedores nacionais já vendem object storage compatível com S3 em reais e com dados em São Paulo; a Locaweb anuncia R$ 0,30/GB/mês e egress gratuito.
- Nas nuvens globais, a região São Paulo costuma ser mais cara que os EUA: o S3 Standard aparece a US$ 0,0405/GB/mês em São Paulo contra US$ 0,023 na Virgínia.
- Bucket fora do Brasil é transferência internacional de dados: desde agosto de 2025, exige cláusulas-padrão da ANPD ou outro mecanismo da Resolução 19/2024.
- O preço por TB é só uma parte da conta: egress, requisições, retenção imutável e restauração mudam o resultado.
- On-premise, a capacidade útil depende do erasure coding: em 16 discos com EC:4, 75% do bruto fica utilizável.

## Quais são as opções de object storage S3 com dados no Brasil?

| Opção | Exemplo verificado | Moeda | Onde ficam os dados | Ponto de atenção |
|---|---|---|---|---|
| Provedor nacional | Locaweb Object Storage | Reais | Data centers em São Paulo | Confirmar suporte a Object Lock se for alvo de backup |
| Provedor nacional | Magalu Cloud Object Storage | Reais | "Hospedado integralmente no Brasil" | Preço só na calculadora do site |
| Nuvem global, região SP | Amazon S3 (sa-east-1) | Dólar | São Paulo | Mais caro que regiões dos EUA; egress cobrado |
| Nuvem global, região SP | Akamai Object Storage | Dólar | São Paulo | Franquia de transferência por conta |
| On-premise | MinIO, Ceph RGW, storages com API S3 | Compra em reais (CapEx) | Na empresa ou em colocation | Exige dimensionamento, energia e operação |

Pagar em reais não garante que o dado esteja no Brasil, como vimos no caso de GPUs em [alugar GPU no Brasil em reais ou comprar servidor](https://blog.tyar.com.br/alugar-gpu-no-brasil-em-reais-ou-comprar-servidor/). Para object storage, a pergunta é a mesma: em que cidade e data center o bucket fica, e se isso está no contrato.

## Quanto custa por TB em cada opção?

Preços públicos consultados em dezembro de 2026, apenas armazenamento (sem impostos, requisições ou saída de dados):

| Provedor | Preço publicado | Equivalente por TB/mês | Saída de dados (egress) |
|---|---|---|---|
| Amazon S3 Standard, São Paulo | US$ 0,0405/GB | ~US$ 40,50 | Cobrado por GB |
| Amazon S3 Standard, Virgínia (referência) | US$ 0,023/GB | ~US$ 23,00 | US$ 0,09/GB nos primeiros 10 TB |
| Akamai Object Storage | US$ 0,02/GB (plano base US$ 5 com 250 GB) | ~US$ 20,00 | 1 TB/mês incluído; excedente em São Paulo a US$ 0,007/GB |
| Locaweb Object Storage | R$ 0,30/GB | R$ 300 | Gratuito; requisições sem custo |

Três observações que costumam ficar fora da cotação:

- **Egress pode valer mais que o armazenamento.** Em um restore completo de 50 TB, a saída de dados é cobrada em provedores que tarifam egress. Em 2020, a própria AWS reduziu em 40% o egress de São Paulo, que ficou em US$ 0,15/GB na primeira faixa; confira a tabela atual antes de fechar a conta.
- **Requisições somam.** No S3 de São Paulo, gravações custam US$ 0,007 por mil; backup com muitos objetos pequenos multiplica esse item.
- **Dólar no contrato.** Preço em dólar muda o custo mensal com o câmbio e, na contratação direta do exterior, atrai os impostos de importação de serviço.

## O que a LGPD muda nessa decisão?

A Resolução CD/ANPD 19/2024, de 23 de agosto de 2024, regulamentou a transferência internacional de dados pessoais. O prazo de um ano para incorporar as cláusulas-padrão contratuais terminou em 23 de agosto de 2025, e análises jurídicas citam "armazenamento em nuvem com servidores localizados no exterior" como exemplo típico de transferência internacional.

Em fevereiro de 2026, o presidente da ANPD afirmou que empresas que enviam dados ao exterior sem um mecanismo previsto "podem ser alvo de fiscalização e sanções". Na prática:

- Bucket no Brasil (região São Paulo, provedor nacional ou on-premise) elimina essa camada de conformidade para o armazenamento.
- Bucket no exterior exige cláusulas-padrão sem modificação, decisão de adequação (até agora, apenas a União Europeia foi reconhecida) ou outro mecanismo da resolução.
- Réplicas e backups contam: um bucket em São Paulo replicado para outra região fora do país volta a ser transferência internacional.

O raciocínio é o mesmo que detalhamos para IA em [LLM on-premise e LGPD](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

## Quando contratar e quando ter on-premise?

| Cenário | Melhor caminho |
|---|---|
| Até alguns TB, crescimento incerto | Contratar (nacional ou região SP) |
| Cópia offsite de backup, raramente restaurada | Contratar, de preferência sem egress ou com franquia |
| Dezenas a centenas de TB, estáveis | On-premise |
| Restauração rápida após ransomware | On-premise na rede local + cópia externa |
| Datasets de IA, mídia e vídeo lidos o tempo todo | On-premise |
| Dados pessoais sensíveis com exigência de localização | On-premise ou provedor com data center no Brasil em contrato |

A estratégia mais comum em empresas médias é híbrida: um object storage próprio como primeira cópia, com restauração na velocidade da LAN, e um bucket contratado no Brasil como cópia fora do site, o que atende à regra 3-2-1. Montamos o passo a passo da camada local em [armazenamento de objetos imutável com S3 Object Lock on-premise](https://blog.tyar.com.br/storage-de-objetos-s3-on-premise-com-object-lock/) e a lógica de defesa em [backup imutável contra ransomware](https://blog.tyar.com.br/backup-imutavel-storage-contra-ransomware/).

## Como fazer a conta de ponto de equilíbrio

A fórmula é a mesma do nosso guia de [servidor próprio ou nuvem: como calcular o TCO](https://blog.tyar.com.br/servidor-proprio-ou-nuvem-como-calcular-tco/):

**Meses para empatar = investimento no storage ÷ (mensalidade contratada − custo mensal de operar o próprio)**

Exemplo com 100 TB úteis, usando o preço público da Locaweb (R$ 0,30/GB):

1. **Mensalidade contratada:** 100.000 GB × R$ 0,30 = R$ 30 mil por mês, ou R$ 1,8 milhão em 5 anos, sem crescimento.
2. **Capacidade bruta on-premise:** com erasure coding EC:4 em conjuntos de 16 discos, 75% fica utilizável; 100 TB úteis pedem cerca de 134 TB brutos, mais folga para crescimento.
3. **Custo mensal do próprio:** energia, espaço ou colocation, suporte e substituição de discos.
4. **Investimento:** nós, discos, rede e software, cotados em reais.

Se o investimento dividido pela diferença mensal der menos que a vida útil do equipamento, o on-premise compensa. Lembre também que o hardware comprado entra em [depreciação de servidores e computadores](https://blog.tyar.com.br/depreciacao-de-servidores-e-computadores-taxa-e-vida-util/), o que muda o efeito no resultado contábil. Em um provedor da região SP cobrado em dólar, refaça a conta com o câmbio do dia e some egress e requisições.

O mesmo cuidado vale para as máquinas que consomem esses dados: equipes de vídeo, CAD ou IA que leem do object storage o dia todo se beneficiam de uma [workstation sob medida para cada fluxo de trabalho](https://workstations.tyar.com.br/), com rede compatível com a vazão do storage.

## Erros comuns

- **Comparar só o preço por GB.** Restore, egress e requisições podem dobrar a fatura em meses de incidente.
- **Não perguntar onde fica o bucket.** Faturamento em reais e data center no Brasil são coisas diferentes; peça a localização no contrato.
- **Esquecer réplicas.** Replicação automática para outra região pode levar dados para fora do país.
- **Assumir Object Lock.** Compatível com S3 não significa suportar Object Lock em modo compliance. Confirme antes de usar como alvo de backup imutável.
- **Dimensionar on-premise sem paridade.** Capacidade bruta não é útil; calcule o erasure coding e a folga de crescimento.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a storages e servidores para empresas de todos os portes no Brasil, com mais de 25 anos de experiência, mais de 3.600 projetos e mais de 4.000 consultorias. Ajudamos a dimensionar nós, discos, paridade e rede de um object storage S3 próprio, para comparar com a mensalidade contratada usando números reais.

👉 Conheça as soluções de [Storage da Tyar](https://tyar.com.br/produtos/storage) e os [Servidores](https://tyar.com.br/produtos/servidores) para montar seu object storage on-premise.

---

**Fontes:**

- [Locaweb – Object Storage](https://www.locaweb.com.br/locaweb-cloud/object-storage/)
- [Magalu Cloud – Object Storage](https://magalu.cloud/object-storage/)
- [Akamai – Preços do Object Storage](https://www.akamai.com/pt/cloud/pricing/object-storage)
- [Upstash – AWS S3 Pricing Explained (2026)](https://upstash.com/blog/aws-s3-pricing-explained-2026)
- [AWS – Data Transfer Out 40% price reduction in São Paulo](https://aws.amazon.com/blogs/aws/aws-data-transfer-out-dto-40-price-reduction-in-south-america-sao-paulo-region)
- [AWS – Locking objects with Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [MinIO – Erasure Coding](https://docs.min.io/aistor/operations/core-concepts/erasure-coding/)
- [Mayer Brown – Fim do período de adequação às cláusulas-padrão da ANPD](https://www.mayerbrown.com/pt/insights/publications/2025/08/end-of-grace-period-implementation-of-brazils-standard-contractual-clauses-in-international-transfers-of-personal-data)
- [Migalhas – Envio de dados ao exterior está no radar fiscalizatório da ANPD](https://www.migalhas.com.br/quentes/449475/envio-de-dados-ao-exterior-entra-no-radar-fiscalizatorio-da-anpd)
- [ANPD – International Data Transfer](https://www.gov.br/anpd/pt-br/assuntos/assuntos-internacionais/transferencia-internacional-de-dados/international-affairs)
