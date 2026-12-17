---
title: "LLM offline em rede isolada (air-gapped): como montar"
slug: "llm-offline-air-gapped-ia-em-rede-isolada"
description: "Como rodar LLM offline em rede isolada (air-gapped): registro local, espelho de pacotes, cache de modelos, licenças NVIDIA e o hardware que muda."
date: "2026-12-17"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["LLM offline", "air-gapped", "rede isolada", "HF_HUB_OFFLINE", "GPU Operator air-gapped", "NVIDIA NIM", "Open WebUI offline"]
focus_keyword: "LLM offline air-gapped"
link_terms: ["LLM offline", "IA em rede isolada", "ambiente air-gapped", "instalação air-gapped"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Dá para rodar um LLM totalmente sem internet?"
    a: "Sim. Depois que os pesos do modelo, as imagens de contêiner e os pacotes do sistema estão dentro da rede isolada, a inferência não precisa de nenhuma conexão externa. A internet só é usada numa fase separada, fora do ambiente, para baixar e conferir esses arquivos antes da transferência."
  - q: "Como impedir que as bibliotecas da Hugging Face tentem acessar a internet?"
    a: "Defina HF_HUB_OFFLINE=1. Segundo a documentação do huggingface_hub, com essa variável nenhuma chamada HTTP é feita ao Hub e só os arquivos já em cache são usados; se o arquivo não estiver no cache, a biblioteca gera erro."
  - q: "A licença NVIDIA AI Enterprise funciona em rede isolada?"
    a: "Funciona. O NVIDIA License System tem o Delegated License Service (DLS), uma instância local totalmente desconectada do portal; as licenças são baixadas do portal e enviadas à instância manualmente. Também existe licenciamento node-locked por arquivo local, a partir do vGPU 15.0."
  - q: "Precisa de servidor extra para um ambiente air-gapped?"
    a: "Normalmente sim: além dos servidores com GPU, o ambiente precisa de um registro de contêineres, um espelho de pacotes do sistema operacional e um repositório de modelos internos. Em projetos pequenos, os três serviços cabem num único servidor de apoio com bastante storage."
---

# LLM offline em rede isolada (air-gapped): como montar

Rodar um LLM offline em rede isolada (air-gapped) é possível: a inferência não precisa de internet, desde que pesos do modelo, imagens de contêiner, drivers e pacotes do sistema sejam levados para dentro do ambiente com antecedência. O trabalho real está na logística de dentro e fora da rede (registro local, espelho de pacotes, cache de modelos e licenças), não na GPU.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Ambiente air-gapped exige duas fases: uma estação conectada (fora da rede) que baixa e confere tudo, e o ambiente isolado que só recebe arquivos.
- Você precisa de três serviços locais: registro de contêineres, espelho de pacotes do sistema operacional e repositório de modelos.
- Variáveis como `HF_HUB_OFFLINE=1`, `OFFLINE_MODE=true` (Open WebUI) e `OLLAMA_NO_CLOUD=1` evitam chamadas externas, mas não substituem o bloqueio na rede.
- Licenças NVIDIA funcionam desconectadas via DLS (servidor local) ou licença node-locked por arquivo.
- Prefira modelos em formato safetensors: carregar o arquivo não executa código.

## Quando uma empresa precisa de IA air-gapped?

Rodar o modelo [on-premise já resolve boa parte das exigências da LGPD](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/), porque os dados não saem para uma API externa. O air-gap vai além: o próprio servidor não tem rota para a internet. Isso aparece em:

- órgãos públicos, defesa e segurança, com dados classificados;
- bancos, seguradoras e saúde, quando a política interna proíbe qualquer saída de rede dos sistemas que tocam dados sensíveis;
- indústria com redes de automação (OT) segregadas;
- P&D com propriedade intelectual de alto valor.

Se o seu caso é apenas "não mandar dados para fora", um [ChatGPT corporativo on-premise](https://blog.tyar.com.br/chatgpt-corporativo-on-premise-como-montar-ia-privada/) com firewall bem configurado costuma bastar. O air-gap acrescenta custo operacional: toda atualização vira um processo de importação.

## Como funciona a arquitetura em duas fases?

A documentação da NVIDIA para o NIM descreve exatamente esse fluxo: uma fase conectada, em que o modelo é baixado para um cache, e uma fase isolada, que usa o mesmo contêiner e o mesmo modelo carregados do armazenamento local. A NVIDIA também deixa claro que os pesos do modelo **não** vêm dentro do contêiner; são transferidos à parte.

| Componente | Fase conectada (fora) | Fase isolada (dentro) |
|---|---|---|
| Imagens de contêiner | `docker pull` e `docker save` | `docker load` e push para o registro local |
| Pacotes do SO | espelho com apt-mirror (Ubuntu) ou reposync (RHEL) | repositório interno apontado nos servidores |
| Pesos do modelo | download para cache (Hugging Face, NGC) | cópia para o repositório de modelos |
| Licenças | download no portal NVIDIA | upload manual no DLS local |
| Transferência | tar/zip, rsync ou mídia física | verificação de hash e antivírus na entrada |

### Kubernetes com GPU em rede isolada

Se o cluster usa o [GPU Operator no Kubernetes](https://blog.tyar.com.br/kubernetes-com-gpu-para-ia-gpu-operator-e-dra/), a NVIDIA documenta cenários de instalação que vão de proxy com internet limitada até "Full Air-Gapped" com ou sem proxy. Sem internet, todas as imagens (operator, driver, container toolkit, device plugin, dcgm-exporter, validator e outras) precisam estar num registro local acessível a todos os nós. O contêiner do driver também baixa pacotes do sistema (para Ubuntu, `linux-headers`, `linux-image` e `linux-modules` da versão do kernel), então é preciso um espelho do repositório da distribuição. A própria NVIDIA aponta o atalho: usar contêineres de driver pré-compilados elimina a necessidade desse espelho de pacotes.

Em servidor único, sem Kubernetes, vale o mesmo raciocínio. O passo a passo de [driver NVIDIA, CUDA e Docker no servidor de IA](https://blog.tyar.com.br/configurar-servidor-de-ia-driver-nvidia-cuda-e-docker/) precisa ser feito a partir de instaladores locais e de um repositório interno, não do repositório público.

## Como levar o modelo para dentro e impedir chamadas externas?

Cada ferramenta tem seu ajuste. O ponto em comum: deixar o cache pronto antes de cortar a rede.

| Ferramenta | Onde ficam os modelos | Ajuste para modo offline |
|---|---|---|
| Bibliotecas Hugging Face (Transformers, vLLM) | `HF_HUB_CACHE` (padrão `~/.cache/huggingface/hub`) | `HF_HUB_OFFLINE=1`: nenhuma chamada HTTP ao Hub; só o cache é lido |
| Ollama | `/usr/share/ollama/.ollama/models` no Linux, ou `OLLAMA_MODELS` | `OLLAMA_NO_CLOUD=1` desliga modelos e busca na nuvem |
| NVIDIA NIM | `NIM_CACHE_PATH` (padrão `/opt/nim/.cache`) ou `NIM_MODEL_PATH` | `download-to-cache` ou `create-model-store` fora; dentro, sem `NGC_API_KEY` |
| Open WebUI | cache de embeddings em `/app/backend/data/cache/embedding/models/` | `OFFLINE_MODE=true` (ativa `HF_HUB_OFFLINE` e desliga verificação de versão) |

Três detalhes que costumam derrubar o primeiro teste:

1. **Embeddings e reranker também são modelos.** No Open WebUI, o modelo de embeddings precisa ser baixado na fase conectada e copiado para o cache; com `HF_HUB_OFFLINE=1`, modelo ausente não é baixado.
2. **Variável de ambiente não é firewall.** A documentação do Open WebUI avisa que essas variáveis cobrem só downloads e verificações de atualização; APIs externas, OAuth e busca na web continuam tentando sair se a rede permitir. O bloqueio tem de estar na rede (por exemplo, rede Docker `internal: true` ou ausência de rota).
3. **Teste sem rede de verdade.** A NVIDIA sugere validar o NIM com `--network none` e checar o endpoint `/v1/health/ready`. Se subir assim, está realmente offline.

## E as licenças NVIDIA sem internet?

Quem usa [NVIDIA AI Enterprise](https://blog.tyar.com.br/nvidia-ai-enterprise-licenca-preco-quando-precisa/) ou vGPU tem duas opções documentadas no NVIDIA License System:

- **DLS (Delegated License Service):** instância local "totalmente desconectada" do portal; as licenças são baixadas do portal e enviadas manualmente à instância, que as distribui aos servidores da rede isolada.
- **Node-locked:** o servidor sem rede obtém a licença a partir de um arquivo instalado localmente. Disponível a partir do vGPU 15.0.

O DLS costuma ser a escolha quando há vários servidores ou VMs com GPU; node-locked atende uma máquina isolada.

## O que muda no hardware?

A GPU é dimensionada como em qualquer servidor de inferência (modelo, contexto, usuários simultâneos). O que muda é o entorno:

- **Servidor de apoio:** registro de contêineres, espelho de pacotes, repositório de modelos e, se houver, DLS. Em ambientes pequenos, cabem numa única máquina.
- **Storage maior que o de produção:** você guarda as versões atuais e anteriores de modelos e imagens para poder voltar atrás. Só os pesos de um modelo de 70 bilhões de parâmetros em BF16 ocupam cerca de 140 GB (2 bytes por parâmetro); com três ou quatro modelos e duas versões de cada, o repositório passa de 1 TB rapidamente.
- **Estação de transferência:** máquina na rede conectada que baixa, confere hashes e grava a mídia. Ela nunca é ligada à rede isolada.
- **Monitoramento local:** sem SaaS de observabilidade, métricas de GPU (DCGM, Prometheus) e logs ficam dentro do ambiente.

Para pilotos e laboratórios isolados, uma estação com GPU profissional pode concentrar inferência e repositório; vale montar uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com SSD NVMe de alta capacidade para o cache de modelos.

### Exemplo de dimensionamento

Assistente interno para 50 usuários num órgão público, sem nenhuma saída de rede:

| Item | Configuração de referência |
|---|---|
| Inferência | 1 servidor com 2 GPUs de 96 GB (ex.: RTX PRO 6000 Server Edition) |
| Apoio | 1 servidor com registro Harbor, espelho apt e repositório de modelos, 2 × SSD NVMe em RAID 1 + HDDs para histórico |
| Licenças | DLS local, se usar NVIDIA AI Enterprise |
| Transferência | estação externa + mídia criptografada, com checagem de hash SHA-256 |

## Erros comuns

- **Baixar só o LLM e esquecer o resto:** tokenizer, modelo de embeddings, reranker, Whisper e dependências Python também precisam entrar.
- **Usar arquivos em formato pickle de origem desconhecida:** o formato safetensors foi criado para substituir o pickle e impede a execução de código ao carregar o arquivo; dê preferência a ele.
- **Misturar versões entre as fases:** a NVIDIA recomenda o mesmo contêiner e o mesmo modelo nas duas fases. Driver, CUDA e contêiner devem ser testados juntos antes da importação.
- **Não ter processo de atualização:** sem rotina mensal (ou trimestral) de importação, o ambiente envelhece com falhas de segurança abertas.
- **Confiar só em variáveis de ambiente:** o isolamento precisa ser garantido pela rede, não pelo software.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores de IA prontos para operar em rede isolada, com consultoria desde o primeiro contato e suporte pós-venda, a partir de +25 anos de experiência e +18.700 máquinas entregues. Veja as configurações de [servidores para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e, para o servidor de apoio com registro e repositório, as opções de [storage](https://tyar.com.br/produtos/storage).

---

**Fontes:**

- [NVIDIA – Install GPU Operator in Air-Gapped Environments](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/25.3/install-gpu-operator-air-gapped.html)
- [NVIDIA NIM for LLMs – Air-Gap Deployment](https://docs.nvidia.com/nim/large-language-models/2.1.4/deployment/air-gap-deployment.html)
- [NVIDIA License System User Guide](https://docs.nvidia.com/license-system/latest/nvidia-license-system-user-guide/)
- [Hugging Face Hub – Environment variables](https://huggingface.co/docs/huggingface_hub/v1.1.1/en/package_reference/environment_variables)
- [Open WebUI – Offline mode](https://docs.openwebui.com/tutorials/maintenance/offline-mode)
- [Ollama – FAQ](https://docs.ollama.com/faq)
- [PyTorch – Safetensors](https://pytorch.org/projects/safetensors/)
