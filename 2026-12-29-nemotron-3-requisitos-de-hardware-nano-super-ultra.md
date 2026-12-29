---
title: "Nemotron 3: requisitos de hardware do Nano, Super e Ultra"
slug: "nemotron-3-requisitos-de-hardware-nano-super-ultra"
description: "Quantas GPUs o NVIDIA Nemotron 3 exige: Nano 30B, Super 120B e Ultra 550B em BF16, FP8 e NVFP4, com mínimos oficiais, contexto de 1M e licença."
date: "2026-12-29"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["Nemotron 3", "Nemotron 3 Super", "Nemotron 3 Ultra", "NVFP4", "Mamba-Transformer", "LatentMoE", "LLM on-premise"]
focus_keyword: "Nemotron 3 requisitos de hardware"
link_terms: ["Nemotron 3", "Nemotron 3 Super", "Nemotron 3 Ultra"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual GPU é necessária para rodar o Nemotron 3 Super?"
    a: "Segundo a NVIDIA, o checkpoint NVFP4 do Nemotron 3 Super roda em 1 B200 ou GB200, ou em 1 DGX Spark. Em Hopper, o guia do TensorRT-LLM indica 2 H100/H200 para NVFP4 e 4 H100/H200 para BF16."
  - q: "Quantas GPUs o Nemotron 3 Ultra exige?"
    a: "O model card do checkpoint BF16 indica no mínimo 8 B200, B300, GB200 ou GB300, 8 H200 ou 16 H100. O guia do TensorRT-LLM lista 4 GPUs Blackwell ou 8 H100 para o checkpoint NVFP4."
  - q: "O Nemotron 3 pode ser usado comercialmente?"
    a: "Sim. Os model cards dizem que os modelos estão prontos para uso comercial. Nano e Super usam a NVIDIA Nemotron Open Model License; o Ultra usa a OpenMDW-1.1, licença permissiva da Linux Foundation."
  - q: "O Nemotron 3 Nano roda em uma única GPU?"
    a: "Sim. Os exemplos oficiais de vLLM e SGLang usam uma GPU (tensor parallel 1), e o model card lista H100 80 GB e A100. O checkpoint FP8 tem cerca de 30 bilhões de parâmetros, o que dá algo em torno de 30 GB de pesos."
---

# Nemotron 3: requisitos de hardware do Nano, Super e Ultra

O Nemotron 3 Nano (30B, cerca de 3 bilhões de parâmetros ativos) roda em uma única GPU de datacenter; o Super (120B, 12B ativos) em NVFP4 cabe em 1 B200 ou em um DGX Spark; e o Ultra (550B, 55B ativos) exige um servidor com 4 a 8 GPUs Blackwell ou de 8 a 16 GPUs Hopper, conforme a precisão. A família da NVIDIA combina Mamba, Transformer e mixture of experts, suporta contexto de até 1 milhão de tokens e tem licença que permite uso comercial.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Nano 30B-A3B:** uma GPU (H100 80 GB ou A100 nos testes da NVIDIA), checkpoints BF16 e FP8.
- **Super 120B-A12B:** NVFP4 em 1 B200/GB200 ou 1 DGX Spark; BF16 em 2 B200 ou 4 H100/H200.
- **Ultra 550B-A55B:** NVFP4 em 4 B200/B300/GB200/GB300 ou 8 H100; BF16 em 8 Blackwell, 8 H200 ou 16 H100.
- Arquitetura híbrida Mamba-2 + MoE + atenção: o KV cache cresce menos que em um Transformer puro, o que favorece contexto longo.
- Motores suportados: vLLM, SGLang e TensorRT-LLM; o NVFP4 tira o máximo proveito das GPUs Blackwell.

## O que é o Nemotron 3?

O Nemotron 3 é a família de modelos abertos da NVIDIA anunciada em dezembro de 2025. O Nano saiu em 15 de dezembro de 2025, o Super em 11 de março de 2026 e o Ultra em 4 de junho de 2026. Os três usam uma arquitetura híbrida: camadas Mamba-2 (modelo de espaço de estados, eficiente em sequências longas) intercaladas com camadas MoE e poucas camadas de atenção. No Nano, por exemplo, são 23 camadas Mamba-2 e MoE e apenas 6 camadas de atenção, com 128 especialistas por camada MoE e 6 ativados por token.

Super e Ultra acrescentam duas novidades:

- **LatentMoE:** os tokens são projetados para uma dimensão menor antes do roteamento entre especialistas, o que reduz a comunicação entre GPUs.
- **Multi-Token Prediction (MTP):** camadas que preveem vários tokens de uma vez e permitem decodificação especulativa nativa, sem modelo rascunho separado. O ganho dessa técnica é explicado em [decodificação especulativa para acelerar a inferência de LLM](https://blog.tyar.com.br/decodificacao-especulativa-llm-acelerar-inferencia/).

O Super foi o primeiro da família treinado em NVFP4, e o Ultra também foi pré-treinado nesse formato. Isso importa para o hardware: o checkpoint NVFP4 não é uma quantização feita depois, com mais risco de perda, e sim o formato nativo de treino. No model card do Super, o MMLU-Pro fica em 83,73 na versão de referência, 83,63 em FP8 e 83,33 em NVFP4.

## Quanta memória e quantas GPUs cada modelo exige?

A tabela reúne os mínimos publicados pela NVIDIA no model card de cada modelo e no guia de implantação do TensorRT-LLM. A coluna de pesos é uma estimativa nossa (cerca de 2 bytes por parâmetro em BF16, 1 em FP8 e pouco mais de 0,5 em NVFP4), sem KV cache.

| Modelo | Precisão | Pesos (estimativa) | Mínimo oficial de GPUs |
|---|---|---|---|
| Nano 30B-A3B | BF16 | ~60 GB | 1 GPU (H100 80 GB, A100) |
| Nano 30B-A3B | FP8 | ~30 GB | 1 GPU |
| Super 120B-A12B | BF16 | ~240 GB | 2× B200/GB200 ou 4× H100/H200 |
| Super 120B-A12B | NVFP4 | ~65–70 GB | 1× B200/GB200, 1× DGX Spark ou 2× H100/H200 |
| Ultra 550B-A55B | BF16 | ~1,1 TB | 8× B200/B300/GB200/GB300, 8× H200 ou 16× H100 |
| Ultra 550B-A55B | NVFP4 | ~300 GB | 4× B200/B300/GB200/GB300 ou 8× H100 |

Três observações para quem vai comprar:

1. **O mínimo não é a configuração de produção.** Ele garante que o modelo carrega, não que atende muitos usuários. O que sobra de memória vira KV cache, e é ele que define quantas requisições simultâneas o servidor aguenta. O cálculo está em [KV cache e contexto longo](https://blog.tyar.com.br/kv-cache-llm-contexto-longo-memoria-gpu/).
2. **NVFP4 é nativo em Blackwell.** Em Hopper, o guia do TensorRT-LLM descreve um caminho alternativo (W4A16) para o Ultra, com pesos em 4 bits e cálculo em 16 bits. Funciona, mas sem o ganho de computação em FP4. A NVIDIA cita até 5 vezes mais vazão por GPU com NVFP4 frente a BF16 em Blackwell, na mesma interatividade (número do fabricante). A diferença entre os formatos está em [NVFP4, FP8 ou INT8: qual precisão usar na inferência](https://blog.tyar.com.br/nvfp4-fp8-ou-int8-qual-precisao-usar-na-inferencia/).
3. **O Super NVFP4 em um DGX Spark é para desenvolvimento.** O guia da NVIDIA para o Spark (128 GB de memória unificada) usa no máximo 4 sequências simultâneas. Serve para PoC e para um desenvolvedor, não para atender a empresa. Veja quando o equipamento compensa em [NVIDIA DGX Spark vale a pena para empresas](https://blog.tyar.com.br/nvidia-dgx-spark-vale-a-pena-para-empresas/).

## Como o contexto de 1 milhão de tokens afeta o hardware?

Os três modelos aceitam até 1M de tokens, mas o padrão nos motores é 256 mil. Para liberar 1M no vLLM é preciso definir `VLLM_ALLOW_LONG_MAX_MODEL_LEN=1` e `--max-model-len 1048576`. A vantagem da arquitetura híbrida é que só as poucas camadas de atenção mantêm KV cache proporcional aos tokens; as camadas Mamba guardam um estado de tamanho fixo. Por isso a NVIDIA consegue rodar o Super com 1M de contexto em um único DGX Spark, com KV cache em FP8.

Mesmo assim, contexto longo multiplicado por muitos usuários consome memória. Configure o limite de contexto pelo uso real (análise de contratos longos pede mais; um chatbot de atendimento, bem menos) e deixe a memória restante para concorrência.

## Que desempenho esperar?

Os números públicos são do fabricante e servem como referência relativa:

| Modelo | Afirmação da NVIDIA |
|---|---|
| Nano | Em 8K de entrada e 16K de saída, em uma H200, 3,3 vezes a vazão do Qwen3-30B e 2,2 vezes a do GPT-OSS-20B |
| Ultra | Em 8K de entrada e 64K de saída, 5,9 vezes a vazão do GLM-5.1, 4,8 vezes a do Kimi-K2.6 e 1,6 vez a do Qwen-3.5-397B |

O motivo é o mesmo nos dois casos: poucos parâmetros ativos por token e menos atenção para calcular em sequências longas. Em precisão, o Ultra não lidera tudo: no SWE-Bench Verified, o model card mostra 70,7 contra 76,2 do GLM-5.1 e 75,7 do Kimi-K2.6. Compare com outros modelos abertos em [requisitos de hardware do GPT-OSS, Qwen3 e DeepSeek](https://blog.tyar.com.br/gpt-oss-qwen3-deepseek-requisitos-de-hardware/) e teste com as suas próprias perguntas antes de decidir.

## Exemplos de dimensionamento

Pontos de partida para validar em teste de carga:

| Caso | Modelo | Configuração inicial |
|---|---|---|
| Agentes internos, triagem de chamados, extração de dados | Nano FP8 | 1 GPU de 48 a 96 GB |
| Assistente corporativo com RAG para algumas centenas de usuários | Super NVFP4 | 1 a 2 B200, ou 2 a 4 GPUs H100/H200 |
| Agentes de código e raciocínio longo, com várias equipes | Ultra NVFP4 | Servidor HGX com 4 a 8 GPUs Blackwell |
| PoC e desenvolvimento de agentes | Nano ou Super NVFP4 | Workstation com GPU de 96 GB ou DGX Spark |

Para equipes que vão testar o Nano ou desenvolver agentes antes do servidor de produção, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 96 GB carrega o modelo em FP8 com folga para KV cache e permite medir latência e consumo reais.

## E a licença?

Nano e Super usam a NVIDIA Nemotron Open Model License, e os model cards dizem que estão prontos para uso comercial. O Ultra adotou a OpenMDW-1.1, que a NVIDIA descreve como a licença permissiva da Linux Foundation, com termos claros para usar, modificar, redistribuir e implantar. Leia o texto completo com o jurídico antes da produção; os pontos de atenção gerais estão em [licença de LLM open source para uso comercial](https://blog.tyar.com.br/licenca-de-llm-open-source-uso-comercial/).

## Erros comuns

- **Comprar pelo mínimo oficial.** O mínimo carrega o modelo; produção precisa de memória para KV cache e picos.
- **Usar BF16 em Blackwell sem motivo.** O Super e o Ultra foram treinados em NVFP4; servir em BF16 multiplica a memória de pesos por cerca de 3,5.
- **Esperar desempenho de Blackwell em Hopper com NVFP4.** Em H100/H200, o ganho do FP4 não aparece da mesma forma.
- **Ativar 1M de contexto para todos.** Reserva memória que a maioria das requisições não usa.
- **Escolher o Ultra quando o Super resolve.** Para RAG e chatbots internos, teste primeiro o Super: ele cabe em uma GPU e custa uma fração do servidor do Ultra.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations com GPU para rodar modelos abertos como o Nemotron 3, partindo do caso de uso, do número de usuários e do contexto necessário. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com múltiplas GPUs](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – Nemotron 3 Super 120B-A12B NVFP4 (Hugging Face)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4)
- [NVIDIA – Nemotron 3 Nano 30B-A3B FP8 (Hugging Face)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-FP8)
- [NVIDIA – Nemotron 3 Ultra 550B-A55B BF16 (Hugging Face)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16)
- [TensorRT-LLM – Deployment Guide for Nemotron v3 (Ultra & Super)](https://nvidia.github.io/TensorRT-LLM/deployment-guide/deployment-guide-for-nemotron-3-on-trtllm.html)
- [NVIDIA – Nemotron 3 Nano: a new standard for efficient, open, and intelligent agentic models](https://huggingface.co/blog/nvidia/nemotron-3-nano-efficient-open-intelligent-models)
- [NVIDIA Technical Blog – Nemotron 3 Ultra powers faster, more efficient reasoning for long-running agents](https://developer.nvidia.com/blog/nvidia-nemotron-3-ultra-powers-faster-more-efficient-reasoning-for-long-running-agents/)
- [NVIDIA Research – Nemotron 3 Ultra](https://research.nvidia.com/labs/nemotron/Nemotron-3-Ultra/)
- [NVIDIA – Deploy Nemotron 3 Super on DGX Spark](https://build.nvidia.com/spark/nemotron/instructions-super)
