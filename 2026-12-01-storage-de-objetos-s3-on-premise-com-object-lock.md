---
title: "Armazenamento de objetos imutável: S3 on-premise com Object Lock"
slug: "storage-de-objetos-s3-on-premise-com-object-lock"
description: "Como montar armazenamento de objetos imutável on-premise com S3 Object Lock: modos governance e compliance, erasure coding, Veeam e dimensionamento."
date: "2026-12-01"
author: "Equipe Tyar"
category: "Storage"
tags: ["armazenamento de objetos imutável", "S3 Object Lock", "object storage on-premise", "MinIO", "erasure coding", "Veeam", "backup imutável S3"]
focus_keyword: "armazenamento de objetos imutável"
link_terms: ["S3 Object Lock on-premise", "storage de objetos S3", "modo compliance", "erasure coding"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/storage"
faq:
  - q: "O que é armazenamento de objetos imutável?"
    a: "É um storage compatível com a API S3 que grava cada versão de objeto no modelo WORM (write once, read many) por meio do Object Lock: até o fim da retenção, a versão não pode ser apagada nem sobrescrita."
  - q: "Qual modo de Object Lock usar como destino de backup?"
    a: "O modo compliance. Nele nenhum usuário, nem o root, apaga ou reduz a retenção antes do prazo. No modo governance, quem tem a permissão s3:BypassGovernanceRetention consegue remover a trava."
  - q: "O Object Lock exige versionamento no bucket?"
    a: "Sim. Tanto a AWS quanto o MinIO informam que o Object Lock só funciona em buckets com versionamento habilitado; ao criar o bucket com lock, o versionamento é ativado automaticamente."
  - q: "Qual período de imutabilidade o Veeam aceita em object storage?"
    a: "Segundo a documentação do Veeam Backup & Replication, o período de imutabilidade em um repositório de object storage vai de 1 dia (mínimo) a 999 dias (máximo)."
  - q: "Quanto da capacidade bruta fica utilizável com erasure coding?"
    a: "Depende da paridade. No exemplo do MinIO com um conjunto de 16 discos, EC:4 deixa 75% utilizável e tolera 4 falhas; EC:8 deixa 50% e tolera 8 falhas."
---

# Armazenamento de objetos imutável: S3 on-premise com Object Lock

Armazenamento de objetos imutável on-premise é um storage próprio, compatível com a API S3, em que o recurso Object Lock grava cada versão de objeto no modelo WORM e impede que ela seja apagada ou sobrescrita até o fim da retenção. Para servir de destino de backup contra ransomware, o bucket precisa de versionamento, Object Lock em **modo compliance** e um hardware com proteção por erasure coding dimensionado para guardar todo o período travado.

## Resumo rápido

- Object Lock é o recurso da API S3 que aplica WORM por versão de objeto; exige bucket com versionamento.
- Use **modo compliance** para backup: nem o root consegue apagar ou encurtar a retenção. O governance pode ser contornado por quem tem permissão de bypass.
- On-premise, a proteção contra falha de disco vem do **erasure coding**: com 16 discos em EC:4, 75% da capacidade bruta fica utilizável e o conjunto tolera 4 falhas.
- No Veeam Backup & Replication, o período de imutabilidade em object storage vai de 1 a 999 dias.
- A capacidade travada não pode ser liberada: dimensione pelo pico de retenção, não pela média.

## Por que object storage como alvo de backup imutável?

No artigo sobre [backup imutável contra ransomware](https://blog.tyar.com.br/backup-imutavel-storage-contra-ransomware/), mostramos as três formas de imutabilidade: repositório Linux hardened, Object Lock e mídia offline. Este texto aprofunda a segunda opção quando ela roda **dentro da empresa**, em um storage de objetos próprio, em vez de um bucket na nuvem.

As vantagens de manter o object storage on-premise são práticas: restauração na velocidade da rede local, sem custo de saída de dados, e controle total sobre onde os dados ficam. A trava não depende do sistema operacional de um servidor de backup, e sim da própria API do storage, que recusa a exclusão de versões protegidas.

## Como o Object Lock funciona

O comportamento é padronizado pela API S3. A documentação da AWS e a do MinIO descrevem os mesmos elementos:

| Elemento | O que faz |
|---|---|
| Versionamento | Pré-requisito: "Object Lock works only in buckets that have S3 Versioning enabled" (AWS). |
| Retenção (retention period) | Período fixo em que a versão fica travada; pode ser definida por objeto ou como padrão do bucket, em dias ou anos. |
| Modo governance | Bloqueia usuários comuns; quem tem `s3:BypassGovernanceRetention` e envia o cabeçalho de bypass pode alterar ou remover a trava. |
| Modo compliance | Ninguém sobrescreve ou apaga a versão, "including the root user"; o modo não muda e o prazo não pode ser encurtado. |
| Legal hold | Trava sem data de expiração, independente da retenção, aplicada e removida com `s3:PutObjectLegalHold`. |

Dois detalhes evitam sustos:

- **Delete markers não são protegidos.** Um DELETE sem ID de versão apenas cria um marcador de exclusão; a versão travada continua lá. Já a exclusão da versão específica é recusada (a AWS retorna 403; o MinIO, 400 InvalidRequest).
- **O relógio importa.** No MinIO, as datas de retenção usam o relógio do servidor; a documentação indica a variável `MINIO_NTP_SERVER` para apontar uma fonte NTP. Relógio errado significa retenção errada.

A AWS sugere usar o modo governance para **testar** as configurações antes de aplicar compliance. É um bom procedimento em homologação, mas o bucket de produção de backup deve ficar em compliance.

## Quais softwares oferecem S3 Object Lock on-premise?

| Plataforma | Suporte a Object Lock | Observação das fontes |
|---|---|---|
| MinIO (AIStor) | Sim, governance, compliance e legal hold | Bucket criado com `mc mb --with-lock`; desde a versão de maio de 2025, lock também em buckets existentes. Avaliado pela Cohasset para SEC 17a-4(f), FINRA 4511(c) e CFTC 1.31. |
| Ceph RGW | Sim, pela API S3 | A documentação do Red Hat Ceph Storage traz as operações "S3 put object lock" e "get object lock". |
| NetApp ONTAP S3 | Sim, governance e compliance | Padrão é governance; a NetApp recomenda compliance para Veeam e informa que o ONTAP S3 não é certificado Veeam Ready para backup imutável por esse motivo. |

Antes de escolher, confira se a plataforma e a versão estão na lista de compatibilidade do software de backup. O caso do ONTAP mostra que "falar S3" não basta: o padrão do modo de retenção muda a certificação.

## Object Lock com Veeam: o que observar

Na documentação do Veeam Backup & Replication, a imutabilidade em repositórios de object storage exige que o bucket seja configurado com Object Lock habilitado. Depois de ativada, o Veeam "prohibits deleting data from object storage repositories until the immutability expiration date comes".

Pontos práticos:

- **Período:** mínimo de 1 dia e máximo de 999 dias por repositório.
- **Block Generation:** o Veeam aplica a imutabilidade "to the state of a backup chain", e a própria documentação diz que os dados imutáveis são preservados conforme o mecanismo Block Generation. Leia essa seção para a sua versão antes de fechar a capacidade, porque ela define por quanto tempo os blocos ficam de fato travados.
- **Retenção diferente, bucket diferente:** a NetApp lembra que é possível ter vários buckets com retenções diferentes, cada um mapeado para um repositório separado no Veeam.
- **Sem volta:** "Retention cannot be reduced once applied" (NetApp). Um prazo exagerado em um volume grande vira capacidade presa até expirar.

Se o servidor de backup também está sendo planejado, veja [como dimensionar o servidor para Veeam Backup](https://blog.tyar.com.br/servidor-para-veeam-backup-como-dimensionar/), que cobre proxies, repositórios e CPU/RAM.

## Erasure coding: a proteção contra falha de disco

Imutabilidade protege contra exclusão; não protege contra disco queimado. Em object storage, essa camada é o **erasure coding**, que divide cada objeto em K blocos de dados e M de paridade distribuídos por um conjunto de discos (N = K + M). É o equivalente, em objetos, ao que o RAID faz em blocos (veja [RAID 0, 1, 5, 6 e 10: qual escolher](https://blog.tyar.com.br/raid-0-1-5-6-10-qual-escolher/)).

Pelos números da documentação do MinIO, para um conjunto de 16 discos de 1 TB:

| Paridade | Capacidade utilizável | Aproveitamento | Falhas toleradas |
|---|---|---|---|
| EC:4 (padrão) | 12 TB | 75% | 4 discos |
| EC:6 | 10 TB | 62,5% | 6 discos |
| EC:8 | 8 TB | 50% | 8 discos |

Regras do fabricante que afetam o projeto de hardware:

- Implantações de produção devem usar **paridade EC:3 ou maior**.
- Cada conjunto (erasure set) tem de 2 a 16 discos por padrão, e o tamanho é fixado na criação do pool: "You cannot change these settings afterward".
- A recomendação é usar número par de nós e de discos por nó.

Para converter capacidade bruta em útil com outros layouts, o raciocínio é o mesmo do nosso guia de [como calcular a capacidade útil de storage](https://blog.tyar.com.br/capacidade-util-de-storage-como-calcular/).

## Exemplo de dimensionamento

Um cenário hipotético para ilustrar o cálculo (os volumes são da empresa, não de fonte externa):

1. **Dados protegidos:** 40 TB em produção.
2. **Retenção imutável:** 30 dias em compliance, com fulls semanais e incrementais diários.
3. **Pico de ocupação:** some todos os pontos que ficam travados ao mesmo tempo (fulls e incrementais da janela inteira), mais a folga prevista pelo Block Generation do Veeam, mais crescimento previsto para a vida útil do equipamento.
4. **Converta para bruto:** se o resultado for 180 TB úteis em EC:4 (75%), são necessários 240 TB brutos, por exemplo 16 discos de 15 TB ou mais.
5. **Reserve margem:** storage de objetos cheio não aceita novas gravações, e nada travado pode ser apagado para abrir espaço.

A mesma lógica de dimensionar pelo uso real vale para as máquinas da equipe que consome esses dados; se for o caso, a Tyar também monta [workstations sob medida para cada fluxo de trabalho](https://workstations.tyar.com.br/).

## Erros comuns

- **Usar governance em produção.** Uma conta com permissão de bypass comprometida apaga o backup.
- **Ativar o lock depois, sem planejar.** Retenção definida em um bucket não se aplica retroativamente às versões já gravadas (MinIO).
- **Esquecer o NTP.** Retenção é calculada pelo relógio; servidor com hora errada encurta ou estica a trava.
- **Paridade baixa para economizar disco.** Abaixo de EC:3 o próprio MinIO não recomenda produção.
- **Usar o mesmo storage de produção como alvo.** O object storage de backup deve ser separado, com credenciais e rede próprias. Para comparar arquiteturas de storage de produção, veja [NAS ou SAN: qual storage escolher](https://blog.tyar.com.br/nas-ou-san-qual-storage-escolher-empresa/).
- **Não testar restauração.** Imutável e íntegro não são a mesma coisa; teste periodicamente.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a storages e servidores para backup imutável, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. Com mais de 25 anos de experiência e mais de 3.600 projetos, ajudamos a definir número de nós, discos, paridade e retenção de acordo com o volume real de dados.

👉 Conheça as soluções de [Storage da Tyar](https://tyar.com.br/produtos/storage) e os [Servidores](https://tyar.com.br/produtos/servidores) para montar um object storage S3 dedicado ao backup.

---

**Fontes:**

- [AWS – Locking objects with Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [MinIO – Object Locking and Immutability](https://docs.min.io/aistor/administration/object-locking-and-immutability/)
- [MinIO – Erasure Coding](https://docs.min.io/aistor/operations/core-concepts/erasure-coding/)
- [MinIO – Object Locking, Versioning, Holds and Modes](https://www.min.io/blog/object-locking-versioning-and-holds-in-minio)
- [Veeam – Considerations and Limitations (object storage immutability)](https://helpcenter.veeam.com/docs/vbr/userguide/os_immutability_limitations.html)
- [Veeam – How Immutability Works](https://helpcenter.veeam.com/docs/vbr/userguide/hiw_immutability_os.html)
- [Veeam – Enabling Immutability](https://helpcenter.veeam.com/docs/vbr/userguide/immutability_os_enable.html)
- [NetApp – ONTAP S3 Object Lock and Veeam: capabilities and limitations](https://kb.netapp.com/on-prem/ontap/da/NAS/NAS-KBs/ONTAP_S3_Object_Lock_and_Veeam_-_capabilities_and_limitations)
- [Red Hat Ceph Storage – S3 put object lock](https://docs.redhat.com/ja/documentation/red_hat_ceph_storage/9/html/developer_guide/s3-put-object-lock_dev)
