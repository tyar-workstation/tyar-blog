---
title: "Requisitos Isaac Sim e Omniverse: hardware para gêmeo digital"
slug: "requisitos-isaac-sim-e-omniverse-hardware-gemeo-digital"
description: "Requisitos do NVIDIA Isaac Sim e do Omniverse: CPU, RAM, VRAM e GPU mínima e ideal, por que A100 e H100 não servem e como dimensionar para robótica."
date: "2026-12-19"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["requisitos Isaac Sim", "NVIDIA Omniverse", "gêmeo digital", "Isaac Lab", "IA física", "RTX PRO 6000 Blackwell", "simulação de robótica"]
focus_keyword: "requisitos Isaac Sim"
link_terms: ["requisitos Isaac Sim", "NVIDIA Omniverse", "gêmeo digital industrial", "Isaac Lab"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual a configuração mínima para rodar o NVIDIA Isaac Sim?"
    a: "Pela documentação oficial atual, o mínimo é CPU Intel Core i7 de 7ª geração ou AMD Ryzen 5 com 4 núcleos, 32 GB de RAM, 50 GB de SSD e GPU GeForce RTX 4080 com 16 GB de VRAM, em Ubuntu 24.04/26.04 ou Windows 11."
  - q: "Qual a configuração ideal para o Isaac Sim?"
    a: "A coluna Ideal da NVIDIA indica CPU Intel Core i9/X-series ou AMD Ryzen 9/Threadripper com 16 núcleos, 64 GB de RAM, 1 TB de SSD NVMe e GPU RTX PRO 6000 Blackwell, com 48 GB ou mais de VRAM."
  - q: "Dá para rodar Isaac Sim em GPU A100 ou H100?"
    a: "Não. A documentação do Isaac Sim afirma que GPUs sem RT Cores, como A100 e H100, não são suportadas. Elas servem para treinar modelos, mas não para a simulação com renderização RTX."
  - q: "O Isaac Lab precisa de GPU RTX?"
    a: "Só quando há câmeras ou visualização. Segundo a documentação do Isaac Lab, a simulação headless com o motor Newton não exige hardware RTX, e a necessidade de RAM e VRAM depende da tarefa, do número de ambientes paralelos e das câmeras."
---

# Requisitos Isaac Sim e Omniverse: hardware para gêmeo digital

Os requisitos do NVIDIA Isaac Sim começam em uma GPU RTX com 16 GB de VRAM, 32 GB de RAM e CPU de 4 núcleos, e a configuração ideal recomendada pela NVIDIA é uma RTX PRO 6000 Blackwell com 48 GB ou mais, 64 GB de RAM, CPU de 16 núcleos e SSD NVMe de 1 TB. O ponto que mais pega em projetos corporativos: GPUs de datacenter sem RT Cores, como A100 e H100, não são suportadas pelo Isaac Sim.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Mínimo oficial do Isaac Sim: GeForce RTX 4080 (16 GB), 32 GB de RAM, 4 núcleos e 50 GB de SSD.
- Ideal oficial: RTX PRO 6000 Blackwell, 64 GB de RAM, 16 núcleos e 1 TB NVMe. Para o Omniverse em geral, a NVIDIA recomenda de 128 a 256 GB de RAM.
- A100 e H100 não rodam o Isaac Sim: a simulação usa renderização RTX e exige RT Cores.
- Cenas com muitas câmeras e sensores são as que mais consomem VRAM; o treino com Isaac Lab soma RAM e VRAM.
- O driver importa: a NVIDIA publica as versões testadas (R595 na versão atual) e recomenda segui-las.

## O que são Isaac Sim, Omniverse e Isaac Lab?

O **Omniverse** é a plataforma da NVIDIA para aplicações 3D baseadas em OpenUSD, usada em gêmeos digitais de fábricas, armazéns e prédios, e na geração de dados sintéticos para treinar modelos de visão. O **Isaac Sim** é o simulador de robótica construído sobre o Omniverse: reproduz robôs, sensores (câmeras, LiDAR) e física para testar e treinar antes de ir para o chão de fábrica. O **Isaac Lab** é o framework de aprendizado por reforço e imitação que roda milhares de simulações em paralelo para treinar políticas de robôs.

Na prática, é o hardware de um projeto de "IA física": a empresa simula a linha, gera imagens sintéticas para os modelos de inspeção e treina o robô em ambiente virtual. Os modelos que saem dali vão rodar nas câmeras e máquinas, como descrevemos em [visão computacional na indústria: como dimensionar o hardware](https://blog.tyar.com.br/visao-computacional-na-industria-hardware/).

## Quais são os requisitos oficiais do Isaac Sim?

A tabela abaixo é da documentação atual do Isaac Sim (página atualizada em dezembro de 2026, já referenciando a versão 6.3), para x86_64:

| Componente | Mínimo | Bom | Ideal |
|---|---|---|---|
| Sistema operacional | Ubuntu 24.04/26.04, Windows 11 | Ubuntu 24.04/26.04, Windows 11 | Ubuntu 24.04/26.04, Windows 11 |
| CPU | Intel Core i7 (7ª ger.), AMD Ryzen 5 | Intel Core i7 (9ª ger.), AMD Ryzen 7 | Intel Core i9/X-series, AMD Ryzen 9/Threadripper ou superior |
| Núcleos | 4 | 8 | 16 |
| RAM | 32 GB | 64 GB | 64 GB |
| Armazenamento | 50 GB SSD | 500 GB SSD | 1 TB SSD NVMe |
| GPU | GeForce RTX 4080 | GeForce RTX 5080 | RTX PRO 6000 Blackwell |
| VRAM | 16 GB | 16 GB | 48 GB |
| Driver testado | Linux 595.58.03 / Windows 595.97 | idem | idem |

Há também uma opção ARM: o NVIDIA DGX Spark, com DGX OS 7. Se esse equipamento está no seu radar, avaliamos os limites dele em [NVIDIA DGX Spark: vale a pena para empresas?](https://blog.tyar.com.br/nvidia-dgx-spark-vale-a-pena-para-empresas/).

A própria NVIDIA avisa que a tabela é um piso. A documentação diz que GPUs com menos de 16 GB "podem ser insuficientes" para cenas complexas que renderizam mais de 16 megapixels por quadro, que "fluxos com grande número de sensores são particularmente afetados" e que o Isaac Lab "exigirá RAM e VRAM adicionais para treino".

## E os requisitos do Omniverse para gêmeo digital?

Para aplicações Omniverse Kit (visualizadores e gêmeos digitais), a página de requisitos técnicos da NVIDIA indica:

| Item | Requisito Kit | Recomendado (x64) |
|---|---|---|
| CPU | Intel Xeon ou Core i7/i9, AMD Threadripper ou Ryzen, 16+ núcleos | — |
| RAM | 16 GB | 128 a 256 GB |
| GPU | GeForce RTX 3070 | RTX PRO 6000 Blackwell |
| Armazenamento | 250 GB | 1 TB NVMe ou mais |
| Sistema | Windows 11 ou Ubuntu 22.04/24.04/26.04 | idem |

A NVIDIA ressalva que a RAM recomendada "depende do tamanho da carga de trabalho". Um gêmeo digital de uma planta inteira, com modelos CAD convertidos para USD, pesa muito mais que a cena de um robô isolado, e por isso o salto de 16 GB para 128 a 256 GB.

## Por que A100 e H100 não servem para Isaac Sim?

O texto da documentação é direto: "GPUs sem RT Cores (A100, H100) não são suportadas". O Isaac Sim simula câmeras e LiDAR com renderização por ray tracing (RTX), que depende dos RT Cores. A100 e H100 são aceleradores de computação: excelentes para treinar modelos, mas sem esse hardware. No Omniverse, a NVIDIA diz que rodar em GPUs não RTX é possível "sem nenhuma garantia de suporte", e a tabela de recursos mostra Hopper e A100 sem DLSS Ray Reconstruction, Frame Generation e outros recursos de renderização.

Isso tem consequência de compra. Uma empresa que já tem um servidor HGX para LLMs não vai usá-lo para o gêmeo digital. As diferenças entre essas famílias estão em [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/). Para quem precisa juntar simulação, renderização e IA no mesmo equipamento, a NVIDIA posiciona o **RTX PRO Server**, com até 8 GPUs RTX PRO 6000 Blackwell Server Edition, explicitamente para IA industrial e física, Omniverse, dados sintéticos e robótica. Detalhamos a plataforma em [NVIDIA RTX PRO Server: o que é e quando escolher](https://blog.tyar.com.br/nvidia-rtx-pro-server-o-que-e-quando-escolher/).

Cada RTX PRO 6000 Blackwell Server Edition tem 96 GB de GDDR7 com ECC, 188 RT Cores de 4ª geração, quatro codificadores e quatro decodificadores de vídeo, suporte a MIG com até quatro instâncias e consumo de até 600 W.

## O Isaac Lab tem os mesmos requisitos?

Não exatamente. Na documentação atual, o Isaac Lab 3.0 usa o motor de física Newton por padrão e o Isaac Sim passou a ser opcional. A documentação afirma que "a simulação headless com Newton não exige hardware RTX"; câmeras e visualização interativa, sim. Os demais pontos:

- GPU NVIDIA Turing ou mais recente (compute capability 7.5+), por causa do CUDA 13.
- Drivers 595.58.03 (Linux x86_64) e 595.97 (Windows).
- RAM e VRAM "dependem da tarefa, do número de ambientes paralelos e da carga de câmeras"; não há número fixo.

Em outras palavras, o treino de políticas sem câmera pode aproveitar GPUs de computação. Quando a política aprende com imagens (o caso comum em manipulação e inspeção), a GPU precisa de RT Cores e de bastante VRAM, e a conta volta para a família RTX PRO.

## Exemplos de dimensionamento

Pontos de partida que usam os requisitos oficiais como base; valide com a sua cena e o número de sensores:

| Cenário | Configuração inicial |
|---|---|
| Estudo e protótipo de um robô, poucas câmeras | Workstation com GPU RTX de 16 GB ou mais, 8 núcleos, 64 GB de RAM, 500 GB SSD (coluna "Bom") |
| Engenharia de robótica, cenas com vários sensores e Isaac Lab | Workstation com RTX PRO 6000 Blackwell (96 GB), 16 núcleos ou mais, 128 GB de RAM, NVMe de 2 TB |
| Gêmeo digital de planta + geração de dados sintéticos | Workstation ou servidor com RTX PRO 6000, 128 a 256 GB de RAM (recomendação Omniverse) e storage NVMe |
| Vários times, treino em lote e simulação compartilhada | Servidor RTX PRO com várias GPUs, MIG para dividir placas e rede de alta banda |

Para os perfis de workstation, uma [workstation para IA e simulação sob medida](https://workstations.tyar.com.br/) permite ajustar GPU, RAM e NVMe ao tamanho real das cenas. A escolha entre as versões da RTX PRO 6000 (Workstation, Max-Q e Server Edition) muda consumo, refrigeração e quantas GPUs cabem por máquina; comparamos em [RTX PRO 6000: Max-Q, Workstation ou Server Edition](https://blog.tyar.com.br/rtx-pro-6000-workstation-max-q-ou-server-edition/).

## Erros comuns

- **Comprar pela coluna "Mínimo".** Ela roda tutoriais. Projetos com várias câmeras, LiDAR e cenas de fábrica pedem a coluna "Ideal" ou mais.
- **Reaproveitar servidor A100/H100 para simulação.** Sem RT Cores, o Isaac Sim não é suportado.
- **Ignorar a RAM do sistema.** A conversão de CAD para USD e cenas grandes consomem RAM; a NVIDIA recomenda até 256 GB para o Omniverse.
- **Usar driver aleatório.** A NVIDIA publica as versões testadas; drivers mais novos "podem funcionar", mas não foram validados.
- **Esquecer o storage.** Assets USD, datasets sintéticos e checkpoints de treino crescem rápido; NVMe local acelera o carregamento das cenas.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, de workstations com GPUs RTX PRO para engenharia de robótica a servidores com várias GPUs para gêmeos digitais e dados sintéticos. Com mais de 25 anos de experiência e mais de 3.600 projetos, partimos do tamanho das cenas, do número de sensores e do volume de treino para definir GPU, RAM, storage e rede, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e as [workstations para simulação e IA](https://tyar.com.br/produtos/workstations).

---

**Fontes:**

- [NVIDIA – Isaac Sim Requirements](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html)
- [NVIDIA – Omniverse Technical Requirements](https://docs.omniverse.nvidia.com/ov/latest/common/technical-requirements.html)
- [NVIDIA – Isaac Lab Installation](https://isaac-sim.github.io/IsaacLab/main/source/isaaclab/installation.html)
- [NVIDIA – RTX PRO Server](https://www.nvidia.com/en-us/data-center/products/rtx-pro-server/)
- [NVIDIA – RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
- [NVIDIA Developer Forums – Isaac Sim + Newton Physics on H100 GPU](https://forums.developer.nvidia.com/t/isaac-sim-newton-physics-on-h100-gpu/370921)
