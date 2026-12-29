---
title: "Ryzen AI Max para IA na empresa: vale a pena?"
slug: "ryzen-ai-max-para-ia-strix-halo-vale-a-pena"
description: "Ryzen AI Max+ 395 e Max 400 rodam LLM local com até 128 ou 192 GB de memória unificada. Veja tokens/s medidos, limites e quando escolher GPU NVIDIA."
date: "2026-12-29"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["Ryzen AI Max", "Strix Halo", "Gorgon Halo", "Ryzen AI Max+ 395", "memória unificada", "ROCm", "LLM local"]
focus_keyword: "Ryzen AI Max para IA"
link_terms: ["Ryzen AI Max", "Strix Halo", "Ryzen AI Halo"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/workstations"
faq:
  - q: "O Ryzen AI Max+ 395 roda LLM grande?"
    a: "Roda. Com 128 GB de LPDDR5X, o Windows permite reservar até 96 GB para a GPU integrada, e a AMD informa modelos de até 128 bilhões de parâmetros no llama.cpp com Vulkan. Em teste comunitário com llama.cpp, o GPT-OSS 120B gerou cerca de 53 tokens/s."
  - q: "Qual a banda de memória do Ryzen AI Max+ 395?"
    a: "256 GB/s, com LPDDR5X a 8.000 MT/s, segundo a AMD. É parecida com os 273 GB/s do DGX Spark e bem abaixo dos 1.792 GB/s de uma RTX PRO 6000, o que limita a velocidade de geração em modelos densos."
  - q: "O que muda no Ryzen AI Max 400 (Gorgon Halo)?"
    a: "É uma atualização anunciada em maio de 2026: mesma base Zen 5 e RDNA 3.5, clocks maiores e suporte a até 192 GB de memória unificada, dos quais até 160 GB podem ser usados pela GPU. A AMD diz que isso permite modelos de 300B+ parâmetros em 4 bits."
  - q: "Um mini PC com Ryzen AI Max serve como servidor de IA para a empresa?"
    a: "Serve para um usuário ou uma equipe pequena, provas de conceito e desenvolvimento de agentes. Para atender dezenas de usuários simultâneos, com prompts longos de RAG e vLLM em lote, uma workstation ou servidor com GPU NVIDIA dedicada entrega muito mais vazão."
---

# Ryzen AI Max para IA na empresa: vale a pena?

O Ryzen AI Max para IA vale a pena quando o objetivo é rodar modelos grandes, sobretudo MoE, em uma máquina compacta para um usuário ou uma equipe pequena: o Ryzen AI Max+ 395 tem até 128 GB de memória unificada (até 96 GB para a GPU no Windows) e a nova linha Max 400 chega a 192 GB. O limite é a banda de 256 GB/s e o poder de computação para prefill, por isso, para vários usuários simultâneos, RAG com prompts longos ou fine-tuning, uma workstation com GPU NVIDIA dedicada continua sendo a escolha mais segura.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Ryzen AI Max+ 395 ("Strix Halo"): 16 núcleos Zen 5, GPU Radeon 8060S com 40 CUs, até 128 GB de LPDDR5X a 8.000 MT/s e 256 GB/s de banda.
- Ryzen AI Max PRO 400 ("Gorgon Halo"), anunciado em maio de 2026: até 192 GB de memória unificada, até 160 GB utilizáveis pela GPU.
- Medições com llama.cpp: ~86 tokens/s no Qwen3 30B-A3B (MoE), ~53 tokens/s no GPT-OSS 120B, mas só ~5 tokens/s no Llama 3.1 70B denso.
- Brilha com modelos MoE (poucos parâmetros ativos); sofre com modelos densos grandes e prompts longos.
- Para produção multiusuário, GPU NVIDIA com CUDA e vLLM segue como padrão.

## O que é o Ryzen AI Max e por que ele interessa para IA?

É uma APU da AMD que junta CPU, GPU e NPU no mesmo chip, com memória LPDDR5X compartilhada. Como em um Mac ou no DGX Spark, a GPU integrada pode usar boa parte da RAM do sistema como memória de vídeo. Isso resolve o principal gargalo de quem quer rodar LLM localmente: fazer os pesos do modelo caberem na memória da GPU.

Em julho de 2025, a AMD liberou no driver Adrenalin 25.8.1 o uso de 96 GB de memória gráfica variável (VGM) em sistemas de 128 GB no Windows, com suporte a modelos de até 128 bilhões de parâmetros no llama.cpp com Vulkan. Em maio de 2026, lançou o Ryzen AI Halo, sua própria plataforma compacta de desenvolvimento de IA, com Ryzen AI Max+ 395, 128 GB, Linux ou Windows e ROCm, compatível com PyTorch, vLLM, llama.cpp, Ollama, ComfyUI e LM Studio. A pré-venda nos EUA começou em junho de 2026 a partir de US$ 3.999, segundo o Tom's Hardware.

## Ryzen AI Max+ 395 × Ryzen AI Max 400: o que muda?

| | Ryzen AI Max+ 395 | Ryzen AI Max+ PRO 495 | Ryzen AI Max PRO 490 / 485 |
|---|---|---|---|
| Codinome | Strix Halo | Gorgon Halo | Gorgon Halo |
| CPU | 16C/32T Zen 5 | 16C/32T Zen 5, até 5,2 GHz | 12C/24T ou 8C/16T, até 5,0 GHz |
| GPU integrada | Radeon 8060S, 40 CUs | Radeon 8065S, 40 CUs | Radeon 8050S, 32 CUs |
| NPU | XDNA 2 | até 55 TOPS | até 50 TOPS |
| Memória máxima | 128 GB LPDDR5X | 192 GB | 192 GB |
| Memória para a GPU | até 96 GB (Windows) | até 160 GB | até 160 GB |
| Potência | 120 W (Ryzen AI Halo) | cTDP 45–120 W | cTDP 45–120 W |

A AMD informa que a linha PRO 400 chega a parceiros como HP e Lenovo a partir do terceiro trimestre de 2026 e que é capaz de rodar modelos de 300B+ parâmetros em 4 bits, com 160 GB dedicados à GPU. A arquitetura continua Zen 5 e RDNA 3.5: o ganho principal é capacidade, não velocidade por token.

## Quanto ele entrega em tokens por segundo?

A velocidade de geração depende de quantos gigabytes precisam ser lidos da memória para cada token. Com 256 GB/s, modelos densos grandes ficam lentos; modelos MoE, que ativam só uma fração dos parâmetros, rodam bem. Para entender essa conta, veja [banda de memória de GPU para LLM: HBM ou GDDR7](https://blog.tyar.com.br/banda-de-memoria-gpu-para-llm-hbm-ou-gddr7/).

Medições comunitárias com llama.cpp no Ryzen AI Max+ 395 com 128 GB (repositório strix-halo-llm-perf):

| Modelo e quantização | Leitura do prompt (pp512) | Geração (tg128) |
|---|---|---|
| Qwen2.5 14B Q4_K_M (denso) | 600 tokens/s | 24,5 tokens/s |
| Qwen2.5 32B Q4_K_M (denso) | 242 tokens/s | 11,3 tokens/s |
| Llama 3.1 70B Q4_K_M (denso) | 81,6 tokens/s | 5,1 tokens/s |
| Qwen3 30B-A3B Q4_K_M (MoE) | 1.142 tokens/s | 86,1 tokens/s |
| Qwen3-Coder-Next 80B-A3B Q4_K_M (MoE) | 531 tokens/s | 42,7 tokens/s |
| GPT-OSS 120B (MoE, llama-server) | 120 tokens/s | 53,4 tokens/s |
| Qwen3-235B-A22B Q3_K_M (MoE) | 101 tokens/s | 17,2 tokens/s |

O blog de ROCm da AMD, com Ollama e Q4_K_M, mediu 42 tokens/s no Qwen3.5 35B-A3B e 8,6 tokens/s no Qwen3.5 122B-A10B, este último com 64 GB alocados à GPU e parte do modelo na CPU. A configuração da memória reservada à GPU faz diferença real no resultado.

O ponto fraco aparece na leitura do prompt: 81 tokens/s no modelo de 70B significam mais de um minuto e meio para processar um contexto de 8 mil tokens antes da primeira palavra. É o mesmo problema de prefill discutido em [Mac Studio para IA ou workstation NVIDIA](https://blog.tyar.com.br/mac-studio-para-ia-ou-workstation-nvidia/).

## Como ele se compara com DGX Spark e RTX PRO 6000?

| Plataforma | Memória para o modelo | Banda | Ecossistema |
|---|---|---|---|
| Ryzen AI Max+ 395 | até 96 GB (de 128 GB) | 256 GB/s | ROCm, Vulkan, llama.cpp, Ollama |
| Ryzen AI Max PRO 400 | até 160 GB (de 192 GB) | não divulgada pela AMD no anúncio | ROCm, Vulkan |
| NVIDIA DGX Spark (GB10) | 128 GB unificada | 273 GB/s | CUDA, pilha NVIDIA |
| NVIDIA RTX PRO 6000 Blackwell | 96 GB GDDR7 por GPU | 1.792 GB/s | CUDA, vLLM, TensorRT-LLM |

Na mesma faixa de banda, a diferença entre Ryzen AI Max e [DGX Spark](https://blog.tyar.com.br/nvidia-dgx-spark-vale-a-pena-para-empresas/) está mais no software do que no hardware: CUDA tem suporte mais amplo em bibliotecas de treino, quantização FP8/NVFP4 e motores de inferência. Já a RTX PRO 6000 tem cerca de 7 vezes a banda e pode ser combinada em duas ou mais GPUs por workstation, o que muda a escala de usuários atendidos.

## Quando o Ryzen AI Max faz sentido na empresa?

- **Desenvolvimento de agentes e provas de conceito.** Testar modelos abertos com dados internos, em uma máquina silenciosa de mesa, antes de dimensionar a produção.
- **Modelos MoE para um usuário.** GPT-OSS 120B ou Qwen3-Coder-Next rodando localmente para um desenvolvedor ou analista.
- **Edge e ambientes sem rack.** Unidades remotas, laboratórios e escritórios onde um servidor não cabe; veja também [edge AI e inferência local](https://blog.tyar.com.br/edge-ai-hardware-para-inferencia-local/).
- **Equipes que já usam llama.cpp e GGUF**, como descrito em [llama.cpp na empresa](https://blog.tyar.com.br/llama-cpp-na-empresa-gguf-e-hardware/).

## Quando escolher uma workstation ou servidor NVIDIA?

- Chatbot interno ou copiloto de código para dezenas de pessoas ao mesmo tempo.
- RAG com muitos trechos por pergunta e análise de documentos longos, que exigem prefill rápido.
- Fine-tuning, LoRA e treino, em que PyTorch e as bibliotecas de treino distribuído são otimizados primeiro para CUDA.
- Necessidade de crescer: trocar ou adicionar GPUs, usar MIG, levar a mesma pilha para um servidor ou cluster.

## Exemplos de dimensionamento

| Caso | Opção indicada | Por quê |
|---|---|---|
| 1 desenvolvedor criando agentes com modelo MoE de ~120B | Ryzen AI Max+ 395 com 128 GB | Capacidade suficiente e boa geração em MoE |
| Pesquisador avaliando modelos de 200B a 300B em 4 bits | Ryzen AI Max PRO 495 com 192 GB | Até 160 GB para a GPU |
| Equipe de 3 a 5 cientistas de dados com fine-tuning | Workstation com 1 ou 2 RTX PRO 6000 | CUDA, 96 GB por GPU, banda 7× maior |
| Chatbot interno para 50+ pessoas | Servidor com várias GPUs NVIDIA | Lote de requisições e alta disponibilidade |

Para configurar pelo modelo, pelo tamanho de contexto e pelo número real de usuários, a Tyar monta uma [workstation para IA sob medida](https://workstations.tyar.com.br/), com orçamento em 1 dia útil.

## Erros comuns

- **Contar só os 128 ou 192 GB.** Caber na memória não garante tempo de resposta aceitável: em modelo denso de 70B a geração fica em ~5 tokens/s.
- **Esquecer de configurar a memória da GPU.** A quantidade reservada para a GPU (VGM no Windows, alocação no Linux) define se o modelo roda inteiro na GPU ou dividido com a CPU.
- **Usar benchmark de um usuário para dimensionar um serviço.** A vazão com 30 pessoas simultâneas é outra conta.
- **Ignorar a pilha de produção.** Um protótipo em Vulkan/llama.cpp pode precisar ser refeito para vLLM com CUDA no servidor.
- **Confiar em números de fabricante sem medir.** Teste com o seu modelo, a sua quantização e os seus prompts; ajuda entender [quantização FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a workstations e servidores para IA, partindo do caso de uso: modelo, janela de contexto, usuários simultâneos e plano de crescimento. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

👉 Conheça as [workstations da Tyar](https://tyar.com.br/produtos/workstations) e as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial).

---

**Fontes:**

- [AMD – Ryzen AI Halo com Ryzen AI Max+ 395 (especificações)](https://www.amd.com/en/products/processors/desktops/ryzen/ryzen-ai-halo/ryzen-ai-max-plus-395.html)
- [AMD – AMD Powers Next-Generation Agent Computers with New Ryzen AI Halo](https://www.amd.com/en/blogs/2026/amd-powers-next-generation-agent-computers-with-new-ryzen-ai-hal.html)
- [AMD – Ryzen AI Max+ Upgraded: Run up to 128 Billion parameter LLMs on Windows](https://www.amd.com/en/blogs/2025/amd-ryzen-ai-max-upgraded-run-up-to-128-billion-parameter-llms-lm-studio.html)
- [AMD ROCm Blogs – AI Inference on AMD Ryzen AI Max Processor](https://rocm.blogs.amd.com/artificial-intelligence/ryzen-uma-llm/README.html)
- [Tom's Hardware – AMD Ryzen AI Max 400 "Gorgon Halo" packs up to 192GB of unified memory](https://www.tomshardware.com/pc-components/cpus/amd-ryzen-ai-max-400-gorgon-halo-packs-up-to-192gb-of-unified-memory-refreshed-apu-uses-zen-5-and-rdna-3-5-and-can-clock-up-to-5-2-ghz)
- [GitHub – strix-halo-llm-perf (benchmarks comunitários com llama.cpp)](https://github.com/visorcraft/strix-halo-llm-perf)
- [NVIDIA – RTX PRO 6000 Blackwell Workstation Edition](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/)
- [NVIDIA – DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/)
