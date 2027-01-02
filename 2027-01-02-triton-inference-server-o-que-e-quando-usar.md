---
title: "Triton Inference Server: o que é, quando usar e hardware"
slug: "triton-inference-server-o-que-e-quando-usar"
description: "Triton Inference Server (Dynamo-Triton): o que é, como batching dinâmico e múltiplas instâncias aumentam o uso da GPU e como dimensionar o servidor."
date: "2027-01-02"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["Triton Inference Server", "Dynamo-Triton", "batching dinâmico", "instance_group", "ONNX Runtime", "TensorRT", "Model Analyzer"]
focus_keyword: "triton inference server"
link_terms: ["Triton Inference Server", "Dynamo-Triton", "batching dinâmico", "servir modelos de visão computacional"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é o Triton Inference Server?"
    a: "É um software open source da NVIDIA (licença BSD-3) para servir modelos de IA em produção via HTTP/REST e gRPC. Hoje se chama NVIDIA Dynamo-Triton e roda modelos TensorRT, PyTorch, ONNX, OpenVINO, Python e RAPIDS FIL."
  - q: "Triton substitui o vLLM para LLMs?"
    a: "Não necessariamente. Para LLMs, a NVIDIA posiciona o Dynamo e motores como vLLM e TensorRT-LLM. O Triton brilha quando a empresa precisa servir vários modelos de tipos diferentes (visão, embeddings, classificadores, pipelines) no mesmo servidor."
  - q: "Triton é pago?"
    a: "O software é open source e gratuito no GitHub e no NGC. Suporte empresarial e APIs estáveis fazem parte da assinatura NVIDIA AI Enterprise, que tem avaliação de 90 dias."
  - q: "Triton roda sem GPU?"
    a: "Sim. Segundo a NVIDIA, ele roda em GPUs NVIDIA, outros aceleradores e CPUs x86 e Arm, além de ter versões para Jetson e Windows. O ganho de desempenho, porém, vem principalmente das GPUs."
  - q: "Como saber quantas instâncias de modelo cabem em uma GPU?"
    a: "Use o Model Analyzer, que testa combinações de batch e número de instâncias medindo uso de memória e de computação da GPU, e escolha a configuração que cabe na VRAM com a latência desejada."
---

# Triton Inference Server: o que é, quando usar e que hardware ele pede

O Triton Inference Server, hoje chamado NVIDIA Dynamo-Triton, é um servidor de inferência open source que coloca modelos de IA em produção por HTTP/REST e gRPC, com suporte a TensorRT, PyTorch, ONNX, OpenVINO e Python. Ele vale a pena quando a empresa precisa servir vários modelos, de tipos diferentes, na mesma infraestrutura de GPU, aproveitando batching dinâmico e múltiplas instâncias para extrair mais inferências por segundo do mesmo hardware.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Triton é open source (BSD-3) e foi renomeado para NVIDIA Dynamo-Triton; a versão 2.73.0 corresponde ao contêiner 26.09 do NGC.
- Os dois recursos que mais afetam o hardware são o **batching dinâmico** e a **execução concorrente** (várias instâncias do modelo por GPU).
- No exemplo oficial da NVIDIA em uma A100, as duas técnicas juntas levaram um modelo ONNX de 975 para 4.134 inferências/s e reduziram a latência p95 de 34 ms para 8,2 ms.
- Para LLMs, a NVIDIA recomenda o Dynamo (que integra o Triton) ou motores dedicados; o Triton puro é mais forte em visão computacional, embeddings e pipelines com vários modelos.
- O dimensionamento certo sai de medição: Model Analyzer + métricas Prometheus na porta 8002.

## O que é o Triton Inference Server?

O Triton é o software que fica entre a aplicação e a GPU: recebe requisições, organiza filas, agrupa pedidos em lotes, executa o modelo no backend correto e devolve a resposta. Segundo a NVIDIA, ele roda em GPUs NVIDIA, outros aceleradores e CPUs x86 e Arm, com contêineres Linux no NGC e binários para Windows e Jetson no GitHub.

Principais recursos listados no repositório oficial:

| Recurso | Para que serve |
|---|---|
| Backends TensorRT, PyTorch, ONNX Runtime, OpenVINO, Python, RAPIDS FIL | Servir modelos de frameworks diferentes no mesmo servidor |
| Batching dinâmico e sequence batching | Agrupar requisições (modelos sem estado e com estado) |
| Execução concorrente (`instance_group`) | Rodar várias cópias do modelo na mesma GPU ou em GPUs diferentes |
| Ensembles e BLS | Montar pipelines (pré-processamento → modelo → pós-processamento) |
| Protocolos HTTP/REST e gRPC (KServe v2) | Integração padrão com aplicações e Kubernetes |
| Métricas Prometheus | Uso de GPU, vazão, latência e fila por modelo |

## Triton, vLLM ou Dynamo: qual usar?

A confusão é comum porque todos "servem modelos". A diferença está no tipo de carga:

| Cenário | Escolha mais comum |
|---|---|
| Vários modelos de visão, OCR, classificação ou embeddings | Triton |
| Pipeline com pré/pós-processamento e mais de um modelo | Triton (ensemble/BLS) |
| Chat com LLM para muitos usuários | vLLM, SGLang ou TensorRT-LLM |
| LLM distribuído em vários nós, com roteamento avançado | NVIDIA Dynamo |
| Mistura de LLM e modelos tradicionais | Dynamo com componente Triton, ou Triton + motor de LLM lado a lado |

A própria NVIDIA descreve o Dynamo como "projetado para inferência de LLM" e complementar ao Dynamo-Triton. A documentação do Dynamo mostra a integração: modelos Triton são servidos pelo frontend do Dynamo via gRPC KServe, com roteamento round-robin. Para comparar os motores de LLM em detalhe, veja [vLLM, SGLang ou TensorRT-LLM: qual motor de inferência usar](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/).

## Como o batching dinâmico aumenta o uso da GPU?

Uma GPU processa um lote de 8 imagens quase no mesmo tempo que processa 1. Sem batching, cada requisição ocupa a GPU sozinha e boa parte dos núcleos fica ociosa. O batching dinâmico junta requisições que chegam próximas e as executa juntas. No `config.pbtxt` do modelo, basta:

```
dynamic_batching {
  max_queue_delay_microseconds: 100
}
```

O parâmetro `max_queue_delay_microseconds` define quanto tempo o Triton pode esperar para formar um lote maior: mais espera aumenta a vazão, mas acrescenta latência. Modelos com estado (que dependem de requisições anteriores) usam o sequence batcher.

## O que é execução concorrente e quantas instâncias usar?

Com `instance_group`, o Triton carrega mais de uma cópia do modelo na GPU, e enquanto uma instância transfere dados a outra calcula:

```
instance_group [
  {
    count: 2
    kind: KIND_GPU
  }
]
```

Cada instância consome sua própria fatia de VRAM, então o número possível depende do tamanho do modelo e da memória da placa.

### O que mostram os números oficiais

No tutorial da NVIDIA, um modelo de reconhecimento de texto em ONNX rodando em uma A100, com concorrência de 16 requisições:

| Configuração | Inferências/s | Latência p95 |
|---|---|---|
| Sem batching, 1 instância | 975 | 34,0 ms |
| Batching dinâmico | 3.188 | 10,6 ms |
| Batching dinâmico + 2 instâncias por GPU | 4.134 | 8,2 ms |

Com uma só instância e batching, a GPU chegou a 74% de uso; a segunda instância ocupou a folga. A NVIDIA alerta que o ganho não é linear e depende do modelo. A lição para o comprador: **configuração de software pode valer mais de 4x em vazão no mesmo hardware**, e isso deve ser testado antes de decidir quantas GPUs comprar.

## Como dimensionar o hardware para Triton

O Triton não tem "requisito mínimo" próprio relevante; quem define o hardware são os modelos servidos e a carga. Um roteiro prático:

1. **Liste os modelos e a memória de cada um** (pesos + ativações no batch máximo). Some o consumo de todas as instâncias que ficarão carregadas ao mesmo tempo; o total precisa caber na VRAM com folga.
2. **Defina a carga-alvo**: requisições por segundo no pico e latência máxima aceitável (p95 ou p99).
3. **Meça com Model Analyzer e Perf Analyzer.** O Model Analyzer testa combinações de batch e número de instâncias medindo memória e computação da GPU, e mostra como combinar vários modelos na mesma placa sem estourar a VRAM.
4. **Escolha a GPU pelo perfil**: modelos pequenos de visão e embeddings costumam ser limitados por computação e se beneficiam de várias instâncias; modelos grandes pedem mais VRAM. Para dividir uma GPU grande entre modelos isolados, considere [MIG para dividir a GPU entre usuários e cargas](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/).
5. **Não esqueça CPU e rede**: pré-processamento de imagens e vídeo (decodificação, redimensionamento) pode gargalar na CPU antes da GPU; com câmeras, a banda de entrada também conta.

Em casos de visão computacional, a contagem de fluxos por GPU é o ponto crítico; tratamos isso em [análise de vídeo com IA: quantas câmeras por GPU](https://blog.tyar.com.br/analise-de-video-com-ia-cftv-quantas-cameras-por-gpu/). Se a carga ainda é pequena ou está em fase de prova de conceito, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma GPU profissional costuma bastar para validar a configuração do Triton antes de partir para servidor em rack.

### Exemplos de perfil

| Perfil de uso | O que pesa no dimensionamento |
|---|---|
| Inspeção visual em linha de produção (poucos modelos, baixa latência) | Latência p99, instâncias por GPU, CPU para pré-processamento |
| Serviço central de embeddings para RAG | Vazão em lotes grandes, batching dinâmico agressivo |
| Plataforma com dezenas de modelos de equipes diferentes | VRAM total, isolamento (MIG), orquestração em Kubernetes |
| Pipeline OCR + classificação + extração | Ensemble/BLS, equilíbrio entre etapas GPU e CPU |

## Como monitorar o Triton em produção?

Por padrão, as métricas ficam em `http://localhost:8002/metrics`, no formato Prometheus. As mais úteis para capacidade:

- `nv_gpu_utilization` e `nv_gpu_memory_used_bytes`: uso de GPU e VRAM.
- `nv_gpu_power_usage`: consumo em watts, útil para planejar energia.
- `nv_inference_queue_duration_us` e `nv_inference_pending_request_count`: tempo e tamanho da fila. Fila crescendo com GPU perto de 100% é o sinal de que falta hardware.
- `nv_inference_request_success` e `nv_inference_count`: requisições e inferências efetivas (um lote de n conta como n).

Essas métricas entram no mesmo painel descrito em [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## Erros comuns

- **Comprar GPU antes de testar batching e instâncias.** O exemplo oficial mostra mais de 4x de diferença de vazão só com configuração.
- **Usar Triton puro para chat com LLM em escala** quando um motor dedicado (vLLM, TensorRT-LLM) ou o Dynamo resolvem melhor.
- **Subestimar a VRAM de várias instâncias.** Cada cópia ocupa memória própria; some todas.
- **Esquecer o pré-processamento na CPU**, que vira gargalo em pipelines de imagem e vídeo.
- **Ajustar `max_queue_delay_microseconds` sem medir latência p95/p99**, ganhando vazão à custa do SLA.
- **Confundir licenças:** o Triton é gratuito; suporte corporativo e APIs estáveis vêm pela NVIDIA AI Enterprise.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations com GPU para inferência, com consultoria desde o primeiro contato para dimensionar VRAM, número de GPUs, CPU e rede a partir dos modelos que a sua empresa vai servir. Veja as opções de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores para data center](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA Dynamo-Triton (página oficial)](https://developer.nvidia.com/dynamo-triton)
- [Triton: Dynamic Batching & Concurrent Model Execution (tutorial NVIDIA)](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/tutorials/Conceptual_Guide/Part_2-improving_resource_utilization/README.html)
- [Triton: Metrics (documentação NVIDIA)](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/metrics.html)
- [Triton: Model Analyzer (documentação NVIDIA)](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/model_analyzer.html)
- [Repositório triton-inference-server/server (GitHub)](https://github.com/triton-inference-server/server)
- [Dynamo: backend Triton (documentação NVIDIA)](https://docs.nvidia.com/dynamo/latest/knowledge-base/modular-components/backends/triton/overview)
- [Triton: release notes](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/introduction/release_notes.html)
