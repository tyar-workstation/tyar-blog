---
title: "NVIDIA NIM on-premise: o que é, requisitos e como implantar"
slug: "nvidia-nim-on-premise-o-que-e-requisitos"
description: "O que é o NVIDIA NIM, quais GPUs e versões de driver ele exige, como os perfis escolhem precisão e paralelismo e como rodar on-premise ou em rede isolada."
date: "2026-12-23"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["NVIDIA NIM", "NIM for LLMs", "perfis de modelo NIM", "NIM_MODEL_PROFILE", "inferência on-premise", "air-gap", "vLLM e SGLang"]
focus_keyword: "NVIDIA NIM on-premise"
link_terms: ["NVIDIA NIM", "microsserviços NIM", "perfil de modelo do NIM"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é o NVIDIA NIM?"
    a: "É um contêiner da NVIDIA que entrega um modelo de IA pronto para servir por API. Cada imagem do NIM for LLMs embute um motor de inferência (vLLM ou SGLang na versão 2.1.8) e escolhe automaticamente o perfil de precisão e paralelismo adequado às GPUs detectadas."
  - q: "Quais os requisitos mínimos para rodar NVIDIA NIM on-premise?"
    a: "Pela documentação da versão 2.1.8: Ubuntu 22.04 LTS ou superior recomendado, driver NVIDIA 580 ou superior, CUDA 12.9 ou superior, Docker 24.0 ou superior e NVIDIA Container Toolkit 1.14.0 ou superior. A VRAM depende do modelo; o Llama 3.1 8B Instruct, por exemplo, pede no mínimo 24 GB."
  - q: "O NVIDIA NIM é gratuito?"
    a: "Para desenvolvimento, testes e pesquisa, membros do NVIDIA Developer Program podem usar NIM em até 16 GPUs sem custo. Uso em produção exige licença NVIDIA AI Enterprise, cobrada por GPU."
  - q: "Dá para rodar NIM sem internet?"
    a: "Sim. A NVIDIA documenta a implantação air-gap: o modelo é baixado para o cache em uma máquina conectada (download-to-cache ou create-model-store), transferido e executado no ambiente isolado sem NGC_API_KEY nem HF_TOKEN."
---

# NVIDIA NIM on-premise: o que é, requisitos e como implantar

O NVIDIA NIM é um contêiner que entrega um modelo de IA já empacotado com o motor de inferência e uma API pronta para uso, e que escolhe sozinho a melhor configuração para as GPUs do servidor. Para rodá-lo on-premise, a NVIDIA pede Ubuntu 22.04 ou superior, driver 580+, CUDA 12.9+, Docker 24+ e uma GPU da lista suportada com VRAM suficiente para o modelo. Em produção, o uso exige licença NVIDIA AI Enterprise.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- NIM = modelo + motor de inferência (vLLM ou SGLang na versão 2.1.8) + API em um contêiner.
- Requisitos oficiais: Ubuntu 22.04+, driver NVIDIA 580+, CUDA 12.9+, Docker 24.0+, NVIDIA Container Toolkit 1.14.0+, CPU AMD64 ou ARM64.
- O NIM escolhe um "perfil" (motor, precisão, paralelismo) conforme as GPUs detectadas; dá para fixar com `NIM_MODEL_PROFILE`.
- Funciona em rede isolada (air-gap) com cache ou repositório de modelos transferido.
- Testes são gratuitos para membros do Developer Program em até 16 GPUs; produção exige NVIDIA AI Enterprise.

## O que é o NVIDIA NIM?

NIM (NVIDIA Inference Microservices) é a forma da NVIDIA de distribuir modelos como microsserviços. Em vez de a equipe montar à mão o servidor de inferência, escolher a quantização e ajustar o paralelismo, ela baixa uma imagem que já faz isso e expõe a API.

Na versão 2.1.8 do NIM for LLMs, a documentação afirma que cada imagem embute **um** motor de inferência, vLLM ou SGLang. Há dois tipos de imagem:

- **Específica por modelo:** a imagem já sabe qual modelo servir (por exemplo gpt-oss-120b, Llama 3.3 70B, Nemotron, Gemma 4) e traz perfis validados para várias GPUs.
- **Model-free (multi-LLM):** a imagem serve um modelo que você aponta com `NIM_MODEL_PATH`, seja um diretório local, `hf://`, `ngc://` ou `modelscope://`. O suporte depende da arquitetura do modelo: se ela não for reconhecida pelos motores, o contêiner encerra com erro.

Se você está decidindo entre NIM e montar a pilha diretamente com motores open source, compare também os próprios motores em [vLLM, SGLang ou TensorRT-LLM: qual motor de inferência usar](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

## Quais são os requisitos de hardware e software?

Tabela de pré-requisitos publicada para o NIM for LLMs 2.1.8:

| Item | Requisito oficial |
|---|---|
| Sistema operacional | Ubuntu 22.04 LTS ou superior (recomendado); outras distribuições não foram validadas oficialmente |
| Driver NVIDIA | 580 ou superior |
| CUDA | 12.9 ou superior |
| Docker | 24.0 ou superior |
| NVIDIA Container Toolkit | 1.14.0 ou superior |
| CPU | AMD64 ou ARM64 |
| GPU | Qualquer GPU da matriz de suporte |
| VRAM | Depende do perfil; exemplo: Llama 3.1 8B Instruct pede no mínimo 24 GB |

A documentação não fixa RAM de sistema nem disco. Na prática, reserve espaço em NVMe para o cache de modelos (por padrão em `/opt/nim/.cache` dentro do contêiner, montado a partir de um diretório do host) e use RAM compatível com o tamanho dos pesos, como discutido em [CPU e memória RAM para servidor de IA](https://blog.tyar.com.br/cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar/).

### Quais GPUs o NIM suporta?

A matriz de suporte atual lista, entre outras: A100 (40 e 80 GB, PCIe e SXM), H100 (PCIe, NVL e SXM), H200 e H200 NVL, H20, GH200, B200, B300, GB200, GB300, GB10 (DGX Spark), L40S, RTX PRO 4500 Blackwell Server Edition, RTX PRO 6000 Blackwell Server Edition e Workstation Edition, além do Vera Rubin NVL72.

Um ponto prático: a lista é por **combinação de modelo, GPU, precisão e paralelismo**. Uma GPU estar na matriz não garante que exista perfil otimizado para o modelo que você quer. Antes de comprar, consulte os perfis do modelo desejado com o comando `list-model-profiles` ou com a API de metadados, que a NVIDIA permite usar antes de baixar a imagem.

## Como funcionam os perfis de modelo do NIM?

Um perfil define o motor de execução e os critérios para escolhê-lo. Ele combina:

- **Motor:** vLLM ou SGLang na 2.1.8 (versões 1.x também tinham perfis TensorRT-LLM).
- **Precisão:** a matriz atual traz BF16, FP8, INT4, MXFP4, MXFP8, NVFP4 e combinações como NVFP4 + FP8.
- **Paralelismo de tensor (TP):** 1, 2, 4, 8 ou 16 GPUs.
- **Objetivo:** perfis de **latência** reduzem o tempo até o primeiro token e o intervalo entre tokens usando mais GPUs; perfis de **throughput** maximizam tokens por GPU usando o mínimo de GPUs.

Sem configuração, o NIM detecta as GPUs e seleciona o perfil automaticamente: primeiro perfis otimizados para aquele hardware, depois por motor e precisão, com preferência padrão por latência e pelo maior TP possível. Para fixar um perfil, use `NIM_MODEL_PROFILE`. Para limitar o contexto e economizar memória, há `NIM_MAX_MODEL_LEN`; para paralelismo manual, `NIM_TENSOR_PARALLEL_SIZE` e `NIM_PIPELINE_PARALLEL_SIZE`.

A precisão escolhida muda a VRAM necessária e a qualidade. As diferenças estão em [NVFP4, FP8 ou INT8: qual precisão usar na inferência](https://blog.tyar.com.br/nvfp4-fp8-ou-int8-qual-precisao-usar-na-inferencia/).

### Exemplo de dimensionamento

| Cenário | Configuração típica | Perfil a buscar |
|---|---|---|
| Piloto com modelo de 8B | 1 GPU de 24 GB ou mais | TP1, BF16 ou FP8, throughput |
| Chatbot interno com modelo de ~70B | 2 a 4 GPUs de 80–141 GB, ou 1–2 de 96 GB em FP8/NVFP4 | TP2 ou TP4, latência |
| Modelo grande (100B+) para muitos usuários | Servidor de 8 GPUs (HGX ou PCIe) | TP8, FP8/NVFP4, throughput |

As faixas acima são ordens de grandeza: o número exato vem do perfil publicado para o modelo e a GPU. Para validar um piloto antes do servidor de produção, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com RTX PRO 6000 Blackwell Workstation Edition (GPU que aparece na matriz de suporte) é um caminho com custo menor.

## Como implantar NIM on-premise?

O fluxo básico, com Docker:

1. Instale driver, Docker e NVIDIA Container Toolkit nas versões da tabela e teste com `docker run --rm --runtime=nvidia --gpus all ubuntu nvidia-smi`.
2. Crie um diretório de cache no host (de preferência em NVMe) e monte-o em `/opt/nim/.cache`.
3. Liste os perfis com `list-model-profiles` e escolha um, ou deixe a seleção automática.
4. Suba o contêiner publicando a porta (os exemplos oficiais usam 8000).
5. Valide com `/v1/health/ready` e `/v1/models`; a aplicação consome `/v1/chat/completions`.

Uma chave NGC deixou de ser exigida para a maioria das imagens: segundo a documentação atual, ela só é necessária para modelos do Production Branch ou NIMs anteriores à versão 2.0.10. O acesso às imagens exige conta gratuita no NVIDIA Developer Program ou licença NVIDIA AI Enterprise.

Para vários modelos ajustados no mesmo servidor, o NIM aceita adaptadores LoRA via `NIM_PEFT_SOURCE`; o conceito está em [multi-LoRA: vários LLMs ajustados na mesma GPU](https://blog.tyar.com.br/multi-lora-varios-llms-ajustados-na-mesma-gpu/). Em clusters, a NVIDIA também documenta implantação em Kubernetes.

### NIM em rede isolada (air-gap)

A documentação descreve duas fases, sempre com a mesma imagem e o mesmo modelo:

1. **Máquina conectada:** baixa o perfil para o cache com `download-to-cache -p <hash>` ou gera um repositório com `create-model-store`.
2. **Transferência:** por `rsync`, `scp` ou mídia física.
3. **Ambiente isolado:** roda o contêiner apontando `NIM_MODEL_PATH` para o repositório (ou montando o cache e fixando `NIM_MODEL_PROFILE`), **sem** `NGC_API_KEY` nem `HF_TOKEN`.

Esse fluxo se encaixa no desenho de [LLM offline em rede isolada (air-gapped)](https://blog.tyar.com.br/llm-offline-air-gapped-ia-em-rede-isolada/).

## NIM ou pilha open source?

| Critério | NVIDIA NIM | vLLM/SGLang/Ollama direto |
|---|---|---|
| Tempo até o primeiro deploy | Menor: perfis prontos por GPU | Maior: equipe ajusta precisão e paralelismo |
| Licença em produção | NVIDIA AI Enterprise por GPU | Não exige |
| Suporte corporativo | NVIDIA, com SLA (via licença) | Comunidade ou fornecedor do servidor |
| Modelos | Catálogo NVIDIA + modelos locais de arquiteturas suportadas | Qualquer modelo suportado pelo motor |
| Air-gap | Documentado oficialmente | Possível, montado pela equipe |

Pelo guia de preços da NVIDIA, a licença NVIDIA AI Enterprise custa US$ 4.500 por GPU por ano em assinatura, e algumas GPUs (H100 PCIe/NVL e H200 NVL) já incluem 5 anos. Os detalhes estão em [NVIDIA AI Enterprise: licença, preço e quando precisa](https://blog.tyar.com.br/nvidia-ai-enterprise-licenca-preco-quando-precisa/). Para quem vai manter a pilha internamente, veja também [vLLM ou Ollama para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

## Erros comuns

- **Comprar a GPU antes de checar o perfil.** Confira se existe perfil para o modelo desejado naquela GPU, precisão e quantidade de placas.
- **Driver desatualizado.** A 2.1.8 pede driver 580+ e CUDA 12.9+; servidores com driver antigo falham na subida.
- **Cache em disco lento ou pequeno.** Modelos grandes ocupam centenas de GB; cache em HDD atrasa cada reinício.
- **Levar o teste gratuito para produção.** O acesso do Developer Program cobre desenvolvimento e testes; produção exige licença.
- **Esquecer o tamanho de contexto.** Contextos longos consomem VRAM; ajuste `NIM_MAX_MODEL_LEN` ao caso de uso.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations para IA, com marcas homologadas e consultoria desde o primeiro contato. Com mais de 25 anos de experiência e mais de 18.700 máquinas entregues, ajudamos a escolher GPUs que tenham perfis NIM para o seu modelo, a entregar o servidor com driver e Container Toolkit nas versões exigidas e a decidir entre NIM e pilha open source.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA NIM for LLMs – Prerequisites](https://docs.nvidia.com/nim/large-language-models/get-started/prerequisites)
- [NVIDIA NIM for LLMs – Support Matrix](https://docs.nvidia.com/nim/large-language-models/latest/support-matrix.html)
- [NVIDIA NIM for LLMs – Model Profiles (1.15.0)](https://docs.nvidia.com/nim/large-language-models/1.15.0/profiles.html)
- [NVIDIA NIM for LLMs – Environment Variables (2.1.5)](https://docs.nvidia.com/nim/large-language-models/2.1.5/reference/environment-variables.html)
- [NVIDIA NIM for LLMs – Air-Gap Deployment (2.1.5)](https://docs.nvidia.com/nim/large-language-models/2.1.5/deployment/air-gap-deployment.html)
- [NVIDIA AI Enterprise Licensing Guide – Pricing](https://docs.nvidia.com/ai-enterprise/planning-resource/licensing-guide/latest/pricing.html)
- [NVIDIA Technical Blog – Access to NVIDIA NIM Now Available Free to Developer Program Members](https://developer.nvidia.com/blog/access-to-nvidia-nim-now-available-free-to-developer-program-members)
