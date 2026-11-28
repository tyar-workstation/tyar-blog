---
title: "Migrar do VMware para Proxmox: planejamento e hardware"
slug: "migrar-vmware-para-proxmox-planejamento-e-hardware"
description: "Como migrar VMs do VMware ESXi para o Proxmox VE: import wizard, drivers VirtIO, limitações e o que revisar no hardware dos servidores e do storage."
date: "2026-11-28"
author: "Equipe Tyar"
category: "Cluster"
tags: ["migrar vmware para proxmox", "proxmox ve", "vmware esxi", "import wizard", "virtio", "zfs", "virtualização"]
focus_keyword: "migrar vmware para proxmox"
link_terms: ["migração do VMware para o Proxmox", "import wizard do Proxmox", "sair do VMware"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/cluster"
faq:
  - q: "O Proxmox tem ferramenta oficial para migrar VMs do VMware ESXi?"
    a: "Sim. Desde o pve-manager 8.1-8, o Proxmox VE tem um import wizard que se conecta ao host ESXi pela API oficial e importa as VMs. Ele foi testado com ESXi 6.5 a 8.0."
  - q: "Dá para migrar VMs que estão em vSAN?"
    a: "Não diretamente. O import wizard não suporta vSAN. A saída é mover os discos virtuais para um datastore local ou compartilhado antes da importação."
  - q: "Posso reaproveitar os servidores que rodavam VMware?"
    a: "Muitas vezes sim, desde que a CPU tenha Intel VT ou AMD-V. O ponto de atenção é o storage: ZFS e Ceph não são compatíveis com controladora RAID de hardware, e o Proxmox desaconselha SSDs de consumo."
  - q: "Quanto tempo a VM fica parada na migração?"
    a: "No modo automático, a VM fica desligada durante toda a cópia, que depende do tamanho dos discos e da rede. O live-import reduz a parada, mas exige rede estável e rápida, e uma falha perde os dados gravados desde o início da importação."
---

# Migrar do VMware para Proxmox: planejamento e hardware

Para migrar do VMware para o Proxmox, a forma mais direta é usar o import wizard nativo do Proxmox VE, que lê as VMs do host ESXi pela API oficial e as recria no novo ambiente. O trabalho maior está fora da ferramenta: inventariar as VMs, preparar drivers VirtIO, tratar o que o wizard não suporta (vSAN, vTPM) e revisar o hardware, principalmente controladoras e SSDs. Neste artigo, o passo a passo do planejamento e o que muda nos servidores.

Se o seu objetivo é o projeto completo de virtualização com alta disponibilidade, vale ler também o guia de [como dimensionar um cluster Proxmox com Ceph](https://blog.tyar.com.br/cluster-proxmox-com-ceph-como-dimensionar/).

## Resumo rápido

- O import wizard exige pve-manager 8.1-8 ou mais recente e foi testado com **ESXi 6.5 a 8.0**; **vSAN não é suportado**.
- Há três modos de importação: manual, automático e **live-import**, que liga a VM no Proxmox enquanto os dados ainda são copiados.
- Remova o VMware Tools antes, tenha o ISO de drivers VirtIO para Windows e prefira **VirtIO SCSI** ao SCSI emulado.
- ZFS e Ceph **não funcionam com controladora RAID de hardware**: servidores VMware com RAID precisam de HBA ou modo pass-through.
- Para ZFS ou Ceph, some cerca de **1 GB de RAM por TB de armazenamento usado**, além da memória das VMs.

## Por que tantas empresas estão saindo do VMware?

O gatilho principal é licenciamento. Depois da compra da VMware pela Broadcom, as licenças perpétuas foram extintas em 2024 e o modelo passou a ser só por assinatura. Segundo a heise, a partir de 10 de abril de 2025 o pedido mínimo subiu de 16 para **72 núcleos**, valendo para novas licenças e renovações. No exemplo da reportagem, um servidor de 16 núcleos passou a exigir a licença de 72, ou seja, 56 núcleos a mais do que o necessário. A mesma fonte cita uma taxa de 20% sobre o preço do primeiro ano para quem renova fora da data de aniversário.

Para empresas pequenas e médias com dois ou três hosts, essa mudança pesa muito mais do que para grandes datacenters. Como as regras comerciais mudam com frequência, confirme as condições atuais com o seu revendedor antes de decidir.

## Como funciona o import wizard do Proxmox

O wizard foi lançado em março de 2024. Ele usa a API oficial do ESXi por meio de um sistema de arquivos em espaço de usuário com cache de leitura antecipada. Na prática:

1. No Proxmox VE (versão 8 ou superior), adicione o host ESXi em **Datacenter → Storage → Add**.
2. Selecione a VM na lista do storage ESXi.
3. Desligue a VM de origem.
4. Ajuste o mapeamento de discos, rede e modelo de dispositivos e inicie a importação.

### Manual, automático ou live-import: qual usar?

| Modo | Como funciona | Parada da VM | Risco |
|---|---|---|---|
| Automático | Copia os discos com a VM desligada e depois cria a VM no Proxmox | Durante toda a cópia | Baixo |
| Live-import | Liga a VM no Proxmox e busca os blocos do ESXi sob demanda | Só o tempo de desligar e religar | Se falhar, perde tudo o que foi gravado desde o início |
| Manual (OVF, `qm importdisk`) | Exportação OVF ou conversão de VMDK por linha de comando | Durante exportação e conversão | Depende do operador |

O live-import exige, nas palavras da equipe do Proxmox, uma rede "muito estável e rápida" entre os hosts. Use-o só depois de testar em uma VM de laboratório. Na StorageReview, a recomendação também é não importar mais de 4 discos virtuais ao mesmo tempo.

## O que o wizard não resolve

| Situação | O que fazer |
|---|---|
| Discos em vSAN | Mover os vDisks para datastore local ou compartilhado antes |
| vTPM (comum em Windows 11 e Server recentes) | O estado do vTPM não migra; planeje a reconfiguração |
| ESXi gratuito | Há relatos no fórum do Proxmox de que a API não fica exposta; teste antes ou use exportação OVF |
| Erros 503 durante a cópia | A equipe do Proxmox atribuiu esses erros ao limite de requisições da API do ESXi |

Para os métodos manuais, a wiki do Proxmox documenta a exportação OVF com `ovftool`, a importação com `qm importovf` e a importação de disco com `import-from` (desde o PVE 7.2). Em VMs Windows, a wiki sugere usar BIOS OVMF quando a VM original era UEFI e manter o disco temporariamente em SATA até instalar o driver VirtIO SCSI.

## Preparação das VMs antes de migrar

- **Remova o VMware Tools.** Ele pode causar problemas depois da troca.
- **Tenha o ISO de drivers VirtIO** montado para as VMs Windows. VirtIO SCSI rende mais que a controladora SCSI emulada.
- **Rede no Windows:** remova a configuração de IP estático da placa antiga e atualize reservas DHCP para o novo endereço MAC.
- **Snapshots:** consolide antes da cópia, para importar só o disco atual.
- **Backup completo** de cada VM antes de começar. Se o ambiente usa Veeam, veja o artigo sobre [servidor para Veeam Backup](https://blog.tyar.com.br/servidor-para-veeam-backup-como-dimensionar/).

## O hardware atual serve para o Proxmox?

Na maioria dos casos, a CPU não é problema: o Proxmox pede processador Intel 64 ou AMD64 com Intel VT ou AMD-V. O que costuma travar o reaproveitamento é o storage.

| Componente | Comum em hosts VMware | Exigência ou recomendação no Proxmox |
|---|---|---|
| Controladora | RAID de hardware | Com ZFS ou Ceph, use HBA ou modo pass-through. RAID de hardware só com cache protegido por bateria (BBU) e storage LVM |
| SSD | Às vezes SSD de consumo no boot ou cache | SSD com proteção contra queda de energia (PLP); SSD de consumo é desaconselhado |
| RAM | Calculada só pelas VMs | 2 GB para o sistema + VMs + cerca de 1 GB por TB usado em ZFS/Ceph |
| Rede | Uplinks compartilhados | Placas redundantes; redes separadas para cluster (Corosync) e storage |
| Storage compartilhado | vSAN ou SAN VMFS | Ceph, ZFS com replicação, ou a SAN existente via iSCSI/NFS com LVM |

A diferença entre SSD comum e enterprise pesa ainda mais com ZFS e Ceph, que gravam de forma síncrona. Explicamos os detalhes em [SSD enterprise ou SSD comum para servidor](https://blog.tyar.com.br/ssd-enterprise-ou-ssd-comum-para-servidor/).

### Exemplo de dimensionamento

Uma empresa com 3 hosts ESXi, 40 VMs, 384 GB de RAM em uso e 12 TB de dados quer migrar para um cluster Proxmox com ZFS local e replicação:

- **RAM por nó:** para suportar a falha de um nó, os dois restantes precisam absorver toda a carga, ou seja, 192 GB de VMs por nó. Some 2 GB do sistema e cerca de 12 GB para o ZFS (12 TB usados). Na prática, 256 GB por nó dão margem de crescimento.
- **Storage:** trocar a controladora RAID por HBA e usar SSDs com PLP.
- **Rede:** uma rede dedicada ao Corosync e outra para replicação e migração de VMs.

Se a meta for alta disponibilidade com storage distribuído, a conta de nós e discos muda; o artigo sobre [servidor para virtualização Proxmox](https://blog.tyar.com.br/servidor-para-virtualizacao-proxmox-como-dimensionar/) detalha CPU e memória por VM. Quem avalia o caminho Microsoft pode comparar com os [requisitos de um cluster Hyper-V](https://blog.tyar.com.br/cluster-hyper-v-requisitos-de-hardware/).

A mesma lógica de configuração sob medida vale para as estações da equipe técnica que vai administrar o novo ambiente; para esses casos, a Tyar monta [workstations sob medida com orçamento em 1 dia útil](https://workstations.tyar.com.br/).

## Como planejar a migração em fases

1. **Inventário:** liste VMs, sistema operacional, tamanho de disco, uso de vSAN, vTPM e criticidade.
2. **Piloto:** monte um nó Proxmox (ou use um host liberado) e migre 2 ou 3 VMs não críticas.
3. **Ajuste do hardware:** HBA, SSDs, RAM e rede, conforme a tabela acima.
4. **Ondas de migração:** comece pelas VMs Linux e de menor criticidade; deixe bancos de dados e ERP para janelas planejadas.
5. **Esvaziar e reaproveitar hosts:** cada host ESXi liberado pode ser reinstalado com Proxmox e entrar no cluster.
6. **Validação final:** testes de failover, backup e restauração no novo ambiente.

## Erros comuns

1. **Migrar sem testar em laboratório**, principalmente usando live-import.
2. **Manter a controladora RAID** e tentar usar ZFS ou Ceph por cima dela.
3. **Esquecer o VMware Tools** instalado nas VMs.
4. **Calcular RAM só pelas VMs**, sem o consumo do ZFS ou do Ceph.
5. **Deixar VMs em vSAN** para o dia da migração e descobrir que o wizard não as lê.
6. **Ignorar o vTPM** em VMs Windows que dependem dele.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e clusters para virtualização com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. Com mais de 25 anos de experiência e mais de 3.600 projetos, ajudamos a avaliar o que pode ser reaproveitado do ambiente VMware e o que precisa ser trocado.

Conheça as soluções de [Cluster da Tyar](https://tyar.com.br/produtos/cluster) e os [Servidores](https://tyar.com.br/produtos/servidores) usados como nós de virtualização.

---

**Fontes:**

- [Fórum Proxmox: New Import Wizard Available for Migrating VMware ESXi Based Virtual Machines](https://forum.proxmox.com/goto/post?id=647742)
- [StorageReview: How it Works – Proxmox Import Wizard VMware Migration Tool](https://www.storagereview.com/review/how-it-works-proxmox-import-wizard-vmware-migration-tool)
- [Proxmox VE Wiki: Advanced Migration Techniques to Proxmox VE](https://pve.proxmox.com/wiki/Advanced_Migration_Techniques_to_Proxmox_VE)
- [Proxmox VE Wiki: System Requirements](https://pve.proxmox.com/wiki/System_Requirements)
- [heise: VMware – Companies will have to license 72 instead of 16 cores in future](https://heise.de/-10335733)
