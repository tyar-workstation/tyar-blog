---
title: "Requisitos SolidWorks 2026: hardware mínimo e recomendado"
slug: "requisitos-solidworks-2026-hardware-minimo-e-recomendado"
description: "Requisitos do SolidWorks 2026: Windows 11, 16 GB de RAM (32 GB recomendados), GPU certificada e SSD. Veja o ideal por uso e o que muda no 2027."
date: "2026-12-14"
author: "Equipe Tyar"
category: "Workstations"
tags: ["requisitos SolidWorks 2026", "SolidWorks 2027", "placa de vídeo certificada", "Windows 11", "SolidWorks PDM", "SQL Server", "SolidWorks Simulation"]
focus_keyword: "requisitos solidworks 2026"
link_terms: ["requisitos do SolidWorks 2026", "computador para rodar SolidWorks", "SolidWorks em máquina virtual"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/workstations"
faq:
  - q: "Quais são os requisitos mínimos do SolidWorks 2026?"
    a: "Windows 11 64 bits (edições Pro ou Enterprise), processador x86_64 Intel 64 ou AMD64, 16 GB de RAM (32 GB recomendados), placa de vídeo e driver certificados pela Dassault Systèmes e SSD recomendado."
  - q: "O SolidWorks 2026 funciona no Windows 10?"
    a: "Não. Pela tabela de ciclo de vida da Dassault, o suporte ao Windows 10 64 bits terminou no SolidWorks 2025 SP5. Windows Home, Windows To Go e Mac com Boot Camp também não são suportados."
  - q: "Os requisitos do SolidWorks 2027 mudaram?"
    a: "Na parte de hardware, não: a tabela oficial repete x86_64, 16 GB de RAM (32 GB recomendados), placa certificada e SSD. As mudanças estão no software: só Office 2024 aparece listado e as versões de hipervisor ainda estão a anunciar."
  - q: "Posso rodar o SolidWorks em máquina virtual?"
    a: "Sim, em VMware vSphere ESXi 8.0.3 U3g, VMware Workstation 17.6.4, Hyper-V 2025 ou Parallels Desktop 26.0.1 no Mac, no caso do SolidWorks 2026. A Dassault avisa que é preciso GPU para desempenho adequado em ambiente virtualizado."
---

# Requisitos SolidWorks 2026: hardware mínimo e recomendado

Os requisitos oficiais do SolidWorks 2026 são **Windows 11 64 bits (Pro ou Enterprise)**, processador **x86_64 Intel ou AMD**, **16 GB de RAM com 32 GB recomendados**, **placa de vídeo e driver certificados** e **SSD**. Esse é o piso para o programa ser suportado. Para montagens grandes, simulação ou renderização, o recomendado na prática é 32 a 64 GB de RAM, CPU de clock alto e uma NVIDIA RTX PRO de faixa intermediária ou superior.

## Resumo rápido

- **Sistema:** só Windows 11 64 bits; o Windows 10 deixou de ser suportado no SolidWorks 2025 SP5, e edições Home não são suportadas.
- **RAM:** 16 GB mínimo e 32 GB recomendado pela Dassault; montagens grandes pedem 64 GB.
- **GPU:** a Dassault não exige um modelo, exige placa e driver **certificados**; GeForce fica fora da configuração suportada.
- **PDM e servidores:** SQL Server 2025 entrou no SolidWorks 2026 SP0; o SQL Server 2019 sai no 2026 SP5.
- **SolidWorks 2027:** o hardware exigido é o mesmo; a mudança é no software (Office 2024 apenas e hipervisores ainda a anunciar).

Este artigo foca nos requisitos e na checagem da máquina que você já tem. Para escolher uma máquina nova peça por peça, veja o guia de [workstation para SolidWorks: CPU, GPU e RAM](https://blog.tyar.com.br/workstation-para-solidworks-como-escolher/).

## Quais são os requisitos oficiais do SolidWorks 2026?

A tabela da Dassault Systèmes cobre as versões 2025, 2026 e 2027 lado a lado. Para o 2026, ela fica assim:

| Item | Requisito oficial do SolidWorks 2026 |
|---|---|
| Sistema operacional | Windows 11 64 bits (suportado desde o SW 2022 SP2) |
| Edições não suportadas | Windows Home, Windows To Go, Mac com Boot Camp |
| Processador | x86_64 (Intel 64 ou AMD64) |
| Memória RAM | 16 GB (32 GB recomendados) |
| RAM para PDM Contributor/Viewer ou Electrical Schematic | 8 GB (16 GB recomendados) |
| Placa de vídeo | Placas e drivers certificados |
| Armazenamento | SSD recomendado para melhor desempenho |
| Office (Word, Excel, PowerPoint) | 2021 e 2024, 64 bits recomendado |

Repare no que a tabela **não** diz: não há frequência mínima de CPU, número de núcleos, quantidade de VRAM nem espaço em disco. A Dassault delega a placa de vídeo à lista de certificação de hardware e deixa o resto para quem configura a máquina. É por isso que o "mínimo oficial" sozinho não serve para orçar uma workstation.

## E os requisitos do SolidWorks 2027?

A página de novidades da Dassault já apresenta o SolidWorks 2027, com atualizações em Design, PDM, Simulation, Flow Simulation, Plastics, Electrical e Visualize. Na tabela de requisitos, a coluna 2027 mantém o mesmo hardware do 2026. O que muda:

| Item | SolidWorks 2026 | SolidWorks 2027 |
|---|---|---|
| Processador e RAM | x86_64, 16 GB (32 GB rec.) | Igual |
| GPU e disco | Certificada, SSD recomendado | Igual |
| Office | 2021 e 2024 | Apenas 2024 |
| SQL Server 2019 | Suportado (CU22 obrigatório) | Fora da lista |
| VMware vSphere ESXi | 8.0.3 U3g | A anunciar |
| Hyper-V | 2025 | A anunciar |
| Parallels Desktop (Mac) | 26.0.1 | A anunciar |

Na prática: uma máquina que atende o 2026 atende o 2027 em hardware. O ponto de atenção é o software ao redor, principalmente quem ainda usa Office 2021 ou PDM sobre SQL Server 2019.

## Mínimo não é recomendado: quanto de máquina o uso real pede?

O mínimo garante que o programa abre com peças simples. Revendas e integradores do SolidWorks propõem patamares acima disso, ligados ao tamanho das montagens e ao uso de simulação.

### Memória RAM

A Puget Systems sugere cerca de **5 GB para o SolidWorks mais 20 vezes o tamanho da maior montagem** aberta. A Velocity Micro trata 32 GB como o mínimo prático em 2026 e indica 64 GB para montagens acima de 5.000 componentes únicos, para evitar que o sistema recorra ao disco como memória.

| Uso | RAM sugerida | Referência |
|---|---|---|
| Peças e montagens pequenas | 16 a 32 GB | Dassault (16/32 GB), GoEngineer (16 GB+) |
| Montagens médias, uso diário intenso | 32 GB | GoEngineer, Velocity Micro |
| Montagens com 5.000+ componentes, simulação | 64 GB ou mais | Velocity Micro, GoEngineer |

Exemplo: se a maior montagem do escritório tem 2 GB, a regra da Puget dá 5 + (20 × 2) = 45 GB. Na prática, 64 GB. Em simulações longas, vale avaliar se [memória ECC na workstation](https://blog.tyar.com.br/memoria-ecc-em-workstation-vale-a-pena/) compensa.

### Processador

A modelagem de peças e a reconstrução de features dependem principalmente da velocidade por núcleo. A GoEngineer aponta processadores de **3,3 GHz ou mais** em suas faixas. No teste divulgado pela Velocity Micro (rebuild de uma peça de 500 features, sem metodologia detalhada publicada), um Intel Core Ultra 9 285K levou 28,4 s, enquanto um Threadripper 9980X levou 35,2 s. No estudo estático de FEA com malha de 1,5 milhão de elementos, a ordem se inverteu: 112 s no Threadripper contra 164 s no Core Ultra 9.

Ou seja: para modelar, clock alto; para simular, núcleos e canais de memória. A comparação entre plataformas está em [Threadripper PRO ou Xeon 600: qual processador para workstation](https://blog.tyar.com.br/threadripper-pro-ou-xeon-600-processador-workstation/).

### Placa de vídeo

O requisito é ser certificada, não ser cara. A Velocity Micro não recomenda GeForce e escalona assim: RTX PRO 2000 Blackwell para montagens de até cerca de 1.000 componentes, RTX PRO 4000 Blackwell para 5.000 peças ou mais e RTX PRO 6000 Blackwell para renderização fotorrealista em 4K. A GoEngineer usa RTX PRO 3000, 4000 e 5000/6000 nas faixas básica, intermediária e avançada. Do lado AMD, a própria fabricante informa que as GPUs Radeon PRO e os processadores Ryzen AI PRO são certificados pelo SolidWorks; confira o modelo exato na lista de certificação antes de comprar.

### Disco

A Dassault recomenda SSD e a GoEngineer orienta manter pelo menos 10% do disco livre. Para a pasta de trabalho ativa, a Velocity Micro sugere NVMe; arquivos de projeto devem morar no servidor ou no PDM, com backup.

## Requisitos para SolidWorks PDM e servidores

Quem usa SolidWorks PDM precisa olhar também o servidor. A Dassault recomenda Windows Server para todos os produtos servidor do SolidWorks. Pelo ciclo de vida oficial:

| Componente | Início do suporte | Fim do suporte |
|---|---|---|
| Windows Server 2025 | SW 2025 SP3 | Ativo |
| Windows Server 2022 | SW 2022 SP4 | SW 2028 SP5 |
| Windows Server 2019 | SW 2019 SP3 | SW 2025 SP5 |
| SQL Server 2025 | SW 2026 SP0 | Ativo |
| SQL Server 2022 | SW 2023 SP2 | Ativo |
| SQL Server 2019 | SW 2020 SP0 | SW 2026 SP5 |

Quem ainda roda PDM em Windows Server 2019 já está fora do suporte no 2026. Quem está em SQL Server 2019 precisa planejar a migração antes de ir para o 2027. A GoEngineer pede ao menos 2,0 GHz de clock base no servidor de banco de dados do PDM, com o processador mais rápido possível. Para dimensionar a máquina do banco, o artigo [servidor para SQL Server: como dimensionar](https://blog.tyar.com.br/servidor-para-sql-server-como-dimensionar/) traz os critérios de CPU, RAM e disco.

## SolidWorks em máquina virtual ou no Mac

O SolidWorks 2026 tem suporte em VMware vSphere ESXi 8.0.3 U3g, VMware Workstation 17.6.4, Microsoft Hyper-V 2025 e Parallels Desktop 26.0.1 no Mac. A Dassault avisa que SolidWorks e eDrawings precisam de **GPU no ambiente virtualizado** para desempenho adequado, e o SolidWorks Composer não é suportado em virtualização. Mac com Boot Camp não é suportado.

## Como conferir se o seu computador roda o SolidWorks 2026

1. **Windows:** em Configurações > Sistema > Sobre, confirme Windows 11 64 bits e edição Pro ou Enterprise.
2. **RAM e CPU:** no Gerenciador de Tarefas, aba Desempenho, veja a memória total e a frequência do processador.
3. **Placa de vídeo e driver:** identifique o modelo e a versão do driver e compare com a lista de certificação de hardware do SolidWorks.
4. **Disco:** confirme que o sistema e o programa estão em SSD e que há ao menos 10% livre.
5. **Office e servidor:** confira a versão do Office e, se usar PDM, as versões de Windows Server e SQL Server.
6. **Maior montagem:** aplique a regra de 5 GB + 20 × o tamanho da montagem para ver se a RAM atende.

## Erros comuns

- **Comprar pelo mínimo oficial.** 16 GB de RAM é o piso de suporte, não a memória de quem abre montagens de produção.
- **Ficar no Windows 10.** Desde o 2025 SP5 ele está fora da lista; o mesmo vale para Windows Home.
- **Usar GeForce ou driver não certificado.** Funciona, mas fica fora da configuração suportada.
- **Escolher muitos núcleos lentos para modelar.** O rebuild favorece clock alto; núcleos só pagam com simulação.
- **Esquecer o PDM.** Windows Server 2019 e SQL Server 2019 têm data de saída; atualizar a workstation sem olhar o servidor trava a migração.

Antes de comprar, compare o seu cenário com o dos [requisitos do Revit 2027 e AutoCAD 2027](https://blog.tyar.com.br/requisitos-revit-2027-e-autocad-2027-hardware-minimo-e-ideal/) se a equipe usa as duas plataformas. Para configurar a máquina para a faixa certa sem pagar por recursos que o SolidWorks não usa, uma [workstation para SolidWorks sob medida](https://workstations.tyar.com.br/) parte do tamanho das suas montagens e do uso de simulação.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a workstations e servidores para engenharia, com mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues. A consultoria começa no primeiro contato: avaliamos versão do SolidWorks, tamanho das montagens, uso de Simulation e Visualize e o ambiente de PDM para indicar CPU, placa certificada, memória e armazenamento com marcas homologadas e suporte pós-venda.

Conheça as [Workstations da Tyar](https://tyar.com.br/produtos/workstations) e, para o PDM e o banco de dados, os [Servidores da Tyar](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [SOLIDWORKS: System Requirements](https://www.solidworks.com/support/system-requirements)
- [SOLIDWORKS: What's New in SOLIDWORKS 2027](https://www.solidworks.com/product/whats-new)
- [Velocity Micro: SOLIDWORKS 2026 System Requirements & Empirical Benchmarks](https://www.velocitymicro.com/blog/solidworks-2026-system-requirements-empirical-benchmarks/)
- [GoEngineer: Hardware Recommendations for SOLIDWORKS](https://www.goengineer.com/hardware-recommendations-for-solidworks)
- [Puget Systems: Hardware Recommendations for SOLIDWORKS](https://www.pugetsystems.com/solutions/cad-workstations/solidworks/hardware-recommendations/)
- [AMD: SOLIDWORKS e AMD](https://www.amd.com/en/ecosystem/isv/commercial-partners/solidworks.html)
