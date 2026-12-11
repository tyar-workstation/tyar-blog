---
title: "Confidential computing em GPU: como proteger IA on-premise"
slug: "confidential-computing-gpu-para-ia-on-premise"
description: "Confidential computing em GPU NVIDIA Hopper e Blackwell: requisitos de CPU (TDX, SEV-SNP), overhead medido em inferência e quando vale na IA on-premise."
date: "2026-12-11"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["confidential computing", "computação confidencial", "Intel TDX", "AMD SEV-SNP", "NVIDIA B200", "RTX PRO 6000", "atestação de GPU"]
focus_keyword: "confidential computing em GPU"
link_terms: ["confidential computing", "computação confidencial em GPU", "Intel TDX", "AMD SEV-SNP"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quais GPUs NVIDIA suportam confidential computing?"
    a: "A documentação da NVIDIA lista as gerações Hopper e Blackwell. Na tabela de plataformas suportadas aparecem, para Blackwell, a RTX PRO 6000 e a B200; para Hopper, os modos de GPU única e multi-GPU (PPCIe). Firmware e versões de CUDA são definidos na matriz de compatibilidade da NVIDIA."
  - q: "Confidential computing deixa a inferência de LLM mais lenta?"
    a: "Um pouco, e depende da configuração. Estudos publicados mediram de 1% a 3% de perda em B200 com a pilha bem ajustada, 2% a 3% em modelos de 20B a 70B na H100 e 10% a 12% em modelos de cerca de 1B. Com software de inferência sem ajustes, a perda chegou a 30% a 40% em Blackwell."
  - q: "Que processador o servidor precisa para usar GPU em modo confidencial?"
    a: "Uma CPU com ambiente de execução confiável para máquinas virtuais: Intel TDX (por exemplo, Xeon Emerald Rapids e Granite Rapids) ou AMD SEV-SNP (EPYC Milan, Genoa e Turin), além de placa-mãe com Secure Boot e suporte a esses recursos."
  - q: "Confidential computing substitui as medidas da LGPD?"
    a: "Não. É uma camada técnica que protege dados em uso contra quem administra o host. A LGPD continua exigindo base legal, controle de acesso, registro de operações e as demais medidas de segurança e governança."
---

# Confidential computing em GPU: como proteger IA on-premise

Confidential computing em GPU é o modo em que a placa de vídeo (NVIDIA Hopper ou Blackwell) trabalha dentro de uma máquina virtual protegida por hardware, com a memória da CPU criptografada (Intel TDX ou AMD SEV-SNP) e o tráfego entre CPU e GPU também criptografado. Assim, modelos, prompts e dados ficam protegidos enquanto estão em uso, inclusive contra quem administra o servidor. O custo é uma perda de desempenho que, em pilhas bem configuradas, fica na casa de um dígito percentual.

Este artigo detalha um tema do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Protege dados **em uso** (na RAM e na VRAM), complementando a criptografia em disco e em rede.
- Exige três peças compatíveis: GPU Hopper ou Blackwell, CPU com Intel TDX ou AMD SEV-SNP e uma pilha de software validada (firmware, driver, hipervisor e sistema operacional).
- Overhead medido: 1% a 3% em B200 com a pilha ajustada; 2% a 3% em modelos de 20B a 70B na H100; até 30% a 40% em configurações sem ajuste.
- O gargalo é a transferência CPU↔GPU criptografada, não o cálculo na GPU.
- Faz mais sentido em saúde, finanças, jurídico, ambientes compartilhados e quando um fornecedor exige proteção do próprio modelo.

## O que o confidential computing protege, na prática?

Criptografia em disco protege dados parados; TLS protege dados em trânsito. Faltava proteger o dado enquanto ele está sendo processado, quando fica em claro na RAM e na VRAM. É essa lacuna que o confidential computing cobre.

Na arquitetura da NVIDIA, a GPU é entregue por passthrough a uma máquina virtual confidencial (Trusted VM). A CPU isola e criptografa a memória dessa VM; a GPU, em modo CC, aceita apenas tráfego criptografado vindo dela. Segundo o estudo de desempenho em Hopper publicado no arXiv, os dados entre a memória criptografada da CPU e a memória da GPU passam por *bounce buffers* criptografados, e as GPUs também implementam atestação remota para verificar a identidade da placa e a autenticidade do firmware.

Na prática, isso permite:

- **Isolar o administrador do host:** quem tem acesso root ao hipervisor não consegue ler prompts, documentos ou pesos do modelo na memória.
- **Proteger modelos proprietários:** a NVIDIA mantém uma arquitetura de referência específica para implantar modelos proprietários em VMs confidenciais auto-hospedadas.
- **Comprovar o ambiente:** a atestação gera evidências de que a carga roda em hardware e firmware genuínos, o que ajuda em auditorias.

## Quais GPUs e CPUs suportam?

A página de plataformas suportadas da NVIDIA (documentação v1.0.0) resume assim:

| Geração da GPU | GPUs citadas | CPU / TEE | Modos |
|---|---|---|---|
| Hopper | Família Hopper (SKU não detalhado na tabela) | AMD Milan ou Genoa (SEV-SNP); Intel Emerald Rapids (TDX) | CC com GPU única; PPCIe (multi-GPU) |
| Blackwell | RTX PRO 6000, B200 | AMD SEV-SNP ou Intel TDX | CC com GPU única; CC multi-GPU (somente B200) |

Nos requisitos gerais, a NVIDIA cita Intel TDX "como Emerald Rapids e Granite Rapids" e AMD SEV-SNP "como Milan, Genoa e Turin", e recomenda placa-mãe configurável com Secure Boot e TDX ou SEV-SNP. Na tabela, o sistema hospedeiro é Ubuntu 26.04 e o convidado, Ubuntu 24.04 LTS. Versões de CUDA e firmware ficam na matriz de compatibilidade de IA segura.

Dois cuidados na hora de especificar:

1. **Confirme o modelo exato da GPU na matriz da NVIDIA.** A tabela não cita H200 nem B300, por exemplo. A comparação entre essas placas está em [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).
2. **Escolha o processador pensando no TEE.** A decisão entre Intel e AMD deixa de ser só núcleos e memória; veja os critérios gerais em [Xeon 6 ou AMD EPYC: qual processador para servidor](https://blog.tyar.com.br/xeon-6-ou-amd-epyc-qual-processador-para-servidor/).

A própria arquitetura de referência da NVIDIA traz um exemplo validado: servidor com dois AMD EPYC 9555, oito RTX PRO 6000 Blackwell Server Edition, memória na faixa de 1,5 TB e NVMe local. O documento avisa que o suporte "muda rapidamente" e que outras plataformas precisam da sua própria validação.

## Quanto desempenho se perde?

O cálculo na GPU não muda; o que custa é mover dados e comandos entre CPU e GPU com criptografia. Por isso modelos pequenos, lotes pequenos e o tempo até o primeiro token sofrem mais. Os números publicados:

| Estudo | Hardware | Resultado |
|---|---|---|
| Phala/Fudan/io.net (arXiv 2409.03992) | H100 NVL (SEV-SNP) e H200 NVL (TDX), vLLM | Overhead médio abaixo de 9%; Llama 3.1 8B perde 6,85% de vazão na H100 e o 70B, praticamente zero. TTFT do 8B sobe cerca de 19% |
| Intel (abril/2026) | H100 com Intel TDX, KVM | Modelos de ~1B perdem 10% a 12%; de 20B a 70B, 2% a 3%. Concorrência e batching aproximam o 1B da paridade |
| Confidential.ai (arXiv 2608.26575) | 8× B200 com Intel TDX | 1% a 3% em inferência com a pilha ajustada; 30% a 40% com pilhas sem ajuste; treino em 8 GPUs, 10% a 13% |

O estudo em Blackwell explica a diferença entre "ajustado" e "sem ajuste": cada submissão de trabalho à GPU passou de 3,45 µs para 15,7 µs com CC ligado. Software que lança muitos kernels pequenos (modo *eager*) sente isso; com CUDA graphs completos, o passo de decodificação ficou só 4% mais lento. A criptografia do NVLink reduziu o all-reduce do NCCL de 185 para 156 GB/s em quatro B200, o que pesa mais em modelos divididos entre várias GPUs. Já a banda CPU→GPU cai muito (de 51,6 para 3,5 GB/s no teste), mas isso afeta principalmente o carregamento do modelo.

Moral para o projeto: meça com o seu modelo e o seu motor de inferência. O método está em [benchmark de LLM: como medir TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/), e as diferenças entre motores em [vLLM, SGLang ou TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

## Quando vale a pena usar?

| Situação | Vale a pena? | Por quê |
|---|---|---|
| Hospital, banco, escritório jurídico com dados sensíveis | Sim, como camada extra | Reduz o risco de acesso indevido por administradores e terceiros de suporte |
| Servidor de IA compartilhado entre áreas ou clientes | Sim | Cada VM fica isolada da outra e do host |
| Modelo proprietário licenciado de terceiros | Frequentemente exigido | Protege os pesos do fornecedor dentro do seu datacenter |
| Colocation ou datacenter de terceiros | Sim | O dado fica protegido mesmo sem controle físico total do ambiente |
| Laboratório interno, dados públicos, uma única equipe | Geralmente não | Adiciona complexidade e overhead sem ganho proporcional |

Confidential computing não substitui governança. A LGPD exige medidas de segurança técnicas e administrativas (art. 46), e o modo CC é uma delas, ao lado de controle de acesso, logs e bases legais. Os demais cuidados estão em [LLM on-premise e LGPD: dados sensíveis](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/).

## Como dimensionar um servidor para IA confidencial?

O dimensionamento de GPU segue a mesma lógica de qualquer servidor de inferência (pesos + KV cache + concorrência), com alguns ajustes:

- **Reserve folga de desempenho.** Para modelos médios e grandes com batching, 5% a 10% de margem costuma cobrir o overhead publicado; para modelos pequenos com baixa concorrência, teste antes.
- **Planeje a virtualização.** A GPU vai inteira para a VM por passthrough. As diferenças para vGPU e MIG estão em [GPU passthrough ou vGPU para IA em máquinas virtuais](https://blog.tyar.com.br/gpu-passthrough-ou-vgpu-para-ia-em-maquinas-virtuais/).
- **Escolha a topologia certa.** PCIe, SXM, NVLink, MIG e firmware alteram o comportamento de segurança e desempenho, segundo a NVIDIA. Para várias GPUs em um modelo, considere o custo do NVLink criptografado.
- **Compre o conjunto validado.** CPU, placa-mãe, BIOS, firmware da GPU e versões de sistema precisam bater com a matriz da NVIDIA. Uma [configuração sob medida de servidor ou workstation para IA](https://workstations.tyar.com.br/) evita descobrir uma incompatibilidade depois da entrega.

## Erros comuns

- **Comprar a GPU antes de checar a CPU.** Uma GPU compatível em um servidor sem TDX ou SEV-SNP habilitável não roda em modo confidencial.
- **Medir o overhead com a pilha padrão e desistir.** O estudo em Blackwell mostra a diferença entre 30% a 40% sem ajuste e 1% a 3% com CUDA graphs e correções aplicadas.
- **Ignorar a atestação.** Sem verificar a evidência de atestação da CPU e da GPU, a carga roda criptografada, mas ninguém comprova que o ambiente é o esperado.
- **Achar que resolve tudo.** O modo CC não protege contra vazamento pela própria aplicação, prompts mal filtrados ou usuários com permissão excessiva.
- **Não documentar versões.** Atualizações de firmware, driver ou kernel podem tirar o ambiente da matriz suportada.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU para IA, combinando GPU, processador com TEE, placa-mãe, firmware e sistema dentro de plataformas homologadas. Com mais de 25 anos de experiência e mais de 3.600 projetos, partimos do modelo, da concorrência e dos requisitos de segurança para chegar a uma configuração validada. Veja as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – Confidential Computing: Supported Platforms](https://docs.nvidia.com/confidential-computing/virtual-machines/supported-platforms)
- [NVIDIA – Deploying Proprietary Models with Confidential Compute: Hardware and Platform Software Requirements](https://docs.nvidia.com/reference-architectures/deploying-proprietary-models-confidential-compute-self-hosted-vms/hardware-and-platform-software-requirements.md)
- [Zhu et al. – Confidential Computing on NVIDIA Hopper GPUs: A Performance Benchmark Study (arXiv 2409.03992)](https://arxiv.org/html/2409.03992v4)
- [Asad e Grunseid – Benchmarking Confidential Computing Performance on NVIDIA Blackwell GPUs (arXiv 2608.26575)](https://arxiv.org/pdf/2608.26575)
- [Intel – Confidential AI Performance with Intel TDX and NVIDIA H100 GPU: System Level Analysis](https://cdrdv2-public.intel.com/917058/Confidential-AI-Performance-Intel-TDX-NVIDIA-H100-System-Level-Analysis-917058-0100-20260409.pdf)
- [Lei nº 13.709/2018 (LGPD)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
