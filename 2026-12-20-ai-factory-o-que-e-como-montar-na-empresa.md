---
title: "AI Factory: o que é e como montar uma fábrica de IA na empresa"
slug: "ai-factory-o-que-e-como-montar-na-empresa"
description: "AI Factory é a infraestrutura dedicada ao ciclo completo da IA. Veja o que é, a arquitetura de referência da NVIDIA e como dimensionar a sua on-premise."
date: "2026-12-20"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["AI Factory", "fábrica de IA", "RTX PRO Server", "Spectrum-X", "BlueField-3", "arquitetura de referência NVIDIA", "NVIDIA AI Enterprise"]
focus_keyword: "AI Factory"
link_terms: ["AI Factory", "fábrica de IA", "arquitetura de referência 2-8-5-200"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é uma AI Factory?"
    a: "É uma infraestrutura de computação especializada em todo o ciclo de vida da IA: preparação de dados, treinamento, fine-tuning e inferência em alto volume. Segundo a NVIDIA, o principal produto dela é inteligência, medida em throughput de tokens."
  - q: "Qual a diferença entre AI Factory e data center tradicional?"
    a: "O data center tradicional é feito para computação de uso geral e cargas diversas. A AI Factory é otimizada para cargas de IA, com GPUs, rede de alta banda entre servidores, storage para dados de IA e software de orquestração e inferência integrados."
  - q: "Quantas GPUs tem a arquitetura de referência RTX PRO AI Factory?"
    a: "Cada servidor tem 8 GPUs RTX PRO 6000 Blackwell Server Edition com 96 GB cada. A arquitetura cresce em unidades de 4 servidores (32 GPUs), com configurações de referência de 16 servidores (128 GPUs) e 32 servidores (256 GPUs)."
  - q: "Uma empresa média precisa de uma AI Factory completa?"
    a: "Nem sempre. Muitas começam com um único servidor de 4 ou 8 GPUs seguindo os mesmos princípios (rede, storage, Kubernetes e monitoramento) e expandem em unidades padronizadas quando a demanda cresce."
---

# AI Factory: o que é e como montar uma fábrica de IA na empresa

AI Factory (fábrica de IA) é a infraestrutura dedicada a todo o ciclo de vida da inteligência artificial: entrada e preparação de dados, treinamento, fine-tuning e inferência em alto volume. Diferente de um data center de uso geral, ela é projetada para produzir respostas de IA de forma contínua, e a NVIDIA mede sua produção em throughput de tokens. Na empresa, isso se traduz em servidores com GPU, rede de alta banda, storage e software de orquestração projetados como um sistema único.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **AI Factory** é a infraestrutura otimizada para o ciclo completo da IA, cuja saída é medida em tokens, não em VMs ou transações.
- A arquitetura de referência **RTX PRO AI Factory** da NVIDIA usa servidores **"2-8-5-200"**: 2 CPUs, 8 GPUs, 5 placas de rede de 200 Gb/s.
- Cada servidor tem **8 × RTX PRO 6000 Blackwell Server Edition (96 GB)**, ou seja, **768 GB de memória de GPU** por nó.
- A expansão é feita em **unidades de 4 servidores**, com referências de 16 servidores (128 GPUs) e 32 servidores (256 GPUs).
- Para uma empresa média, o caminho realista é começar com 1 ou 2 servidores e seguir o mesmo desenho modular.

## O que é uma AI Factory?

O termo foi popularizado pela NVIDIA a partir de 2024 e 2025. Na definição do glossário da empresa, AI Factory é uma infraestrutura de computação especializada, criada para gerar valor a partir de dados gerenciando todo o ciclo de vida da IA. O blog da NVIDIA resume a ideia: AI factories "fabricam inteligência em escala", transformando dados brutos em respostas em tempo real.

O ciclo tem quatro estágios principais:

1. **Pipeline de dados:** coletar, limpar e transformar dados da empresa em dados prontos para IA (documentos, bancos, imagens, logs).
2. **Treinamento e fine-tuning:** criar ou ajustar modelos com os dados próprios.
3. **Inferência:** servir os modelos para usuários, aplicações e agentes, com latência e concorrência controladas.
4. **Volante de dados (data flywheel):** o uso em produção gera novos dados que realimentam o ajuste dos modelos.

A mudança de mentalidade é medir a infraestrutura pelo que ela entrega: tokens por segundo, usuários atendidos e custo por resposta, e não apenas por núcleos ou terabytes instalados.

## Qual a diferença entre AI Factory e data center tradicional?

| Aspecto | Data center tradicional | AI Factory |
|---|---|---|
| Cargas | Diversas, uso geral (ERP, e-mail, VMs, bancos) | IA: dados, treino, fine-tuning, inferência |
| Processamento principal | CPU | GPU, com CPU e DPU de apoio |
| Rede | 10/25 GbE para usuários e storage | 200 a 400 Gb/s por GPU entre servidores |
| Métrica de produção | Disponibilidade, VMs, transações | Throughput de tokens, latência, custo por token |
| Software | Hipervisor e sistemas operacionais | Kubernetes, operadores de GPU, motores de inferência, MLOps |
| Densidade | Racks com média abaixo de 8 kW | Um servidor de 8 GPUs pode passar de 5 kW só em GPU |

Segundo a NVIDIA, a demanda por computação cresce também na inferência: técnicas de raciocínio em tempo de teste (test-time scaling) podem exigir até 100 vezes mais computação que a inferência tradicional. Por isso a fábrica de IA não é só um cluster de treino; a maior parte do tempo ela está servindo modelos.

## Como é a arquitetura de referência RTX PRO AI Factory?

Em maio de 2025, a NVIDIA anunciou os RTX PRO Servers como base para AI Factories corporativas, oferecidos por Dell, HPE, Lenovo, Cisco, Supermicro e outros fabricantes. Detalhamos esse tipo de servidor em [NVIDIA RTX PRO Server: o que é e quando escolher](https://blog.tyar.com.br/nvidia-rtx-pro-server-o-que-e-quando-escolher/). A arquitetura de referência publicada pela NVIDIA define cada nó assim:

| Componente | Especificação da arquitetura de referência |
|---|---|
| GPUs | 8 × RTX PRO 6000 Blackwell Server Edition, 96 GB GDDR7 cada (768 GB por nó) |
| Banda de memória | Até 1,6 TB/s por GPU (até 12,8 TB/s por nó) |
| CPU | 2 sockets (Intel Xeon ou AMD EPYC), mínimo 2,0 GHz e pelo menos 7 núcleos físicos por GPU |
| Memória RAM | Pelo menos 128 GB por GPU (mínimo de 1 TB por nó) |
| Rede leste-oeste | 4 × BlueField-3 SuperNIC, até 400 Gb/s cada |
| Rede norte-sul | 1 × DPU BlueField-3 |
| PCIe | Pelo menos um link Gen5 x16 por GPU |
| NVMe local | 1 TB por socket (inferência, HPC, dados) ou 2 TB por socket (deep learning) |
| Refrigeração | A ar |

A rede leste-oeste (entre servidores) tem mínimo recomendado de 200 Gb/s por GPU e recomendação de 400 Gb/s, sobre Ethernet Spectrum-X. Se você está planejando essa parte, veja [rede para servidor de IA: NICs e banda por GPU](https://blog.tyar.com.br/rede-para-servidor-de-ia-nics-e-banda-por-gpu/).

Além dos nós de GPU, a arquitetura prevê até 8 nós de plano de controle (cada um com 2 CPUs de 32 núcleos, ao menos 256 GB de DDR5 e DPU BlueField-3) e é voltada a implantações multiusuário com Kubernetes. A camada de orquestração é discutida em [Kubernetes com GPU para IA: GPU Operator e DRA](https://blog.tyar.com.br/kubernetes-com-gpu-para-ia-gpu-operator-e-dra/).

### E o software?

A NVIDIA associa a AI Factory ao NVIDIA AI Enterprise, aos microsserviços NIM e NeMo e aos AI Blueprints. O desenho de referência corporativo (Enterprise AI Factory) define camadas de software, serviços compartilhados e fronteiras de segurança, e lista categorias de parceiros: plataforma de IA e AgentOps, dados e recuperação, observabilidade, segurança e governança, plataforma cloud native e storage. O storage certificado inclui fabricantes como DDN, Dell, HPE, NetApp, Pure Storage, VAST Data e WEKA.

## Como dimensionar uma AI Factory na prática?

A arquitetura de referência cresce em **unidades escaláveis de 4 servidores**. Usando apenas os números oficiais:

| Configuração | Servidores | GPUs | Memória de GPU total |
|---|---|---|---|
| 1 nó | 1 | 8 | 768 GB |
| 1 unidade escalável | 4 | 32 | 3.072 GB |
| Referência média | 16 | 128 | 12.288 GB |
| Referência grande | 32 | 256 | 24.576 GB |

### Exemplo 1: empresa média começando

Uma empresa com chatbot interno, RAG sobre documentos e um copiloto de código raramente precisa de 32 servidores no primeiro ano. Um caminho comum é começar com **1 servidor de 8 GPUs** (ou até 4 GPUs) já com a mesma lógica da fábrica: rede preparada para expansão, storage separado para os dados, Kubernetes e monitoramento de GPU. Só as GPUs, com 8 × RTX PRO 6000 Server Edition no limite de 600 W, somam 4,8 kW, o que já exige checar energia e ar-condicionado da sala.

### Exemplo 2: vários times e cargas mistas

Quando treino, fine-tuning e inferência de vários departamentos competem pelas mesmas GPUs, a **unidade de 4 servidores (32 GPUs)** passa a fazer sentido. Aqui a rede leste-oeste de 400 Gb/s por GPU, o storage compartilhado e um agendador com filas e cotas deixam de ser opcionais.

### Exemplo 3: pesquisa ou desenvolvimento de modelos

Pré-treino de modelos ou fine-tuning de modelos grandes com muitos usuários aponta para as referências de 16 ou 32 servidores, ou para plataformas HGX/DGX com NVLink, que a própria NVIDIA indica para cargas de maior escala.

Para cargas de um ou dois usuários, ou para a fase de prova de conceito, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) costuma ser o primeiro degrau, antes de investir em servidores de rack.

## Erros comuns ao montar uma fábrica de IA

- **Comprar GPU sem desenhar a rede.** Servidores de 8 GPUs ligados por 25 GbE viram ilhas isoladas; a expansão exige refazer o cabeamento e os switches.
- **Esquecer o pipeline de dados.** Sem storage e processo para preparar dados, as GPUs ficam ociosas esperando entrada.
- **Tratar a fábrica como hardware apenas.** Sem Kubernetes ou Slurm, filas, cotas e observabilidade, poucos usuários monopolizam as GPUs. As ferramentas dessa camada estão em [MLOps on-premise: infraestrutura e ferramentas](https://blog.tyar.com.br/mlops-on-premise-infraestrutura-e-ferramentas/).
- **Subdimensionar a RAM do servidor.** A referência pede pelo menos 128 GB de RAM por GPU, ou 1 TB por nó de 8 GPUs.
- **Não medir produção em tokens.** Sem métricas de tokens por segundo e custo por resposta, fica impossível justificar a expansão ou comparar com a nuvem.
- **Ignorar energia e refrigeração.** Um único nó pode consumir mais que um rack corporativo inteiro.

## Como escolher o caminho certo

1. **Liste os casos de uso** (chatbot, RAG, análise de documentos, visão computacional, fine-tuning) e o número de usuários simultâneos.
2. **Defina o primeiro módulo**: 1 servidor, 1 unidade de 4 servidores ou uma workstation para prova de conceito.
3. **Projete rede e storage para a fase seguinte**, não só para a atual. Veja também [storage para IA: como dimensionar](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).
4. **Padronize o software**: drivers, Kubernetes, motor de inferência e monitoramento iguais em todos os nós.
5. **Valide a sala**: circuitos, nobreak, carga térmica e espaço em rack.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores, clusters e storage para IA com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. Com mais de 25 anos de experiência e mais de 3.600 projetos, ajudamos a definir o primeiro módulo da sua fábrica de IA e o caminho de expansão. Conheça as soluções de [infraestrutura para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [cluster de GPU](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [NVIDIA – What Is an AI Factory? (glossário)](https://www.nvidia.com/en-us/glossary/ai-factory/)
- [NVIDIA Blog – AI Factories Are Redefining Data Centers and Enabling the Next Era of AI](https://blogs.nvidia.com/blog/ai-factory)
- [NVIDIA – RTX PRO AI Factory Reference Architecture: Overview](https://docs.nvidia.com/enterprise-reference-architectures/rtx-pro-ai-factory/latest/overview.html)
- [NVIDIA – RTX PRO AI Factory Reference Architecture: Components](https://docs.nvidia.com/enterprise-reference-architectures/rtx-pro-ai-factory/latest/components.html)
- [NVIDIA – Enterprise AI Factory Reference Design](https://www.nvidia.com/en-eu/solutions/ai-factories/validated-design)
- [NVIDIA Newsroom – NVIDIA RTX PRO Servers Speed Trillion-Dollar Enterprise IT Industry Transition to AI Factories](https://nvidianews.nvidia.com/news/nvidia-rtx-pro-servers-speed-trillion-dollar-enterprise-it-industry-transition-to-ai-factories)
- [Upsite – Data Center Trends (Uptime Institute Global Data Center Survey 2024)](https://www.upsite.com/blog/data-center-trends-rack-density-rises-while-pue-and-outage-frequency-remain-flat/)
- [NVIDIA RTX PRO 6000 Blackwell Series – especificações](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000-family/)
