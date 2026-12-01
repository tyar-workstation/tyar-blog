---
title: "Servidor para fine-tuning de LLM: GPU, VRAM e RAM necessárias"
slug: "servidor-para-fine-tuning-de-llm-gpu-vram-e-ram"
description: "Quanta VRAM, quantas GPUs e quanta RAM um servidor para fine-tuning de LLM precisa? Veja as contas para QLoRA, LoRA e DeepSpeed ZeRO por tamanho de modelo."
date: "2026-12-01"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["servidor para fine-tuning", "fine-tuning de LLM", "DeepSpeed ZeRO", "CPU offload", "QLoRA", "VRAM", "RAM do servidor"]
focus_keyword: "servidor para fine-tuning"
link_terms: ["servidor para fine-tuning", "DeepSpeed ZeRO", "CPU offload", "RAM para fine-tuning"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual GPU preciso para fazer fine-tuning de um LLM de 8B?"
    a: "Com QLoRA em 4 bits, a Unsloth indica no mínimo 6 GB de VRAM; com LoRA em 16 bits, 22 GB. Uma GPU de 48 GB ou 96 GB atende com folga para batch e contexto maiores. O fine-tuning completo do mesmo modelo exige cerca de 144 GB só em estados de treino, o que pede várias GPUs ou offload."
  - q: "Quanta memória RAM o servidor de fine-tuning precisa?"
    a: "Depende da técnica. Sem offload, a RAM é usada sobretudo para carregar o modelo e os dados. Com DeepSpeed ZeRO-2 e otimizador na CPU, a documentação estima parâmetros × 16 × 1,5 bytes por nó: cerca de 192 GB para um modelo de 8B e 1,68 TB para 70B em um nó de 4 GPUs."
  - q: "Dá para fazer fine-tuning de 70B em um único servidor?"
    a: "Sim, com LoRA ou QLoRA. A Unsloth lista 41 GB de VRAM mínima para QLoRA e 164 GB para LoRA em 16 bits, o que cabe em uma ou duas GPUs grandes. O fine-tuning completo de 70B com ZeRO-3 sem offload exige cerca de 157 GB por GPU em 8 GPUs, acima dos 141 GB de uma H200, e por isso costuma ir para cluster."
  - q: "CPU offload deixa o fine-tuning mais lento?"
    a: "Sim. Mover otimizador ou parâmetros para a RAM troca velocidade por capacidade: a GPU fica livre de parte da memória, mas o treino passa a depender da RAM, da CPU e do barramento PCIe. É uma saída para caber o modelo, não para acelerar."
---

# Servidor para fine-tuning de LLM: GPU, VRAM e RAM necessárias

Um servidor para fine-tuning de LLM é dimensionado por três números: a VRAM total das GPUs, a quantidade de GPUs no mesmo nó e a RAM do sistema. Com QLoRA ou LoRA, uma ou duas GPUs de 96 a 141 GB resolvem modelos de até 70B. Já o fine-tuning completo consome cerca de 18 bytes por parâmetro e, a partir de 30B, quase sempre exige vários servidores ou CPU offload com centenas de gigabytes de RAM.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **QLoRA (4 bits):** 6 GB de VRAM mínima para 8B, 26 GB para 32B e 41 GB para 70B, segundo a Unsloth.
- **LoRA (16 bits):** 22 GB para 8B, 76 GB para 32B e 164 GB para 70B. Acima de 96 GB, são duas GPUs no mesmo servidor.
- **Fine-tuning completo:** cerca de 18 bytes por parâmetro sem ativações. Com DeepSpeed ZeRO-3, um modelo de 70B precisa de ~157 GB por GPU em 8 GPUs.
- **RAM do servidor:** com otimizador em CPU (ZeRO-2 offload), a DeepSpeed estima parâmetros × 16 × 1,5: ~192 GB para 8B e ~1,7 TB para 70B.
- Comece pela técnica de fine-tuning; ela define a GPU, que define o chassi, a fonte e a refrigeração.

## Por que fine-tuning exige um servidor diferente do de inferência?

Para servir um modelo, a GPU guarda os pesos e o cache de contexto. Para treinar, ela guarda também gradientes e estados do otimizador. A documentação do Hugging Face soma 18 bytes por parâmetro em precisão mista com AdamW (6 de pesos, 8 do otimizador e 4 de gradientes), sem contar as ativações, que crescem com o tamanho do lote e da sequência.

A escolha entre adaptar o modelo ou só recuperar documentos já foi discutida em [fine-tuning ou RAG: qual o impacto no hardware](https://blog.tyar.com.br/fine-tuning-ou-rag-impacto-no-hardware/). Aqui o foco é outro: decidido que haverá fine-tuning, como especificar a máquina.

## Quanta VRAM cada técnica de fine-tuning precisa?

A Unsloth publica uma tabela de VRAM mínima por tamanho de modelo. A própria documentação avisa que são "o mínimo absoluto" e que alguns modelos pedem mais.

| Modelo | QLoRA 4 bits | LoRA 16 bits | Completo (18 B/param, sem ativações) |
|---|---|---|---|
| 8B | 6 GB | 22 GB | ~144 GB |
| 14B | 8,5 GB | 33 GB | ~252 GB |
| 32B | 26 GB | 76 GB | ~576 GB |
| 70B | 41 GB | 164 GB | ~1.260 GB |
| 405B | 237 GB | 950 GB | ~7.290 GB |

*Colunas de QLoRA e LoRA: Unsloth. Coluna de fine-tuning completo calculada pela regra de 18 bytes por parâmetro do Hugging Face.*

O QLoRA mantém o modelo base quantizado em 4 bits e treina só os adaptadores. O artigo original mostra o ajuste de um modelo de 65B em uma única GPU de 48 GB. Se quiser entender o efeito da precisão na memória, veja [quantização de LLM: FP8, INT4 e memória de GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

## Quantas GPUs colocar no servidor?

Divida a VRAM necessária (com folga) pela VRAM de cada placa. Referências da NVIDIA: **RTX PRO 6000 Blackwell com 96 GB** e **H200 com 141 GB**.

| Cenário | VRAM necessária | Configuração típica |
|---|---|---|
| QLoRA até 32B | 26 GB + folga | 1 GPU de 48 a 96 GB |
| LoRA 8B a 32B | 22 a 76 GB + folga | 1 GPU de 96 GB |
| QLoRA 70B | 41 GB + folga | 1 GPU de 96 GB |
| LoRA 70B | 164 GB + folga | 2× RTX PRO 6000 (192 GB) ou 2× H200 (282 GB) |
| Completo 8B | ~144 GB + ativações | 2 a 8 GPUs com ZeRO/FSDP |
| Completo 70B | ~1,26 TB + ativações | Vários nós (cluster) |

Quando o modelo é dividido entre GPUs, a comunicação entre elas passa a pesar. Em treino com várias placas, NVLink ou plataformas SXM reduzem esse gargalo; explicamos as diferenças em [GPU PCIe ou SXM no servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/). Para escolher a placa pela memória, consulte também [como escolher a GPU para treinar IA pela VRAM](https://blog.tyar.com.br/melhor-gpu-para-treinar-ia-como-escolher-pela-vram/).

## Quanta RAM o servidor de fine-tuning precisa?

É a pergunta mais esquecida na especificação. A DeepSpeed, biblioteca de treino distribuído da Microsoft, publica fórmulas para estimar a memória de GPU e de CPU em cada modo do ZeRO (técnica que reparte estados de treino entre GPUs e pode movê-los para a RAM). As contas abaixo seguem essas fórmulas, com o fator de folga de 1,5 que a própria documentação usa.

### Sem offload

A RAM serve para carregar o modelo antes de enviá-lo às GPUs. A DeepSpeed estima parâmetros × 4 × número de GPUs do nó × 1,5, memória liberada depois que o modelo vai para as GPUs. Com `zero.Init` no ZeRO-3, a conta passa a usar só a maior camada, e a RAM necessária cai muito.

### Com otimizador na CPU (ZeRO-2 offload)

A GPU guarda só os pesos em 16 bits (2 bytes por parâmetro). A RAM guarda o resto: parâmetros × máx.(4 × GPUs, 16) × 1,5.

| Modelo | VRAM por GPU (sem ativações) | RAM por nó (até 4 GPUs) |
|---|---|---|
| 8B | ~16 GB | ~192 GB |
| 14B | ~28 GB | ~336 GB |
| 32B | ~64 GB | ~768 GB |
| 70B | ~140 GB | ~1,68 TB |

### Com tudo na CPU (ZeRO-3, parâmetros e otimizador)

A GPU passa a guardar quase só a maior camada; a documentação diz que "o principal limite aqui é a RAM". Com `zero.Init` em um único nó, a estimativa é parâmetros × 18 × 1,5: ~216 GB para 8B, ~864 GB para 32B e ~1,89 TB para 70B.

No exemplo oficial da DeepSpeed, um modelo de 3B (t5-3b) em um nó com 8 GPUs precisa de ~127 GB de RAM com ZeRO-2 e otimizador na CPU, contra ~5,3 GB por GPU.

O ponto prático: **offload troca VRAM por RAM e por velocidade**. A GPU passa a esperar dados vindos pelo PCIe, e a CPU executa a atualização do otimizador. Serve para caber um modelo que não caberia, não para acelerar.

## Exemplos práticos de dimensionamento

**1. Ajustar um modelo de 8B a laudos e relatórios internos (QLoRA ou LoRA).** Uma GPU de 96 GB cobre os 22 GB mínimos do LoRA com folga para batch e contextos longos, e ainda permite testar o modelo ajustado. Pela fórmula da DeepSpeed, carregar 8B em FP32 em um nó de 1 GPU pede ~48 GB de RAM; some dataset, pré-processamento e sistema operacional, e 128 GB vira um ponto de partida seguro. Esse perfil cabe em uma [workstation para IA sob medida](https://workstations.tyar.com.br/) ou em um servidor de 1 a 2 GPUs.

**2. LoRA em 70B para um assistente jurídico ou técnico.** São 164 GB mínimos: duas RTX PRO 6000 (192 GB) ficam no limite; duas H200 (282 GB) dão folga para sequências maiores. Servidor de 2 a 4 GPUs, com fonte e refrigeração para todas as placas desde o início.

**3. Fine-tuning completo de 8B sem cluster.** Com ZeRO-3 sem offload em 8 GPUs, a conta é ~18 GB por GPU mais ativações. Com ZeRO-2 e otimizador na CPU, ~16 GB por GPU e ~192 GB de RAM. Os dois caminhos cabem em um único servidor multi-GPU.

**4. Fine-tuning completo de 70B.** ZeRO-3 sem offload pede ~157 GB por GPU em 8 GPUs, acima dos 141 GB da H200. Em 16 GPUs, cai para ~79 GB por GPU, o que já significa dois ou mais nós, rede de alta velocidade e um [cluster de GPU com Slurm ou Kubernetes](https://blog.tyar.com.br/slurm-ou-kubernetes-cluster-gpu/).

## E o storage e a CPU?

- **Storage:** datasets, checkpoints e versões do modelo crescem rápido. Um checkpoint de treino completo carrega pesos e estados do otimizador, e salvar com frequência exige escrita rápida em NVMe. Detalhes em [como dimensionar storage para IA](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).
- **CPU:** sem offload, ela prepara dados e alimenta as GPUs. Com offload, ela executa o otimizador e passa a influenciar o tempo de treino; aqui vale priorizar canais de memória e linhas PCIe suficientes para todas as GPUs.

## Erros comuns

- **Dimensionar pela tabela de "mínimo".** Os valores da Unsloth são piso; batch maior, contexto longo e alguns modelos pedem mais.
- **Comprar GPU e esquecer a RAM.** Com offload, a RAM pode precisar ser maior que a VRAM somada.
- **Planejar fine-tuning completo quando LoRA resolve.** Para tom, formato e tarefas específicas, LoRA/QLoRA costuma bastar e cabe em uma máquina.
- **Ignorar o memlock e a RAM fixada (pinned).** A DeepSpeed fixa memória por padrão no offload; limites baixos de `ulimit -l` derrubam o treino.
- **Não reservar espaço para crescer.** Chassi, fonte e refrigeração devem comportar a próxima GPU.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations para fine-tuning de LLM, a partir da conta de VRAM, RAM e storage do seu caso. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e, para treino distribuído em vários nós, as opções de [Cluster](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [Unsloth — Requirements](https://unsloth.ai/docs/get-started/fine-tuning-for-beginners/unsloth-requirements)
- [DeepSpeed — Memory Requirements](https://deepspeed.readthedocs.io/en/latest/memory.html)
- [Hugging Face Transformers — Model training anatomy](https://huggingface.co/docs/transformers/v4.44.2/en/model_memory_anatomy)
- [Hugging Face PEFT — Memory efficient training](https://huggingface.co/docs/peft/en/developer_guides/memory_efficient_training)
- [Dettmers et al. — QLoRA: Efficient Finetuning of Quantized LLMs (arXiv 2305.14314)](https://arxiv.org/abs/2305.14314)
- [NVIDIA — RTX PRO 6000 Blackwell](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/)
- [NVIDIA — H200](https://www.nvidia.com/en-us/data-center/h200/)
