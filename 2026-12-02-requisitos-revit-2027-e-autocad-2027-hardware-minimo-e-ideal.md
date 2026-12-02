---
title: "Requisitos do Revit 2027 e AutoCAD 2027: hardware mínimo e ideal"
slug: "requisitos-revit-2027-e-autocad-2027-hardware-minimo-e-ideal"
description: "Requisitos oficiais do Revit 2027 e do AutoCAD 2027: Windows, CPU, RAM, VRAM, espaço em disco e o que muda em relação ao 2026. Veja se seu PC atende."
date: "2026-12-02"
author: "Equipe Tyar"
category: "Workstations"
tags: ["requisitos Revit 2027", "requisitos AutoCAD 2027", "Windows 11", ".NET 10", "DirectX 12", "VRAM", "toolsets AutoCAD"]
focus_keyword: "requisitos revit 2027"
link_terms: ["requisitos do Revit 2027", "requisitos do AutoCAD 2027", "quanto espaço ocupa o AutoCAD"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/workstations"
faq:
  - q: "O Revit 2027 roda no Windows 10?"
    a: "Não está previsto. A Autodesk lista apenas o Windows 11 64 bits nos requisitos do Revit 2027 e do Revit LT 2027. O Windows 10 aparece nos requisitos do Revit 2026 e anteriores."
  - q: "Quanto espaço o AutoCAD 2027 ocupa no disco?"
    a: "O AutoCAD 2027 pede 10 GB, com SSD sugerido. Os toolsets especializados pedem mais: 20 GB para Architecture, Electrical e Map 3D, 21 GB para MEP e 12 GB para Mechanical e Plant 3D."
  - q: "Qual a memória RAM mínima do Revit 2027?"
    a: "16 GB no nível mínimo, para modelos de cerca de 300 MB em disco. A Autodesk indica 32 GB ou mais para modelos de até cerca de 600 MB e 64 GB ou mais para modelos de até cerca de 1 GB."
  - q: "Placa de vídeo com 4 GB de VRAM serve para Revit e AutoCAD 2027?"
    a: "Serve só para o nível mínimo do Revit, e a Autodesk não recomenda Accelerated Graphics nessa configuração. No AutoCAD 2027, o recomendado é GPU com 8 GB, 106 GB/s de largura de banda e DirectX 12."
---

# Requisitos do Revit 2027 e AutoCAD 2027: hardware mínimo e ideal

Os requisitos do Revit 2027 exigem **Windows 11 64 bits**, processador Intel ou AMD de **2 GHz ou mais**, **16 GB de RAM** no mínimo (32 a 64 GB para modelos maiores), GPU com DirectX 11 e de 4 a 8 GB de VRAM, além de **30 GB para instalação e 100 GB livres** para temporários. O AutoCAD 2027 roda com 8 GB de RAM e GPU de 2 GB, mas a Autodesk recomenda **32 GB, CPU de 3+ GHz e GPU de 8 GB com DirectX 12**. Abaixo, a tabela completa, o que mudou e como conferir se a sua máquina atende.

## Resumo rápido

- **Sistema:** o Revit 2027 lista apenas Windows 11 64 bits; a nota de instalação do AutoCAD 2027 exige uma versão do Windows ainda suportada pela Microsoft.
- **RAM:** Revit 2027 em três faixas (16, 32 e 64 GB) ligadas ao tamanho do modelo; AutoCAD 2027 com 8 GB básico e 32 GB recomendado.
- **GPU:** 4, 6 e 8 GB de VRAM nas faixas do Revit; 8 GB, 106 GB/s e DirectX 12 no "recomendado" do AutoCAD.
- **Disco:** AutoCAD 10 GB; toolsets de 12 a 21 GB; Revit 30 GB mais 100 GB livres para temporários.
- **Mínimo não é ideal:** o mínimo abre o programa; quem trabalha com modelos federados ou nuvem de pontos precisa da faixa alta.

Se o objetivo é montar uma máquina nova, o nosso guia de [workstation para Revit e AutoCAD](https://blog.tyar.com.br/workstation-para-revit-e-autocad-como-escolher/) traduz esses números em configurações por perfil. Este artigo foca nos requisitos oficiais e na checagem do que você já tem.

## Quais são os requisitos do Revit 2027?

A Autodesk divide o Revit 2027 em três níveis. O que muda entre eles é principalmente a memória, a VRAM e o tamanho do modelo que cada configuração suporta.

| Item | Mínimo | Value | Performance |
|---|---|---|---|
| Sistema operacional | Windows 11 64 bits | Windows 11 64 bits | Windows 11 64 bits |
| Processador | Intel ou AMD, 2 GHz+ de clock base | Igual | Igual |
| Memória RAM | 16 GB | 32 GB ou mais | 64 GB ou mais |
| Modelo suportado (em disco) | ~300 MB | ~600 MB | ~1 GB |
| Resolução mínima | 1280 x 1024 | 1680 x 1050 | 1920 x 1200 |
| Vídeo | DirectX 11, Shader Model 5 | Igual | Igual |
| VRAM | 4 GB recomendados | 6 GB | 8 GB |
| Accelerated Graphics | Não recomendado | 8 GB+, OpenGL 4.5+ | 8 GB+, OpenGL 4.5+ |
| Banda para Cloud Worksharing | 5 Mbps | 10 Mbps | 25 Mbps |

Valem para todos os níveis: 30 GB para instalação, 100 GB livres recomendados para arquivos temporários, .NET 10, Desktop Connector 16.x ou superior e internet para registrar a licença. Quem usa Cloud Worksharing precisa reservar no disco local **três vezes** o tamanho total dos arquivos RVT dos projetos que acessa. A Autodesk também avisa que modelos criados em versões anteriores podem consumir mais memória na atualização única para o formato 2027.

O **Revit LT 2027** segue a mesma base: Windows 11, 16 GB de RAM, 4 GB de VRAM recomendados (6 GB ou mais para Accelerated Graphics), 30 GB de instalação e 100 GB para temporários.

## Quais são os requisitos do AutoCAD 2027?

| Item | Básico | Recomendado |
|---|---|---|
| Processador | 2,5–2,9 GHz, 8 núcleos lógicos | 3+ GHz base, 4+ GHz turbo |
| Memória RAM | 8 GB | 32 GB |
| Placa de vídeo | 2 GB, 29 GB/s, DirectX 11 | 8 GB, 106 GB/s, DirectX 12 |
| Resolução | 1920 x 1080 | Até 3840 x 2160 com placa "recomendada" |
| Disco | 10 GB (SSD sugerido) | 10 GB (SSD sugerido) |

Para conjuntos grandes de dados, nuvens de pontos e modelagem 3D, a Autodesk lista um patamar adicional: **32 GB de RAM ou mais**, 6 GB livres além da instalação e placa de classe workstation com **12 GB de VRAM ou mais** e saída 4K. É esse o número que interessa a quem trabalha com levantamento a laser ou ReCap.

Outro detalhe: os estilos visuais "Fast" só são habilitados com **DirectX 12 Feature Level 12_0**. Uma placa antiga pode até rodar o AutoCAD, mas fica sem esse modo.

### Quanto espaço ocupa o AutoCAD 2027 com toolsets?

Essa é uma dúvida frequente, porque a instalação muda bastante conforme o pacote:

| Produto | Espaço em disco | RAM (básico / recomendado) |
|---|---|---|
| AutoCAD 2027 | 10 GB | 8 / 32 GB |
| AutoCAD Architecture | 20 GB | 16 / 32 GB |
| AutoCAD MEP | 21 GB | 16 / 32 GB |
| AutoCAD Electrical | 20 GB | 16 / 32 GB |
| AutoCAD Map 3D | 20 GB | 16 / 32 GB |
| AutoCAD Mechanical | 12 GB | 16 / 32 GB |
| AutoCAD Plant 3D | 12 GB | 32 GB para modelagem 3D |
| AutoCAD Raster Design | 1 GB | Não informado |
| Revit 2027 | 30 GB + 100 GB para temporários | 16 / 32 / 64 GB |

Some tudo o que a equipe usa. Um usuário com AutoCAD, Architecture, MEP e Revit já passa de 80 GB só em instalação, sem contar temporários, cache de nuvem e bibliotecas. O AutoCAD Electrical ainda pede Microsoft Access 365 Runtime ou Office 2016 de 64 bits.

## O que mudou do 2026 para o 2027?

- **Windows 10 saiu do Revit.** O Revit 2026 ainda aceitava Windows 10 (versão 1809 ou posterior); o 2027 lista só Windows 11. A página de produto do AutoCAD 2027 ainda cita Windows 10 e 11, mas a nota de instalação exige uma versão "atualmente suportada pela Microsoft", e o suporte do Windows 10 terminou em 14 de outubro de 2025.
- **.NET 10.** Revit 2027, AutoCAD 2027 e AutoCAD LT 2027 instalam o .NET 10, que também depende de Windows suportado.
- **Mac exige mais.** Para rodar Revit 2027 via Parallels, o Mac precisa de macOS 13.7 ou superior e 32 GB de memória; o Accelerated Graphics não é suportado nesse cenário.
- **RAM do Revit não mudou.** As faixas de 16, 32 e 64 GB são as mesmas desde o Revit 2023, segundo levantamento da RenderAHouse. A VRAM escalonada (4, 6 e 8 GB) começou no 2026.

Na prática, a mudança que mais pega empresas é o sistema operacional: máquinas que não receberam o Windows 11 (por exemplo, por falta de TPM 2.0 ou por processador fora da lista da Microsoft) ficam fora do Revit 2027.

## Como conferir se o seu PC atende

1. **Windows:** em Configurações > Sistema > Sobre, confira se é Windows 11 64 bits.
2. **RAM e CPU:** no Gerenciador de Tarefas, aba Desempenho, veja a memória total, o clock base do processador e quantos processadores lógicos ele tem.
3. **GPU e DirectX:** rode `dxdiag` e, na aba Exibir, confira a memória dedicada (VRAM) e os níveis de recurso; precisa aparecer 12_0 para os estilos "Fast" do AutoCAD.
4. **Disco:** confira se sobram ao menos 100 GB livres no SSD para os temporários do Revit, além do espaço de instalação.
5. **Maior modelo:** abra a pasta do maior projeto .rvt (somando vínculos) e compare o tamanho com as faixas de 300 MB, 600 MB e 1 GB.

Se falhar no Windows 11 por hardware, ou ficar abaixo de 32 GB de RAM com modelos médios, normalmente compensa mais trocar a máquina do que remendar. Para decidir entre linhas, vale ler também [workstation ou PC gamer para trabalho](https://blog.tyar.com.br/workstation-ou-pc-gamer-para-trabalho/).

## Mínimo, recomendado e ideal: como interpretar

O "mínimo" da Autodesk garante que o programa abre e funciona com modelos pequenos. Ele não considera o que acontece no dia a dia: Revit aberto junto com AutoCAD, Navisworks, navegador e videoconferência. Por isso a leitura mais segura é esta:

| Perfil | Ponto de partida |
|---|---|
| 2D no AutoCAD | Recomendado do AutoCAD: 3+ GHz, 32 GB, GPU 8 GB DirectX 12, SSD |
| BIM com modelos até ~600 MB | Faixa Value do Revit com folga: 32–64 GB, GPU 6–8 GB |
| BIM com modelos de ~1 GB ou federados | Faixa Performance: 64 GB ou mais, GPU 8 GB+ |
| Nuvem de pontos e 3D pesado | Patamar de grandes conjuntos: 32 GB+, GPU workstation 12 GB+, 4K |

Na hora de configurar a máquina para a faixa certa, uma [workstation sob medida para Revit e AutoCAD](https://workstations.tyar.com.br/) evita pagar por núcleos que o software não usa. Para quem pensa em 64 GB ou mais, avalie também se [memória ECC na workstation](https://blog.tyar.com.br/memoria-ecc-em-workstation-vale-a-pena/) faz sentido para o seu fluxo.

## Erros comuns

1. **Comprar pelo mínimo.** 16 GB de RAM atende o nível de entrada do Revit, não um escritório com modelos vinculados.
2. **Ignorar o Windows 11.** Uma máquina boa, mas presa no Windows 10, não está na lista do Revit 2027.
3. **Olhar só a quantidade de VRAM.** O AutoCAD 2027 também especifica largura de banda (106 GB/s) e DirectX 12 com Feature Level 12_0.
4. **Esquecer os temporários e o cache de nuvem.** 100 GB livres e o triplo dos RVT em Cloud Worksharing somem rápido num SSD de 500 GB.
5. **Guardar o projeto só no disco local.** Centralize arquivos em storage com backup; o artigo [NAS ou SAN: qual storage escolher](https://blog.tyar.com.br/nas-ou-san-qual-storage-escolher-empresa/) ajuda a definir o modelo.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a workstations para escritórios de arquitetura, engenharia e construção, com mais de 25 anos de experiência e mais de 18.700 máquinas entregues. Analisamos os requisitos das versões que a equipe usa, o tamanho dos modelos e o fluxo de trabalho para indicar a configuração com marcas homologadas, e acompanhamos o pós-venda.

👉 Veja as [workstations da Tyar](https://tyar.com.br/produtos/workstations) e, para centralizar projetos e backups, nossas soluções de [storage](https://tyar.com.br/produtos/storage).

---

**Fontes:**
- [Autodesk – Revit: product details e requisitos de sistema 2027](https://www.autodesk.com/products/revit/product-details)
- [Autodesk – AutoCAD: product details e requisitos de sistema 2027, incluindo toolsets](https://www.autodesk.com/products/autocad/product-details)
- [Autodesk – Installation Requirements AutoCAD 2027](https://help.autodesk.com/cloudhelp/2027/ENU/AutoCAD-ReleaseNotes/files/installation/INSTALLATION_REQUIREMENTS_AUTOCAD_2027.html)
- [Autodesk – Installation Requirements AutoCAD LT 2027](https://help.autodesk.com/cloudhelp/2027/ENU/AutoCAD-LT-ReleaseNotes/files/installation/INSTALLATION_REQUIREMENTS_AUTOCADLT_2027.html)
- [Microsoft – Windows 10 support has ended on October 14, 2025](https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025)
- [RenderAHouse – Revit System Requirements 2027 e versões anteriores](https://www.renderahouse.com/blog/revit-system-requirements)
