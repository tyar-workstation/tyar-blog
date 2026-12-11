---
title: "Storage SAN para empresas: iSCSI, Fibre Channel ou NVMe-oF?"
slug: "storage-san-para-empresas-iscsi-fibre-channel-ou-nvme-of"
description: "Storage SAN para empresas: compare iSCSI, Fibre Channel e NVMe/TCP, veja como planejar multipath e controladoras e o que pedir numa cotação de SAN."
date: "2026-12-11"
author: "Equipe Tyar"
category: "Storage"
tags: ["storage SAN", "iSCSI", "Fibre Channel", "NVMe/TCP", "NVMe-oF", "multipath", "ALUA e ANA"]
focus_keyword: "storage SAN"
link_terms: ["storage SAN", "NVMe/TCP", "SAN Fibre Channel", "multipath ALUA"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/storage"
faq:
  - q: "Qual protocolo de SAN escolher hoje: iSCSI, Fibre Channel ou NVMe/TCP?"
    a: "Para um storage all-flash novo em rede Ethernet de 25 GbE ou mais, NVMe/TCP costuma entregar mais IOPS e menos uso de CPU que iSCSI, desde que hipervisor e sistema operacional suportem. iSCSI continua sendo a opção mais compatível. Fibre Channel faz sentido quando a empresa já tem malha FC ou exige rede de storage totalmente isolada e de latência previsível."
  - q: "NVMe/TCP precisa de placa de rede ou switch especial?"
    a: "Não. NVMe/TCP roda sobre Ethernet padrão. A recomendação é usar NICs e VLANs dedicadas ao storage, dois caminhos independentes e evitar roteamento entre servidor e storage, porque cada salto acrescenta latência."
  - q: "O que é multipath em uma SAN?"
    a: "É a configuração em que cada servidor acessa o storage por dois ou mais caminhos físicos independentes (placas, switches e controladoras). Se um componente falha, o tráfego segue pelo outro. Em iSCSI e FC o padrão usual é ALUA; em NVMe-oF, o equivalente é ANA."
  - q: "Posso usar o mesmo volume em iSCSI e NVMe/TCP ao mesmo tempo?"
    a: "Não é recomendado. A documentação da VMware alerta que misturar transportes para o mesmo host no array pode causar corrupção de dados. Cada host deve estar em um único perfil de acesso (iSCSI ou NVMe) no storage."
---

# Storage SAN para empresas: iSCSI, Fibre Channel ou NVMe-oF?

Um **storage SAN** entrega volumes em bloco para servidores e hipervisores, e o protocolo que leva esses blocos pela rede define custo, desempenho e complexidade. Para um storage all-flash novo sobre Ethernet de 25 GbE ou mais, **NVMe/TCP** tende a entregar mais desempenho que iSCSI usando a mesma rede; **iSCSI** segue como a opção mais compatível; e **Fibre Channel** é a escolha quando a empresa já tem malha FC ou exige uma rede de storage totalmente isolada.

## Resumo rápido

- SAN é storage em **bloco**: o servidor enxerga um disco (LUN ou namespace) e cria o próprio sistema de arquivos sobre ele.
- **iSCSI** e **NVMe/TCP** rodam em Ethernet padrão; **Fibre Channel** exige HBAs e switches FC próprios.
- Em testes independentes, NVMe/TCP ficou a cerca de 3% do Fibre Channel e bem à frente do iSCSI na mesma rede de 25 GbE.
- Toda SAN corporativa precisa de **multipath**: duas controladoras, dois switches e duas portas por servidor, com ALUA (SCSI) ou ANA (NVMe).
- O protocolo deve seguir o que o hipervisor suporta: no Windows Server, o iniciador NVMe-oF nativo ainda estava em preview em 2026.

## Quando a empresa precisa de um storage SAN?

Se você ainda está na dúvida entre arquivo e bloco, comece pelo comparativo [NAS ou SAN: qual storage escolher para sua empresa](https://blog.tyar.com.br/nas-ou-san-qual-storage-escolher-empresa/). Em resumo, a SAN faz sentido quando:

- **Vários hosts de virtualização** (VMware, Hyper-V, Proxmox) precisam acessar o mesmo armazenamento para alta disponibilidade e migração de VMs.
- **Bancos de dados** (SQL Server, Oracle, PostgreSQL) geram muitas operações pequenas e aleatórias e são sensíveis à latência.
- A empresa quer **separar computação de armazenamento**, crescendo cada um no seu ritmo, em vez de adotar hiperconvergência.

Se a carga principal é compartilhamento de pastas, backup ou mídia, um NAS costuma resolver com menos custo.

## iSCSI, Fibre Channel e NVMe-oF: o que muda?

| Critério | iSCSI | Fibre Channel (FC) | NVMe/TCP | NVMe/RoCE e FC-NVMe |
|---|---|---|---|---|
| Rede | Ethernet TCP/IP | Malha FC dedicada | Ethernet TCP/IP | Ethernet com RDMA (RoCE) ou malha FC |
| Hardware no servidor | NIC padrão | HBA FC | NIC padrão | NIC com RDMA ou HBA FC |
| Velocidades comuns | 10/25/100 GbE | 32GFC, 64GFC, 128GFC | 25/100 GbE | 100 GbE+ ou 32/64GFC |
| Conjunto de comandos | SCSI | SCSI | NVMe | NVMe |
| Compatibilidade | Ampla (todos os SOs e hipervisores) | Ampla | Crescente (ESXi e Linux, Windows em preview) | Depende de NIC/HBA e do array |
| Complexidade | Baixa a média | Média a alta | Média | Alta (RoCE exige rede sem perda) |

Alguns pontos de cada protocolo:

**iSCSI** encapsula comandos SCSI em TCP/IP e funciona com switches e placas de rede comuns. É o caminho mais barato para montar uma SAN e é suportado por praticamente qualquer sistema operacional e hipervisor.

**Fibre Channel** é um transporte sem perda e com entrega em ordem, com taxas de até 128 Gbps e alcance de até 10 km em fibra óptica, segundo a TechTarget. Exige HBAs, switches e zoneamento próprios, o que encarece o projeto e pede equipe com experiência em FC. Em troca, o tráfego de storage fica totalmente isolado da LAN.

**NVMe over Fabrics (NVMe-oF)** leva o protocolo NVMe, criado para SSDs flash, pela rede. Ele pode rodar sobre TCP (NVMe/TCP), RDMA (RoCE) ou Fibre Channel (FC-NVMe). O NVMe/TCP é o que mais cresce porque usa Ethernet comum: a documentação da VMware destaca que ele "não exige hardware especial".

## Quanto de desempenho cada protocolo entrega?

Dois testes recentes ajudam a dimensionar a diferença, sempre lembrando que resultados variam com array, rede e carga:

| Teste | Ambiente | Resultado |
|---|---|---|
| WWT (out/2025) | 2 hosts ESXi 7.0u3, Dell PowerStore 5200T, 25 GbE IP x 32GFC | NVMe/TCP ficou só 3% atrás do FC-SCSI; iSCSI ficou 24% atrás do FC-SCSI |
| WWT (out/2025) | Mesmo ambiente, FC-SCSI x FC-NVMe | FC-NVMe entregou cerca de 12 mil IOPS a mais e usou de 26% a 38% menos CPU nas VMs |
| Red Hat (jun/2026) | OpenShift Virtualization, Dell PowerStore 9200, portas de 25 GbE | NVMe/TCP teve mais de 300% de ganho em IOPS de leitura aleatória 4K/8K e de 27% a 30% em escrita de blocos pequenos frente ao iSCSI |
| Red Hat (jun/2026) | Bancos MariaDB e PostgreSQL | Ganhos do NVMe/TCP apareceram com 5 ou mais VMs; com 1 ou 2 VMs a diferença foi mínima ou favoreceu o iSCSI |

A conclusão prática: com SSDs NVMe no array, o protocolo SCSI vira gargalo antes da mídia. Trocar iSCSI por NVMe/TCP na mesma rede costuma liberar desempenho, mas o ganho aparece de verdade com muitas VMs e cargas de I/O aleatório. Para entender a mídia por trás disso, veja [SSD NVMe enterprise U.2, U.3 ou E3.S](https://blog.tyar.com.br/ssd-nvme-enterprise-u2-u3-ou-e3s/) e [storage all-flash ou híbrido](https://blog.tyar.com.br/storage-all-flash-ou-hibrido-qual-escolher/).

## Compatibilidade: confira o hipervisor antes do protocolo

O protocolo só vale se o lado do servidor suportar:

- **VMware vSphere/ESXi:** suporta NVMe/TCP com adaptador de software por NIC, port binding e um vmkernel por sub-rede, segundo o guia da VMware.
- **Linux e OpenShift/Kubernetes:** suportam NVMe/TCP nativamente, como no teste da Red Hat.
- **Windows Server e Hyper-V:** até a publicação do teste da WWT, o Windows não tinha iniciador NVMe/TCP nativo. A Microsoft anunciou em 2026 um iniciador NVMe-oF **em preview** nas builds Insider do Windows Server. Para produção em [cluster Hyper-V](https://blog.tyar.com.br/cluster-hyper-v-requisitos-de-hardware/), iSCSI e FC seguem como padrão até o suporte ser geral.

## Como planejar multipath e controladoras

A redundância é o que diferencia uma SAN corporativa de um disco compartilhado. Um projeto mínimo tem:

1. **Duas controladoras no storage** (ativo/ativo ou ativo/passivo), cada uma ligada aos dois switches.
2. **Dois switches ou duas malhas independentes** (Fabric A e Fabric B em FC; duas VLANs/sub-redes em Ethernet).
3. **Duas portas por servidor**, uma em cada malha, em placas diferentes se possível.
4. **Política de multipath do protocolo:** ALUA para iSCSI e FC; ANA para NVMe-oF, que indica ao host qual caminho é otimizado. No teste da Red Hat, o iSCSI usou ALUA e o NVMe/TCP usou round-robin com ANA.

Na rede Ethernet, a VMware recomenda NICs dedicadas ao storage sempre que possível, uma NIC ativa por port group e evitar roteamento entre servidor e storage, porque cada salto acrescenta latência.

## Exemplo de dimensionamento

**Cluster de virtualização com 4 hosts e cerca de 120 VMs, com SQL Server e file server.**

- **Storage:** all-flash NVMe com duas controladoras. A capacidade útil precisa considerar RAID, spare e reserva de crescimento; o cálculo está em [capacidade útil de storage: como calcular](https://blog.tyar.com.br/capacidade-util-de-storage-como-calcular/).
- **Rede:** dois switches de 25 GbE dedicados ao storage, com duas portas de 25 GbE por host.
- **Protocolo:** NVMe/TCP se os hosts forem ESXi ou Linux/KVM; iSCSI se forem Hyper-V ou se houver hosts legados.
- **Alternativa:** se a empresa já tem malha 32GFC em uso, manter FC e avaliar FC-NVMe nas mesmas HBAs, quando suportado pelo array.

O storage é só metade do projeto: os servidores e estações que vão consumir esses volumes precisam ser configurados para o mesmo nível de desempenho. Para as equipes técnicas que trabalham sobre esse ambiente, a Tyar também monta [workstations sob medida para cada aplicação](https://workstations.tyar.com.br/).

## Erros comuns

- **Comprar SAN all-flash NVMe e ligá-la por iSCSI em 10 GbE compartilhado.** A rede vira o gargalo e o investimento na mídia se perde.
- **Misturar transportes no mesmo host.** A VMware alerta que colocar o NQN do host em um grupo iSCSI, ou misturar transportes, pode causar corrupção de dados.
- **Malha única.** Um switch sem par derruba todos os servidores numa falha ou atualização de firmware.
- **Escolher NVMe/TCP sem checar o sistema operacional.** Em Hyper-V, o suporte nativo ainda não está em produção.
- **Esquecer firmware e matriz de compatibilidade.** HBAs, NICs, switches e o array precisam estar na lista de compatibilidade do fabricante do storage e do hipervisor.

## O que pedir numa cotação de storage SAN

- Capacidade útil desejada após RAID e reserva de crescimento para 3 a 5 anos.
- IOPS, throughput e latência medidos no ambiente atual (não estimados).
- Protocolos suportados pelo array (iSCSI, FC, NVMe/TCP, FC-NVMe) e quais estão licenciados.
- Número e velocidade de portas por controladora.
- Recursos de proteção de dados: snapshots, replicação e imutabilidade.
- Prazo de garantia e de atendimento, e suporte local.

## Como a Tyar pode ajudar

A Tyar tem mais de 25 anos de experiência e mais de 3.600 projetos entregues em hardware de alta performance. A consultoria começa no primeiro contato: levantamos o perfil de I/O, verificamos a compatibilidade com seu hipervisor, definimos protocolo, rede e redundância e entregamos o storage e os servidores configurados, com marcas homologadas e suporte pós-venda.

Conheça nossas soluções de [Storage](https://tyar.com.br/produtos/storage) e de [Servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [WWT – Speed vs. legacy: NVMe and SCSI storage fabrics compared](https://www.wwt.com/blog/speed-vs-legacy-nvme-and-scsi-storage-fabrics-compared)
- [Red Hat Developer – iSCSI vs NVMe/TCP: storage showdown on OpenShift Virtualization](https://developers.redhat.com/articles/2026/06/04/iscsi-vs-nvmetcp-ultimate-storage-showdown-red-hat-openshift-virtualization)
- [VMware – Configuring NVMeoF TCP](https://www.vmware.com/docs/configuring-nvmeof-tcp)
- [Microsoft Tech Community – Introducing the Windows NVMe-oF Initiator Preview in Windows Server Insiders Builds](https://techcommunity.microsoft.com/blog/windowsservernewsandbestpractices/introducing-the-windows-nvme-of-initiator-preview-in-windows-server-insiders-bui/4501344)
- [TechTarget – Comparing 7 storage network protocols](https://www.techtarget.com/it-infrastructure/tip/Comparing-7-storage-network-protocols)
