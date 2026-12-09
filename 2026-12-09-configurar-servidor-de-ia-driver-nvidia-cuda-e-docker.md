---
title: "Como configurar servidor de IA: driver NVIDIA, CUDA e Docker"
slug: "configurar-servidor-de-ia-driver-nvidia-cuda-e-docker"
description: "Como configurar servidor de IA: qual branch de driver NVIDIA usar, CUDA 13, módulos open, Fabric Manager em HGX, persistência e Container Toolkit."
date: "2026-12-09"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["configurar servidor de IA", "driver NVIDIA data center", "CUDA 13", "Fabric Manager", "NVIDIA Container Toolkit", "nvidia-persistenced", "LTSB"]
focus_keyword: "configurar servidor de IA"
link_terms: ["driver NVIDIA para servidor", "Fabric Manager", "NVIDIA Container Toolkit", "branch LTSB"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual driver NVIDIA usar em um servidor de IA em produção?"
    a: "Prefira uma branch de produção ou de suporte longo (LTSB) do driver de data center. A NVIDIA mantém branches de produção por até 1 ano e LTSBs por 3 anos; hoje a R580 (até junho de 2028) e a R620 (até setembro de 2029) são LTSB, e a R595 é de produção até março de 2027."
  - q: "Preciso instalar o CUDA Toolkit no servidor para rodar modelos em container?"
    a: "Normalmente não. O host precisa do driver NVIDIA e do NVIDIA Container Toolkit; o CUDA vai dentro da imagem do container. Pela compatibilidade de versão menor, aplicações CUDA 13.x rodam em drivers 580 ou superiores."
  - q: "O que é o Fabric Manager e quando ele é necessário?"
    a: "É o serviço que configura a malha NVSwitch e forma um único tecido de memória entre as GPUs. É obrigatório em servidores HGX/DGX com NVSwitch (A100, H100, H200, B200, B300). Sem ele em execução, novas cargas CUDA falham com o erro cudaErrorSystemNotReady."
  - q: "Por que ativar o nvidia-persistenced?"
    a: "Sem um processo mantendo a GPU inicializada, o driver descarrega o estado quando o último cliente fecha, e a próxima aplicação paga de 1 a 3 segundos por GPU de inicialização. O daemon mantém a GPU pronta e é o método que a NVIDIA recomenda no lugar do modo legado via nvidia-smi."
---

# Como configurar servidor de IA: driver NVIDIA, CUDA e Docker

Para configurar um servidor de IA com GPUs NVIDIA, instale um driver de data center de uma branch de produção ou de suporte longo (LTSB), use os módulos de kernel open (obrigatórios em Blackwell), ative o nvidia-persistenced e, em servidores HGX com NVSwitch, o Fabric Manager. Depois, instale o NVIDIA Container Toolkit e rode os modelos em containers, que já trazem o CUDA embutido. A escolha da branch é o que mais pesa no dia a dia: ela define por quanto tempo o servidor recebe correções e quais versões do CUDA ele roda.

Este artigo detalha uma das etapas do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Use branch de produção (suporte de até 1 ano) ou LTSB (3 anos). Hoje: R580 e R620 são LTSB; R595 é de produção.
- CUDA 13.x roda em qualquer driver 580 ou superior pela compatibilidade de versão menor; recursos novos de cada versão exigem a branch correspondente.
- Blackwell e Grace Hopper só funcionam com os módulos de kernel open; Turing, Ampere, Ada e Hopper aceitam os dois, com recomendação para o open.
- Em HGX/DGX com NVSwitch, o Fabric Manager é obrigatório; em HGX B200/B300 ele trabalha junto com o serviço NVLSM.
- O host leva driver + Container Toolkit; o CUDA e os frameworks ficam nas imagens.

## Qual branch do driver NVIDIA escolher?

A NVIDIA publica o driver de data center em três tipos de branch, cada uma com um ciclo de suporte diferente:

| Tipo de branch | Para quem | Suporte |
|---|---|---|
| New Feature Branch (NFB) | Quem precisa de um recurso novo antes de todos | Curto, sem data de fim de vida definida |
| Production Branch (PB) | Servidores em produção | Correções de bugs e segurança por até 1 ano |
| Long Term Support Branch (LTSB) | Ambientes que mudam pouco (indústria, saúde, governo) | 3 anos, com correções críticas de segurança |

As branches de produção e LTSB em vigor, segundo a tabela oficial:

| Branch | Tipo | Fim de vida | CUDA máximo sem pacote de compatibilidade |
|---|---|---|---|
| R580 | LTSB | Junho de 2028 | CUDA 13 |
| R595 | Produção | Março de 2027 | CUDA 13 |
| R620 | LTSB | Setembro de 2029 | CUDA 13 |

Na prática: um servidor novo entregue agora tende a ficar melhor em uma LTSB recente, porque evita trocar de branch a cada ano. A R580 continua uma boa opção para quem já padronizou nela e precisa só do CUDA 13.0 a 13.x com compatibilidade de versão menor.

## Como o driver se relaciona com a versão do CUDA?

Cada versão do CUDA Toolkit nasce junto com uma branch do driver:

| CUDA | Branch de referência |
|---|---|
| 13.0 | R580 |
| 13.1 | R590 |
| 13.2 | R595 |
| 13.3 | R610 |
| 13.4 | R615 |

A regra que resolve a maioria das dúvidas: aplicações CUDA 13.x existentes rodam em drivers 580 ou superiores, pela compatibilidade de versão menor. Recursos e plataformas novos do CUDA 13.4, porém, exigem driver R615 ou posterior. O driver também é compatível para trás: um programa compilado com um CUDA antigo continua funcionando em drivers mais novos.

Desde o CUDA 13.4, o driver deixou de vir empacotado com o CUDA Toolkit no Linux. Ou seja, driver e toolkit agora são instalados e atualizados separadamente, o que reforça a separação "driver no host, CUDA no container".

## Módulos de kernel open ou proprietários?

O driver Linux da NVIDIA tem duas variantes de módulo de kernel, que não podem ser instaladas ao mesmo tempo. Desde a R560, o padrão de instalação é o open:

| Arquitetura da GPU | Módulo |
|---|---|
| Blackwell (B200, B300, RTX PRO 6000) e Grace Hopper | Somente open |
| Turing, Ampere, Ada, Hopper (H100, H200, L40S) | Os dois; NVIDIA recomenda o open |
| Maxwell, Pascal, Volta | Somente proprietário |

Alguns recursos só existem no módulo open, como GPUDirect Storage, Confidential Computing e HMM. Um efeito colateral documentado: a inicialização da GPU fica mais lenta, e a mitigação sugerida pela própria NVIDIA é usar o nvidia-persistenced.

## Passo a passo para configurar o servidor de IA

### 1. Sistema operacional e driver

O guia de instalação do driver de data center cobre Ubuntu, Debian, Red Hat Enterprise Linux, Rocky Linux, AlmaLinux, SUSE e outras distribuições, por pacotes da própria distribuição ou pelo instalador genérico. Em produção, os pacotes do repositório oficial facilitam atualizar dentro da mesma branch sem trocar de versão principal por engano. Fixe a branch no gerenciador de pacotes para que um update de rotina não pule da R580 para outra branch.

### 2. Persistência da GPU

Quando nenhum processo está usando a GPU, o driver descarrega o estado dela. A próxima aplicação paga de 1 a 3 segundos por GPU de inicialização, principalmente pela limpeza da memória ECC. Em um servidor de inferência que sobe e derruba containers, isso vira latência e falhas de health check.

O nvidia-persistenced resolve o problema mantendo os arquivos de dispositivo abertos. A documentação diz que o modo de persistência legado (`nvidia-smi -pm 1`) está perto do fim de vida e será removido em favor do daemon, e recomenda que ele rode com usuário sem privilégio de root (`--user`).

### 3. Fabric Manager em servidores HGX e DGX

Em servidores com GPUs SXM interligadas por NVSwitch (HGX/DGX com A100, H100, H200, B200, B300), o Fabric Manager configura a malha NVSwitch para formar um único tecido de memória entre as GPUs e monitora os links NVLink. Se a diferença entre PCIe e SXM ainda não estiver clara, veja [GPU PCIe ou SXM no servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

Três pontos que costumam gerar chamado:

- **Versão casada com o driver.** Até a branch 595, o pacote do Fabric Manager precisa ter exatamente a mesma versão do driver. A partir da 620 o versionamento mudou; confira a tabela do guia antes de atualizar.
- **Serviço parado = GPU indisponível.** Com o Fabric Manager fora do ar, novas cargas CUDA falham com `cudaErrorSystemNotReady`, e parar o serviço apaga o estado da malha, exigindo reset das GPUs.
- **Blackwell precisa de mais um serviço.** HGX B200/B300 usam NVSwitch de quarta geração, em que o Fabric Manager cuida do roteamento do lado das GPUs e o NVLSM (NVLink Subnet Manager) programa as tabelas dos switches.

Servidores com GPUs PCIe, como RTX PRO 6000 ou L40S, não usam Fabric Manager.

### 4. NVIDIA Container Toolkit

O Container Toolkit permite que Docker, containerd, CRI-O e Podman enxerguem as GPUs. O pré-requisito no host é só o driver. Para o Docker, a configuração é:

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

Para containerd e CRI-O o comando é o mesmo, trocando o `--runtime`; no Podman, a NVIDIA recomenda CDI (Container Device Interface). Um problema conhecido: em sistemas com cgroups gerenciados pelo systemd, um `systemctl daemon-reload` pode fazer containers perderem acesso à GPU; o guia de troubleshooting traz a correção.

Com isso, motores de inferência como os comparados em [vLLM, SGLang ou TensorRT-LLM](https://blog.tyar.com.br/vllm-sglang-ou-tensorrt-llm-motor-de-inferencia/) rodam a partir das imagens oficiais, cada uma com seu CUDA, sem conflito no host. Em clusters, o mesmo papel é cumprido pelo GPU Operator, explicado em [Kubernetes com GPU para IA](https://blog.tyar.com.br/kubernetes-com-gpu-para-ia-gpu-operator-e-dra/).

### 5. Teste e monitoramento

Antes de liberar o servidor para os usuários, rode testes de estresse e de interconexão, como descrito em [teste de aceitação de servidor de IA](https://blog.tyar.com.br/teste-de-aceitacao-servidor-de-ia-burn-in-gpu/). Depois, coloque as GPUs no [monitoramento com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/) para acompanhar temperatura, erros ECC e Xid.

## Exemplo prático: dois servidores, duas configurações

| Item | Servidor de inferência com 4× RTX PRO 6000 (PCIe) | Servidor HGX B200 com 8 GPUs SXM |
|---|---|---|
| Módulo de kernel | Open (obrigatório em Blackwell) | Open (obrigatório) |
| Branch sugerida | LTSB recente | LTSB recente, validada pelo fabricante do HGX |
| Fabric Manager | Não se aplica | Obrigatório, com NVLSM |
| Persistência | nvidia-persistenced | nvidia-persistenced |
| Containers | Docker + Container Toolkit | Docker ou Kubernetes + GPU Operator |

Se a dúvida ainda é qual hardware montar antes de chegar à configuração, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) pode servir de ambiente de desenvolvimento com o mesmo stack de driver e containers do servidor.

## Erros comuns

- **Usar driver de New Feature Branch em produção.** Ela não tem compromisso de correções longas.
- **Instalar o módulo proprietário em GPU Blackwell.** A GPU não funciona; o open é obrigatório.
- **Atualizar o driver sem atualizar o Fabric Manager** em HGX com branch anterior à 620: o serviço não sobe e as GPUs ficam indisponíveis.
- **Instalar o CUDA Toolkit no host "para garantir".** Cria conflito de versões; deixe o CUDA nas imagens.
- **Esquecer a persistência.** Containers que sobem e caem pagam a inicialização da GPU toda vez.
- **Deixar a atualização automática trocar de branch.** Fixe a branch e atualize em janela planejada.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU para IA: o equipamento chega com driver da branch adequada, Fabric Manager quando aplicável, persistência, Container Toolkit e testes de aceitação já feitos. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – Driver Lifecycle](https://docs.nvidia.com/datacenter/tesla/drivers/driver-lifecycle.html)
- [NVIDIA – Supported Drivers and CUDA Toolkit Versions](https://docs.nvidia.com/datacenter/tesla/drivers/supported-drivers-and-cuda-toolkit-versions.html)
- [NVIDIA – CUDA Toolkit Release Notes](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/)
- [NVIDIA – Driver Installation Guide](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/index.html)
- [NVIDIA – Open Linux Kernel Modules (README 595.84)](https://download.nvidia.com/XFree86/Linux-x86_64/595.84/README/kernel_open.html)
- [NVIDIA Developer Blog – NVIDIA Transitions Fully Towards Open-Source GPU Kernel Modules](https://developer.nvidia.com/blog/nvidia-transitions-fully-towards-open-source-gpu-kernel-modules)
- [NVIDIA – Driver Persistence](https://docs.nvidia.com/deploy/driver-persistence/pdf/Driver_Persistence.pdf)
- [NVIDIA – Fabric Manager User Guide](https://docs.nvidia.com/datacenter/tesla/fabric-manager-user-guide/index.html)
- [NVIDIA – Installing the NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.18.1/install-guide.html)
