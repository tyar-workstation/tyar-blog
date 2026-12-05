---
title: "MLOps on-premise: infraestrutura para levar IA à produção"
slug: "mlops-on-premise-infraestrutura-e-ferramentas"
description: "MLOps on-premise: MLflow, Kubeflow, KServe e vLLM, o hardware de cada camada e como dimensionar a plataforma para colocar modelos de IA em produção."
date: "2026-12-05"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["MLOps on-premise", "MLflow", "KServe", "Kubeflow Pipelines", "model registry", "treinamento contínuo", "vLLM"]
focus_keyword: "MLOps on-premise"
link_terms: ["MLOps on-premise", "plataforma de MLOps", "MLflow", "KServe"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é MLOps on-premise?"
    a: "É o conjunto de práticas e ferramentas que automatiza treino, versionamento, implantação e monitoramento de modelos de IA rodando na infraestrutura da própria empresa, e não em um serviço de nuvem. Na prática envolve um registro de experimentos e modelos (como o MLflow), um orquestrador de pipelines, uma camada de serving (como KServe com vLLM) e monitoramento."
  - q: "Quais ferramentas formam uma plataforma de MLOps open source?"
    a: "Uma combinação comum é MLflow para rastrear experimentos e registrar modelos, Kubeflow Pipelines ou outro orquestrador para automatizar o treino, KServe para servir modelos em Kubernetes, vLLM como motor de inferência de LLMs e Prometheus com DCGM para monitorar as GPUs."
  - q: "O MLflow precisa de GPU?"
    a: "Não. O servidor de rastreamento do MLflow é uma aplicação web com banco de dados e armazenamento de artefatos; roda em CPU. Por padrão usa SQLite, e a própria documentação recomenda PostgreSQL ou MySQL em produção com muitos acessos simultâneos. As GPUs ficam com os jobs de treino e com o serving."
  - q: "Qual é o primeiro passo para adotar MLOps na empresa?"
    a: "Sair do nível 0 (processo manual) para o nível 1 descrito pelo Google Cloud: automatizar o pipeline de treino, registrar cada modelo com seus metadados e servir a partir de um registro. Isso pede pouco hardware extra: um servidor de serviços, storage de objetos e o servidor com GPU que já existe."
---

# MLOps on-premise: infraestrutura e ferramentas para levar IA à produção

MLOps on-premise é rodar dentro da empresa a esteira que leva um modelo de IA do experimento à produção: rastreamento de experimentos, registro de modelos, pipelines de treino automatizados, serving e monitoramento. A infraestrutura tem quatro camadas (serviços de controle em CPU, storage de objetos, GPUs de treino e GPUs de inferência), e o erro mais comum é comprar só a última.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Uma plataforma de MLOps open source típica combina MLflow (experimentos e registro de modelos), um orquestrador de pipelines (Kubeflow Pipelines ou similar), KServe com vLLM para servir e Prometheus/DCGM para monitorar.
- Os serviços de controle (MLflow, banco de dados, registry de containers, plano de controle do Kubernetes) rodam em CPU; as GPUs ficam com treino e inferência.
- O storage de objetos compatível com S3 é a peça central: guarda datasets, checkpoints e artefatos dos modelos.
- Comece pelo nível 1 de maturidade (pipeline de treino automatizado e modelo servido a partir do registro) antes de tentar CI/CD completo.

## O que é MLOps e por que levar para dentro da empresa?

O Google Cloud resume o problema numa frase citada em quase todo projeto: apenas uma pequena fração de um sistema de ML real é composta pelo código de ML. O resto é coleta e validação de dados, testes, gerenciamento de metadados, infraestrutura de serving e monitoramento.

A mesma referência define três níveis de maturidade:

| Nível | Como funciona | O que exige de infraestrutura |
|---|---|---|
| 0 – manual | Criação e implantação dos modelos totalmente manuais; notebooks e cópia de arquivos | Uma workstation ou servidor com GPU |
| 1 – automação do pipeline | Treinamento contínuo: o pipeline de ML roda sozinho quando chegam dados novos; modelos vão para um registro | Orquestrador, registro de modelos, metadados, storage de objetos |
| 2 – CI/CD de pipelines | Além do treino, o próprio pipeline é testado, versionado e implantado de forma automática | Controle de versão, serviços de build e teste, deploy automatizado |

Levar isso para on-premise faz sentido quando os dados não podem sair da empresa (caso típico de dados pessoais sob a LGPD), quando as GPUs já são próprias e a conta da nuvem cresce com o uso contínuo, ou quando a latência de inferência precisa ser local.

## Quais são as camadas de uma plataforma de MLOps on-premise?

### 1. Rastreamento de experimentos e registro de modelos

O MLflow é o padrão de fato em open source. A linha 3.x ampliou o foco para IA generativa (rastreamento de prompts, avaliações com LLM como juiz e, na versão 3.15, um registro de servidores MCP). Para infraestrutura, o que importa é a arquitetura do servidor de rastreamento:

- **Backend store:** guarda parâmetros, métricas e metadados. O padrão é SQLite; a documentação recomenda PostgreSQL ou MySQL para produção com alta concorrência.
- **Artifact store:** guarda modelos, checkpoints e arquivos. Aceita destinos compatíveis com S3; o servidor pode atuar como proxy dos artefatos ou deixar os clientes gravarem direto no storage. Desde a 3.15, uploads e downloads podem usar URLs pré-assinadas, sem passar pelo servidor.
- **Escala:** para volume grande de requisições, a documentação sugere separar uma instância só de artefatos (`--artifacts-only`). Os jobs internos do servidor, por padrão, suportam apenas uma réplica.

Nada disso usa GPU. Um servidor de serviços em CPU, com SSDs para o banco de dados, atende o MLflow, o banco, o registry de imagens de container e ferramentas de CI.

### 2. Orquestração de pipelines e agendamento de GPU

O pipeline de treino contínuo precisa de alguém que dispare as etapas (ingestão, validação, treino, avaliação, registro) e de alguém que distribua as GPUs entre os jobs. Em Kubernetes, isso fica com o Kubeflow Pipelines (ou Argo Workflows) somado ao NVIDIA GPU Operator; o caminho alternativo, comum em pesquisa, é Slurm. Detalhamos a parte de GPUs em [Kubernetes com GPU para IA: GPU Operator e DRA](https://blog.tyar.com.br/kubernetes-com-gpu-para-ia-gpu-operator-e-dra/).

Para que o cluster sobreviva à queda de um nó, o plano de controle do Kubernetes costuma usar três nós (o etcd precisa de quórum). Esses nós também rodam em CPU; não faz sentido gastar slots de GPU com eles.

### 3. Treino e fine-tuning

É a camada que mais consome GPU, mas que roda em janelas: o pipeline de treino contínuo ocupa as placas por horas e as libera. O dimensionamento depende do método (LoRA, QLoRA ou fine-tuning completo) e do tamanho do modelo; os números estão em [servidor para fine-tuning de LLM: GPU, VRAM e RAM](https://blog.tyar.com.br/servidor-para-fine-tuning-de-llm-gpu-vram-e-ram/).

### 4. Serving (inferência)

O KServe é um projeto em incubação na CNCF que padroniza a inferência de modelos preditivos e generativos em Kubernetes. Para LLMs, usa vLLM e llm-d como motores, expõe protocolo compatível com a API da OpenAI e traz autoscaling por requisição, cache de modelos e offloading de KV cache para CPU e disco. Escala até zero exige a instalação com Knative; a instalação "raw" do Kubernetes não oferece esse recurso nem implantação canário.

Na escolha do motor de inferência, as diferenças entre vLLM e Ollama pesam mais que o orquestrador; comparamos os dois em [vLLM ou Ollama: qual usar para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/).

### 5. Monitoramento

Duas frentes: a saúde do hardware (uso, memória, temperatura e erros das GPUs, via DCGM e Prometheus) e a saúde do modelo (latência, filas, uso de KV cache, deriva dos dados). A primeira está em [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## Qual hardware cada camada pede?

| Camada | Ferramentas típicas | Onde roda | Ponto crítico de hardware |
|---|---|---|---|
| Controle e serviços | MLflow, PostgreSQL, registry de containers, CI | Servidor em CPU (ou VMs) | SSD para o banco, redundância de fonte e disco |
| Plano de controle | Kubernetes (3 nós) ou Slurm | Servidores em CPU | Alta disponibilidade, rede de gerenciamento separada |
| Dados e artefatos | Storage de objetos S3, NAS para datasets | Storage dedicado | Capacidade útil, throughput para carregar checkpoints |
| Treino | PyTorch, frameworks de fine-tuning | Servidores com GPU | VRAM total, interconexão entre GPUs, rede entre nós |
| Inferência | KServe, vLLM | Servidores com GPU | VRAM para modelo + KV cache, latência |
| Monitoramento | Prometheus, Grafana, DCGM | Servidor em CPU | Retenção de séries temporais em disco |

O storage merece atenção à parte: checkpoints de LLMs são grandes e o pipeline grava um a cada rodada de treino. Políticas de retenção no registro de modelos e um storage de objetos dimensionado pela capacidade útil (não bruta) evitam surpresa. Veja [storage para IA: como dimensionar](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).

## Exemplos de dimensionamento

**Equipe pequena, nível 0 para 1.** Dois ou três cientistas de dados e um modelo em produção. Um servidor com GPU já existente passa a receber jobs agendados; um servidor de serviços em CPU roda MLflow com PostgreSQL e um storage de objetos compatível com S3; o serving pode ser um container de vLLM gerenciado por Docker Compose. Kubernetes ainda não é obrigatório.

**Área de IA com vários modelos, nível 1.** Vários times, treino contínuo semanal, alguns modelos servidos. Cluster Kubernetes com três nós de controle em CPU, nós de GPU separados entre treino e inferência (para que um job de treino não derrube a latência do chatbot), Kubeflow Pipelines, KServe e monitoramento centralizado. Rede de dados separada da de gerenciamento.

**Plataforma interna, nível 2.** Pipelines versionados e testados como software, vários ambientes (desenvolvimento, homologação, produção) e auditoria. Somam-se registry de containers redundante, runners de CI com acesso a GPU para testes de modelo e storage com versionamento e retenção. Para quem prototipa antes de subir ao cluster, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com a mesma pilha de software reduz o atrito entre o notebook e a produção.

## Erros comuns

- **Comprar GPU antes de definir a esteira.** Sem registro de modelos e pipeline, a GPU fica ociosa entre execuções manuais.
- **Treino e inferência nas mesmas placas, sem isolamento.** Um job de fine-tuning disputa VRAM com o serving e a latência dispara. Separe nós ou use particionamento (MIG) com cotas.
- **MLflow com SQLite em produção.** Funciona em teste; com vários usuários simultâneos, a documentação indica PostgreSQL ou MySQL.
- **Artefatos no disco local do servidor.** Se o servidor cai, os modelos registrados vão junto. Use storage de objetos com redundância e backup.
- **Monitorar só o hardware.** GPU saudável com modelo degradado por deriva de dados continua sendo incidente.
- **Pular direto para o nível 2.** CI/CD de pipelines sem antes ter treino automatizado e registro funcionando gera complexidade sem retorno.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para empresas de todos os portes, com mais de 25 anos de experiência e mais de 18.700 máquinas entregues. Para uma plataforma de MLOps on-premise, isso inclui os servidores com GPU para treino e inferência, os servidores de serviços e o storage, dimensionados a partir dos seus modelos e do seu nível de maturidade. Veja as soluções de [infraestrutura para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Google Cloud – MLOps: pipelines de entrega contínua e automação no aprendizado de máquina](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning?hl=pt-br)
- [MLflow – Tracking Server (documentação de self-hosting)](https://www.mlflow.org/docs/latest/self-hosting/architecture/tracking-server/)
- [MLflow – notas da versão 3.15.0](https://github.com/mlflow/mlflow/releases/tag/v3.15.0)
- [MLflow 3](https://mlflow.org/docs/latest/ml/mlflow-3/)
- [KServe – repositório oficial](https://github.com/kserve/kserve)
