---
title: "Requisitos do Unreal Engine 5: hardware mínimo e recomendado"
slug: "requisitos-unreal-engine-5-hardware-minimo-e-recomendado"
description: "Requisitos oficiais do Unreal Engine 5 para Windows e macOS: CPU, RAM, VRAM, DirectX 12, Visual Studio, Xcode e o que Lumen e Nanite exigem da GPU."
date: "2026-12-09"
author: "Equipe Tyar"
category: "Workstations"
tags: ["requisitos unreal engine 5", "Unreal Engine 5.9", "Lumen", "Nanite", "Shader Model 6", "Visual Studio 2026", "Apple Silicon"]
focus_keyword: "requisitos unreal engine 5"
link_terms: ["requisitos do Unreal Engine 5", "GPU para Lumen", "Unreal Engine no Mac"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/workstations"
faq:
  - q: "Quais são os requisitos recomendados do Unreal Engine 5 no Windows?"
    a: "Segundo a Epic: Windows 11, processador quad-core Intel ou AMD de 2,5 GHz ou mais, 32 GB de RAM, 8 GB ou mais de memória de vídeo e placa compatível com DirectX 12 com drivers atualizados."
  - q: "O Unreal Engine 5 roda no Windows 10?"
    a: "Sim. O requisito mínimo de software para rodar o motor é Windows 10 versão 22H2 (64 bits) ou Windows 10 Enterprise 21H2. A recomendação de hardware da Epic, porém, considera Windows 11."
  - q: "Qual placa de vídeo é necessária para usar Lumen no Unreal Engine 5?"
    a: "Lumen, MegaLights e ray tracing por hardware pedem DirectX 12 com Shader Model 6 ativo no projeto e GPU NVIDIA RTX série 2000 ou mais nova, AMD RX 6000 ou mais nova, ou Intel Arc série A ou mais nova."
  - q: "Quanto de RAM o Unreal Engine 5 precisa no Mac?"
    a: "A documentação da Epic para macOS indica 16 GB como mínimo e 32 GB ou mais como recomendado, com Apple Silicon M3 recomendado e M1 ou M2 como mínimo, conforme os recursos de renderização usados."
  - q: "Quantos núcleos de CPU são indicados para compilar o Unreal Engine 5?"
    a: "Sem compilação distribuída, a Epic cita uma máquina de pelo menos 12 a 16 núcleos como base prática para compilar localmente. Para equipes, ela recomenda o Unreal Build Accelerator (UBA)."
---

# Requisitos do Unreal Engine 5: hardware mínimo e recomendado

Os requisitos recomendados do Unreal Engine 5 no Windows são **Windows 11, CPU quad-core de 2,5 GHz ou mais, 32 GB de RAM e GPU DirectX 12 com 8 GB de VRAM ou mais**. Para usar Lumen e ray tracing por hardware, a placa precisa ser **NVIDIA RTX 2000, AMD RX 6000, Intel Arc A ou mais nova**, com Shader Model 6 ativo. No Mac, a Epic recomenda Apple Silicon M3 e 32 GB de memória.

## Resumo rápido

- **Windows (recomendado):** Windows 11, quad-core de 2,5 GHz+, 32 GB de RAM, 8 GB+ de VRAM, DirectX 12.
- **Software mínimo:** Windows 10 22H2 (64 bits) para rodar o motor; Visual Studio 2026 para desenvolvimento geral.
- **Lumen, MegaLights e RT por hardware:** DirectX 12, SM6 e GPU RTX 2000 / RX 6000 / Arc A ou mais nova.
- **macOS:** mínimo Sonoma 14.5, M1 ou M2 e 16 GB; recomendado M3 e 32 GB ou mais; Xcode 26.0 no mínimo.
- **Compilação:** a Epic cita 12 a 16 núcleos como base prática para compilar localmente.

Este artigo reúne os requisitos oficiais e mostra como conferir se a máquina atual atende. Para transformar esses números em uma configuração de compra por perfil (programador, artista, virtual production), veja o guia de [workstation para Unreal Engine 5](https://blog.tyar.com.br/workstation-para-unreal-engine-5-como-escolher/).

## Quais são os requisitos do Unreal Engine 5 no Windows?

A página de especificações da Epic (documentação do Unreal Engine 5.9) traz uma tabela de **hardware recomendado** e, separadamente, os **requisitos mínimos de software**.

| Item | Recomendação oficial da Epic |
|---|---|
| Sistema operacional | Windows 11 |
| Processador | Quad-core Intel ou AMD, 2,5 GHz ou mais |
| Memória RAM | 32 GB |
| Memória de vídeo (VRAM) | 8 GB ou mais |
| Placa de vídeo | Compatível com DirectX 12, com drivers atualizados |

A Epic observa que alguns recursos ainda têm DirectX 11 como requisito mínimo, mas recomenda DirectX 12 para a maioria dos jogos.

### Requisitos mínimos de software

| Uso | Requisito |
|---|---|
| Rodar o motor | Windows 10 versão 22H2 (64 bits) ou Windows 10 Enterprise 21H2 (64 bits) |
| DirectX | DirectX End-User Runtimes (June 2010) |
| Desenvolver (C++) | Visual Studio 2026 para desenvolvimento geral; Visual Studio 2022 para Nintendo e AGDE abaixo da v26.1.102 |
| Editores alternativos | VS Code e Rider também são suportados |
| Desenvolvimento iOS | iTunes 12 ou superior |

O Microsoft Visual C++ 2015-2022 Redistributable já vem nos instaladores do motor. Na prática, quem vai mexer em C++ precisa planejar o Visual Studio 2026 junto com a máquina.

## O que Lumen, Nanite e MegaLights exigem da GPU?

É aqui que o "requisito mínimo" engana. Os recursos que definem o UE5 têm exigências próprias, mais altas que a tabela geral:

| Recurso | Sistema e API | GPU |
|---|---|---|
| Lumen (GI e reflexos), MegaLights | Windows 10 build 1909.1350+ com DirectX 12; SM6 ativo no projeto | NVIDIA RTX 2000+, AMD RX 6000+, Intel Arc A+ |
| Lumen com ray tracing por hardware | Exige SM6 nas Project Settings | Mesmas gerações acima |
| Nanite e Virtual Shadow Maps | DirectX 12 com atomics do Shader Model 6.6, ou Vulkan (VK_KHR_shader_atomic_int64); SM6 ativo (padrão em projetos novos) | Não há geração específica listada; drivers mais recentes |
| Temporal Super Resolution | Qualquer placa com Shader Model 5 | — |

Em resumo: uma GPU sem ray tracing por hardware até abre o editor, mas fica de fora de Lumen com RT por hardware e de MegaLights. Para compra nova, essa geração mínima é o piso.

## Quais são os requisitos do Unreal Engine 5 no Mac?

O UE5 roda nativamente em Apple Silicon desde a versão 5.2. A página de requisitos para macOS lista:

| Item | Mínimo | Recomendado |
|---|---|---|
| macOS | Sonoma 14.5 | Sequoia 15 (mais recente) |
| Processador | Apple Silicon M1 ou M2, conforme os recursos de renderização | Apple Silicon M3 |
| Memória | 16 GB | 32 GB ou mais |
| Vídeo | GPU compatível com Metal 1.2 | — |
| Xcode | Xcode 26.0 | Xcode 26.1.1 |

Dois alertas da própria Epic: o **Xcode 26.4 não é compatível** com o Unreal Engine, e no Mac **Nanite e Virtual Shadow Maps têm suporte beta** (M2 ou superior), enquanto **Lumen com RT por hardware e MegaLights são experimentais**. Para produção que depende desses recursos, o Windows com GPU RTX continua sendo a plataforma de referência.

## E o Linux?

A Epic mantém uma página própria de requisitos de desenvolvimento para Linux, que lista distribuição, kernel e versão do toolchain suportados em cada versão do motor. Como esses itens mudam a cada release, confira a página oficial antes de padronizar a imagem das máquinas.

## Mínimo, recomendado e o que um estúdio usa de verdade

O recomendado da Epic é o que abre o editor com conforto em projetos pequenos. A máquina que a própria Epic descreve como típica internamente é outra história:

| Componente | Recomendado oficial | Sistema típico na Epic (Lenovo P620) |
|---|---|---|
| CPU | Quad-core 2,5 GHz | Threadripper PRO 7985WX (3,2 a 5,1 GHz) |
| RAM | 32 GB | 256 GB DDR5-4800 RDIMM ECC |
| GPU | 8 GB de VRAM | NVIDIA RTX 4080 16 GB |
| Storage | Não especificado | SSD NVMe Gen4 de 2 TB (sistema) + 4 TB (dados) |
| Fonte | — | 1.400 W |

A distância entre as duas colunas explica por que tantas máquinas "dentro do requisito" travam no dia a dia. Uma estação de referência com 256 GB de RAM ECC é tipicamente de classe [workstation profissional](https://blog.tyar.com.br/workstation-profissional-o-que-e-quando-a-empresa-precisa/), não um PC de mesa comum. Se a equipe vai para 128 GB ou mais, vale avaliar se [memória ECC na workstation](https://blog.tyar.com.br/memoria-ecc-em-workstation-vale-a-pena/) faz sentido para o fluxo.

### Compilação: núcleos importam

A Epic recomenda o **Unreal Build Accelerator (UBA)** para compilação distribuída e diz que, sem uma solução distribuída, **12 a 16 núcleos** são a base prática para compilar localmente. Para programadores e técnicos de build, a escolha do processador pesa mais que a GPU; a comparação [Threadripper PRO ou Xeon para workstation](https://blog.tyar.com.br/threadripper-pro-ou-xeon-600-processador-workstation/) ajuda nessa decisão.

### Quanto espaço em disco o Unreal Engine 5 ocupa?

A Epic não publica um número oficial de espaço em disco na página de requisitos; o sistema de referência usa 6 TB em NVMe. Relatos de usuários no fórum oficial dão a ordem de grandeza: cerca de **70 GB** para uma instalação binária do 5.8.1 extraída no Linux e de **150 a 400 GB** para compilar o motor a partir do código-fonte, conforme opções de clone e plataformas. Some a isso projetos, Derived Data Cache e builds. SSD NVMe de 2 TB para sistema e motor, mais um NVMe separado para projetos, é um ponto de partida coerente com a referência da Epic.

## Como conferir se o seu PC atende

1. **Windows:** em Configurações > Sistema > Sobre, confira se é Windows 11 (ou Windows 10 22H2, no mínimo) 64 bits.
2. **CPU e RAM:** no Gerenciador de Tarefas, aba Desempenho, veja núcleos, clock base e memória total (32 GB é o recomendado).
3. **GPU:** rode `dxdiag` e confira a memória dedicada (8 GB ou mais) e o modelo. Se não for RTX 2000, RX 6000, Arc A ou mais nova, não haverá Lumen com RT por hardware nem MegaLights.
4. **Driver:** atualize para a versão mais recente; Nanite e VSM dependem disso.
5. **Projeto:** em Project Settings, confirme que o Shader Model 6 está ativo.
6. **Disco:** reserve espaço em SSD NVMe para motor, projeto e cache, não só para a instalação.

Se a máquina falha na GPU ou fica em 16 GB de RAM, normalmente compensa trocar em vez de remendar. Para configurar a faixa certa sem pagar por componentes ociosos, uma [workstation sob medida para Unreal Engine](https://workstations.tyar.com.br/) parte do perfil de cada usuário.

## Erros comuns

- **Ler o recomendado como ideal.** Quad-core e 32 GB abrem o editor; mundos grandes com Nanite e Lumen pedem muito mais RAM e VRAM.
- **Ignorar a geração da GPU.** 8 GB de VRAM numa placa sem RT por hardware não atendem Lumen com ray tracing nem MegaLights.
- **Esquecer o SM6.** Sem Shader Model 6 ativo no projeto, Nanite, VSM e Lumen com RT por hardware não funcionam como esperado.
- **Atualizar o Xcode sem checar.** No Mac, o Xcode 26.4 não é compatível; padronize a versão indicada.
- **Subestimar o disco.** Compilar do código-fonte pode consumir centenas de GB.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a workstations para Unreal Engine, com mais de 25 anos de experiência e mais de 18.700 máquinas entregues. Partimos dos requisitos da versão que a equipe usa e do perfil de cada usuário (compilação, criação de conteúdo, virtual production) para indicar a configuração com marcas homologadas, com consultoria desde o primeiro contato e suporte pós-venda.

Conheça as [workstations da Tyar](https://tyar.com.br/produtos/workstations). Para projetos de exibição em grandes superfícies, como museus e experiências imersivas, veja também o [MediaServer Watchout](https://tyar.com.br/produtos/mediaserver-watchout).

---

**Fontes:**
- [Epic Games – Hardware and Software Specifications for Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/hardware-and-software-specifications-for-unreal-engine)
- [Epic Games – macOS Development Requirements for Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/macos-development-requirements-for-unreal-engine)
- [Epic Games – Linux Development Requirements for Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/linux-development-requirements-for-unreal-engine)
- [Epic Games – Unreal Engine 5.2 brings native support for Apple Silicon](https://www.unrealengine.com/tech-blog/unreal-engine-5-2-brings-native-support-for-apple-silicon-and-other-developments-for-macos)
- [Fórum Unreal Engine – Storage required to install Unreal Engine 5.8.1](https://forums.unrealengine.com/t/storage-required-to-install-unreal-engine-5-8-1/2740177)
- [Fórum Unreal Engine – Required disk space to install UE5 from source](https://forums.unrealengine.com/t/required-disk-space-to-install-ue5-from-source/2742506)
