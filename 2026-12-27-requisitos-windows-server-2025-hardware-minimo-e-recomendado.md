---
title: "Requisitos Windows Server 2025: hardware mínimo e recomendado"
slug: "requisitos-windows-server-2025-hardware-minimo-e-recomendado"
description: "Requisitos do Windows Server 2025: CPU com SSE4.2 e POPCNT, RAM, disco, TPM 2.0, Hyper-V e limites por edição, e o que pedir num servidor novo."
date: "2026-12-27"
author: "Equipe Tyar"
category: "Servidores"
tags: ["windows server 2025", "requisitos de hardware", "hyper-v", "tpm 2.0", "secured-core server", "sse4.2 popcnt", "servidores"]
focus_keyword: "requisitos windows server 2025"
link_terms: ["requisitos do Windows Server 2025", "hardware mínimo do Windows Server", "secured-core server"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/servidores"
faq:
  - q: "Qual o processador mínimo para o Windows Server 2025?"
    a: "Um processador x64 de 1,4 GHz com suporte a NX/DEP, SLAT (EPT ou NPT), SSE4.2, POPCNT e às instruções CMPXCHG16b, LAHF/SAHF e PrefetchW. Processadores antigos sem SSE4.2 ou POPCNT não instalam o sistema."
  - q: "Quanta memória RAM o Windows Server 2025 exige?"
    a: "O mínimo é 512 MB para a instalação Server Core e 2 GB para a instalação com Desktop Experience. Para hospedar VMs no Hyper-V, a Microsoft orienta planejar pelo menos 4 GB para o host, mais a memória das VMs. Memória ECC é recomendada."
  - q: "O Windows Server 2025 exige TPM 2.0?"
    a: "Não para instalar. O TPM 2.0 é necessário para recursos como BitLocker, VMs blindadas (Shielded VMs) e o padrão Secured-core server. Em servidor novo, vale exigir TPM 2.0 e UEFI com Secure Boot."
  - q: "Quanta RAM e quantos núcleos o Windows Server 2025 Standard suporta?"
    a: "Standard e Datacenter têm os mesmos limites de hardware: até 64 soquetes, núcleos ilimitados e até 4 PB de RAM em hosts com paginação de 5 níveis (256 TB com 4 níveis). A diferença está nos direitos de virtualização e em recursos como Storage Replica."
---

# Requisitos Windows Server 2025: hardware mínimo e recomendado

Os requisitos mínimos do Windows Server 2025 são um processador x64 de 1,4 GHz com SSE4.2, POPCNT e SLAT, 512 MB de RAM (2 GB com Desktop Experience), 32 GB de disco e uma placa de rede Ethernet gigabit. Esses números só garantem que o sistema instala; um servidor de produção precisa ser dimensionado pela carga, e recursos como BitLocker, Hyper-V e Secured-core exigem TPM 2.0, UEFI com Secure Boot e extensões de virtualização.

A Microsoft publica apenas o mínimo. Abaixo está o que a documentação oficial exige, o que muda entre as edições e o que vale colocar na especificação de um servidor novo para não ter surpresa na instalação nem em recursos que a empresa vai querer usar depois.

## Resumo rápido

- **CPU:** x64 de 1,4 GHz com NX/DEP, SLAT (EPT/NPT), SSE4.2, POPCNT, CMPXCHG16b, LAHF/SAHF e PrefetchW. CPUs antigas sem essas instruções não instalam.
- **RAM:** 512 MB (Server Core) ou 2 GB (Desktop Experience); ECC recomendada. Host Hyper-V: planeje pelo menos 4 GB só para o host.
- **Disco e rede:** 32 GB no mínimo (mais se o servidor tiver mais de 16 GB de RAM) e Ethernet de 1 Gbit/s.
- **Segurança:** TPM 2.0 e UEFI 2.3.1c com Secure Boot não são obrigatórios para instalar, mas são exigidos por BitLocker, Shielded VMs e Secured-core server.
- **Edições:** Standard e Datacenter têm os mesmos limites de hardware (64 soquetes, núcleos ilimitados, até 4 PB de RAM); mudam as VMs permitidas e o Storage Replica.

## Quais são os requisitos mínimos do Windows Server 2025?

| Componente | Mínimo exigido | Observação |
|---|---|---|
| Processador | x64, 1,4 GHz | Com NX/DEP, SLAT (EPT ou NPT), SSE4.2, POPCNT, CMPXCHG16b, LAHF/SAHF, PrefetchW |
| Memória RAM | 512 MB (Server Core) / 2 GB (Desktop Experience) | ECC ou tecnologia similar recomendada |
| Disco | 32 GB | Servidores com mais de 16 GB de RAM precisam de mais espaço para paginação, hibernação e dump |
| Rede | 1 adaptador Ethernet de 1 Gbit/s | — |
| Firmware | UEFI 2.3.1c com Secure Boot | Exigido para certos recursos |
| TPM | 2.0 | Exigido para BitLocker e outros recursos de segurança |
| Vídeo | Super VGA (1024×768) | — |

Os requisitos de processador valem para Server Core e Desktop Experience, Standard e Datacenter. Os de RAM, disco e rede vêm da comparação de edições baseada na documentação da Microsoft publicada pela Thomas-Krenn.

### Por que SSE4.2 e POPCNT importam?

São esses dois itens que derrubam servidores antigos. Se a empresa planeja reaproveitar um host de várias gerações atrás para o 2025, verifique a família do processador antes. Do lado de servidores atuais, não há problema: a lista de processadores suportados divulgada pela Microsoft vai de Pentium G7400 dual-core até Xeon 6 e AMD EPYC das séries 7002 a 9005 (Zen 2 a Zen 5), passando por Xeon Scalable de 2ª a 5ª geração, Xeon E e Xeon D. A Microsoft trata essa lista como pré-requisito para certificação de sistemas.

Para comparar as duas plataformas atuais, veja o artigo [Xeon 6 ou AMD EPYC: qual processador escolher para servidor](https://blog.tyar.com.br/xeon-6-ou-amd-epyc-qual-processador-para-servidor/).

## O que o Hyper-V exige a mais?

Quem vai virtualizar precisa de mais do que o mínimo do sistema. A página de requisitos de host do Hyper-V lista:

| Requisito | Detalhe |
|---|---|
| Processador 64 bits com SLAT | Necessário para instalar o hypervisor |
| Extensões de virtualização | Intel VT ou AMD-V, habilitadas na BIOS/UEFI |
| DEP por hardware | Bit XD (Intel) ou NX (AMD) disponível e ativo |
| Memória | Planejar pelo menos 4 GB de RAM para o host |
| Atribuição direta de dispositivo (DDA) | EPT/NPT, IOMMU com remapeamento de interrupções (Intel VT-d2 ou AMD I/O MMU), remapeamento de DMA e ACS nas portas PCIe raiz; só GPUs e NVMe |
| Shielded VMs | UEFI 2.3.1c com boot seguro e medido, TPM 2.0 e IOMMU no host; VMs de geração 2 |

O ponto prático: se a ideia é passar uma GPU ou um NVMe direto para uma VM, o requisito está na placa-mãe e no firmware, não só no processador. Isso precisa entrar na especificação do servidor antes da compra. Para ambientes com alta disponibilidade, os requisitos de rede, storage compartilhado e nós estão em [cluster Hyper-V: requisitos de hardware](https://blog.tyar.com.br/cluster-hyper-v-requisitos-de-hardware/).

## Standard ou Datacenter muda o hardware?

Os limites de hardware são iguais nas duas edições. O que muda é o que você pode rodar nele.

| Item | Standard | Datacenter |
|---|---|---|
| Soquetes (máx.) | 64 | 64 |
| Núcleos (máx.) | Ilimitados | Ilimitados |
| RAM (máx.) | 4 PB (paginação de 5 níveis) / 256 TB (4 níveis) | Igual |
| VMs Windows por licença | 2 + 1 host Hyper-V | Ilimitadas + 1 host Hyper-V |
| Storage Replica | 1 parceria, 1 grupo de recursos, volume único de 2 TB | Ilimitado |

O Essentials, vendido só com hardware OEM, é limitado a 1 processador de até 10 núcleos e 25 usuários / 50 dispositivos.

Como o licenciamento é por núcleo físico, o número de núcleos do processador afeta diretamente o custo. A conta completa está em [licenciamento do Windows Server 2025 por núcleo](https://blog.tyar.com.br/licenciamento-windows-server-2025-como-calcular/).

## Mínimo x recomendado: o que pedir num servidor novo

A Microsoft não publica configuração "recomendada"; o recomendado é o que a carga pede. Mesmo assim, há itens que valem como padrão para qualquer servidor Windows Server 2025 em produção:

| Item | Mínimo oficial | O que especificar em servidor novo |
|---|---|---|
| Memória | 512 MB / 2 GB | ECC (recomendada pela própria documentação), dimensionada pela soma das cargas |
| Disco do sistema | 32 GB | Par de SSDs em RAID 1 para o sistema, separado dos dados |
| Rede | 1 GbE | Pelo menos 2 portas para redundância; mais portas ou 10/25 GbE para virtualização e storage |
| TPM | Opcional | TPM 2.0, para BitLocker e Shielded VMs |
| Firmware | Opcional | UEFI 2.3.1c com Secure Boot habilitado |
| Virtualização | — | VT-x/AMD-V, VT-d/AMD-Vi (IOMMU) habilitados |

Na escolha dos discos, use unidades de classe datacenter: a diferença de resistência e proteção contra queda de energia está explicada em [SSD enterprise ou SSD comum para servidor](https://blog.tyar.com.br/ssd-enterprise-ou-ssd-comum-para-servidor/).

### O que é um Secured-core server?

É o padrão de segurança de hardware da Microsoft para Windows Server 2022 em diante. Além de TPM 2.0, Secure Boot e VBS (segurança baseada em virtualização), exige IOMMU (Intel VT-d ou AMD-Vi), Kernel DMA Protection e DRTM. Ele depende da combinação de processador, placa e firmware certificados, por isso precisa ser pedido na compra; não se habilita depois em qualquer máquina.

## Exemplos de dimensionamento por função

O mínimo do sistema é só o ponto de partida. A conta real soma o que cada função consome:

- **Servidor de arquivos ou controlador de domínio em empresa pequena:** Server Core ou Desktop Experience, RAM ECC acima do mínimo de 2 GB com folga para cache, SSDs em RAID 1 para o sistema e discos de dados em RAID adequado ao volume. TPM 2.0 para criptografar os volumes com BitLocker.
- **Host Hyper-V:** 4 GB reservados para o host (orientação da Microsoft) mais a soma da RAM de todas as VMs, mais folga para crescer. Processador com SLAT, VT-x/AMD-V e IOMMU; se for usar DDA, placa com ACS nas portas PCIe. Edição pela contagem de VMs: até 2, Standard; muitas, Datacenter.
- **Servidor de banco de dados:** o gargalo é RAM e latência de disco, não o mínimo do sistema operacional. O passo a passo está em [servidor para SQL Server: como dimensionar](https://blog.tyar.com.br/servidor-para-sql-server-como-dimensionar/).

Se o servidor também vai atender estações de engenharia ou se a equipe precisa de uma máquina local para testar VMs antes de levar para produção, uma [workstation configurada sob medida](https://workstations.tyar.com.br/) pode cumprir esse papel com os mesmos requisitos de virtualização habilitados.

## Erros comuns

1. **Reaproveitar servidor antigo sem checar SSE4.2 e POPCNT.** A instalação falha, e o problema só aparece na hora da migração.
2. **Comprar sem TPM 2.0.** O sistema instala, mas BitLocker e Shielded VMs ficam indisponíveis.
3. **Esquecer de habilitar VT-x/AMD-V e VT-d na BIOS/UEFI.** O Hyper-V não instala, ou a passagem de dispositivos não funciona.
4. **Usar o mínimo de 32 GB como tamanho do disco de sistema.** Servidores com mais de 16 GB de RAM precisam de mais espaço para arquivo de paginação e dumps; atualizações também crescem com o tempo.
5. **Escolher o processador pelo maior número de núcleos.** No Windows Server, cada núcleo físico é licenciado; núcleos ociosos custam licença.
6. **Achar que Standard tem limite de RAM.** Os limites de memória são iguais ao Datacenter; o que limita o Standard são as VMs e o Storage Replica.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores prontos para Windows Server 2025: processador escolhido pela carga e pelo custo de licença, memória ECC, TPM 2.0, firmware configurado para Hyper-V e Secure Boot, e storage separado entre sistema e dados. São mais de 25 anos de experiência e mais de 3.600 projetos, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

Veja as opções de [servidores para empresas](https://tyar.com.br/produtos/servidores) e, para virtualização com alta disponibilidade, de [cluster](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- Microsoft Learn – Hardware requirements for Windows Server: https://learn.microsoft.com/en-us/windows-server/get-started/hardware-requirements
- Microsoft Learn – Comparison of locks and limits in Windows Server: https://learn.microsoft.com/en-us/windows-server/get-started/locks-limits
- Microsoft Learn – Hyper-V host hardware requirements: https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/host-hardware-requirements
- Thomas-Krenn – Windows Server 2025: differences between editions: https://www.thomas-krenn.com/en/wiki/Windows_Server_2025:_Differences_between_editions
- Tom's Hardware – Windows Server 2025 CPU support list: https://www.tomshardware.com/pc-components/cpus/windows-server-2025-supports-cpus-packing-two-to-192-cores-cpu-support-list-spans-pentium-chips-to-xeon-and-epyc-parts
