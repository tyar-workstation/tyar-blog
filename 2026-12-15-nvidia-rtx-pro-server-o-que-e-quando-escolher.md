---
title: "NVIDIA RTX PRO Server: o que é e quando escolher para IA"
slug: "nvidia-rtx-pro-server-o-que-e-quando-escolher"
description: "O que é o NVIDIA RTX PRO Server, configurações com 2, 4 ou 8 GPUs RTX PRO 6000, rede, energia e quando ele vale mais que um servidor HGX para IA."
date: "2026-12-15"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["NVIDIA RTX PRO Server", "RTX PRO 6000 Blackwell Server Edition", "servidor para IA generativa", "ConnectX-8 SuperNIC", "MGX", "inferência de LLM", "AI factory"]
focus_keyword: "NVIDIA RTX PRO Server"
link_terms: ["RTX PRO Server", "servidor RTX PRO com 8 GPUs", "RTX PRO AI Factory"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é um NVIDIA RTX PRO Server?"
    a: "É uma família de servidores de fabricantes parceiros da NVIDIA (como Cisco, Dell, HPE, Lenovo e Supermicro) com 2, 4 ou 8 GPUs RTX PRO 6000 Blackwell Server Edition em PCIe. A NVIDIA o posiciona como plataforma de data center para IA empresarial e industrial, inferência de LLM, simulação, análise de dados e renderização."
  - q: "Quanta memória de GPU tem um RTX PRO Server com 8 GPUs?"
    a: "Cada RTX PRO 6000 Blackwell Server Edition tem 96 GB de GDDR7 com ECC e até 1,6 TB/s de banda. Com 8 GPUs, o servidor soma 768 GB de memória de GPU e até 12,8 TB/s de banda agregada, segundo a arquitetura de referência da NVIDIA."
  - q: "RTX PRO Server ou HGX: qual escolher?"
    a: "O RTX PRO Server usa GPUs PCIe e atende bem inferência, RAG, fine-tuning moderado e cargas gráficas e de vídeo. O HGX usa GPUs SXM com NVLink e memória HBM, e é a escolha para treino distribuído de modelos grandes e inferência de modelos que precisam de muita banda entre GPUs."
  - q: "Quanto consome um servidor RTX PRO com 8 GPUs?"
    a: "Cada RTX PRO 6000 Server Edition consome até 600 W (valor configurável). Só as 8 GPUs somam até 4,8 kW, antes de CPUs, memória, rede e ventilação. Por isso o rack e a refrigeração precisam ser verificados antes da compra."
---

# NVIDIA RTX PRO Server: o que é e quando escolher para IA

O NVIDIA RTX PRO Server é uma família de servidores de fabricantes parceiros com 2, 4 ou 8 GPUs RTX PRO 6000 Blackwell Server Edition em PCIe, cada uma com 96 GB de memória. Ele foi pensado para a IA da empresa comum: inferência de LLM, RAG, agentes, análise de dados, simulação e vídeo, em servidores de 2U a 6U refrigerados a ar ou a líquido. Ele é a escolha certa quando o projeto precisa de muita memória de GPU por real investido, mas não de treino distribuído em grande escala, que continua sendo território do HGX.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- RTX PRO Server é uma categoria de servidor certificada pela NVIDIA, fabricada por Cisco, Dell, HPE, Lenovo, Supermicro e outros, com 2, 4 ou 8 GPUs RTX PRO 6000 Blackwell Server Edition.
- Na configuração de 8 GPUs são 768 GB de memória de GPU e até 12,8 TB/s de banda agregada.
- Segundo a NVIDIA, ele entrega até 6x a inferência da L40S (em FP4) e até 45x o desempenho de servidores 2U só com CPU.
- As GPUs são PCIe: sem a malha NVLink do HGX. Ótimo para inferência e cargas mistas; limitado para treino distribuído de modelos grandes.
- Só as 8 GPUs podem consumir até 4,8 kW: confira energia e refrigeração do rack antes de comprar.

## O que é exatamente um RTX PRO Server?

Não é um produto único da NVIDIA, e sim uma especificação de servidor. A NVIDIA define a plataforma (GPUs, rede, desenhos de referência MGX e certificação), e os fabricantes de servidor constroem os modelos. No anúncio de agosto de 2025, a NVIDIA citou Cisco, Dell Technologies, HPE, Lenovo e Supermicro como fabricantes principais, além de ASUS, GIGABYTE, MSI, QCT, Wiwynn e outros parceiros.

O coração do servidor é a RTX PRO 6000 Blackwell Server Edition, a versão de data center da GPU que também existe em edições para workstation. As diferenças entre as edições estão em [RTX PRO 6000 Workstation, Max-Q ou Server Edition](https://blog.tyar.com.br/rtx-pro-6000-workstation-max-q-ou-server-edition/). Os números da Server Edition, pela ficha oficial:

| Especificação | RTX PRO 6000 Blackwell Server Edition |
|---|---|
| Memória | 96 GB GDDR7 com ECC, barramento de 512 bits |
| Banda de memória | 1.597 GB/s |
| FP4 Tensor Core | 4 PFLOPS |
| FP8 Tensor Core | 2 PFLOPS |
| BF16 Tensor Core | 1 PFLOP |
| MIG | até 4 instâncias isoladas |
| Vídeo | 4 codificadores (NVENC) e 4 decodificadores (NVDEC) |
| Interface | PCIe Gen 5 |
| Consumo | até 600 W (configurável) |
| Formato | refrigerada a ar: dois slots, FHFL; refrigerada a líquido: um slot |

A NVIDIA não informa na ficha se os valores de Tensor Core são densos ou com esparsidade. Use-os para comparar gerações, não para prever tokens por segundo.

## Quais configurações existem?

A NVIDIA publica desenhos de referência MGX que os fabricantes seguem:

| Desenho | GPUs | Rede |
|---|---|---|
| MGX 2U | 2x RTX PRO 6000 | ConnectX-7 ou BlueField-3 SuperNIC + DPU BlueField-3 |
| MGX 2U | 8x RTX PRO 4500 | ConnectX-7 SuperNICs + DPU BlueField-3 |
| MGX 4U | 8x RTX PRO 6000 | ConnectX-8 SuperNICs com switch PCIe Gen 6 + DPU BlueField-3 |
| MGX 6U | 8x RTX PRO 6000 refrigeradas a líquido | ConnectX-8 SuperNICs com switch PCIe Gen 6 + DPU BlueField-3 |

O detalhe técnico mais importante está nos modelos de 8 GPUs: a placa ConnectX-8 SuperNIC traz um switch PCIe Gen 6 de 48 lanes. Segundo a NVIDIA, isso dobra a banda entre GPUs em relação a um PCIe comum e permite até 800 Gb/s de rede. É assim que a plataforma compensa a ausência de NVLink.

## Como é a configuração de referência para uma "AI factory" empresarial?

A arquitetura de referência RTX PRO AI Factory da NVIDIA descreve o nó de 8 GPUs como "2-8-5-200": dois processadores, oito GPUs e placas de rede de 200 Gb/s ou mais. Os mínimos que ela define servem de checklist para qualquer cotação:

| Componente | Requisito da arquitetura de referência |
|---|---|
| CPU | Intel Xeon (Sapphire, Emerald ou Granite Rapids) ou AMD EPYC (Genoa ou Turin); no mínimo 7 núcleos físicos por GPU, 2,0 GHz |
| Memória RAM | no mínimo 128 GB por GPU (1 TB em um nó de 8 GPUs) |
| PCIe | ao menos um link Gen 5 x16 por GPU |
| Rede leste-oeste | mínimo de 4 x 200 Gb/s; recomendado 4 x 400 Gb/s (BlueField-3 SuperNICs) |
| Rede norte-sul | 1 DPU BlueField-3 |
| Disco local | mínimo de 1 TB NVMe por soquete para inferência; 2 TB para treino |
| Segurança | TPM 2.0 e secure boot |
| Switches | Ethernet Spectrum-4 (Spectrum-X) |

A regra de 128 GB de RAM por GPU costuma ser a primeira a ser cortada em orçamentos apertados, e é um erro: carregar modelos, servir RAG e rodar pré-processamento consome memória do host. A lógica completa está em [CPU e memória RAM para servidor de IA](https://blog.tyar.com.br/cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar/).

## O que ele entrega em desempenho?

Os números publicados pela NVIDIA no lançamento são todos comparações do próprio fabricante:

| Comparação | Ganho declarado pela NVIDIA |
|---|---|
| Inferência (FP4) vs L40S | até 6x |
| Renderização vs L40S | até 4x |
| Simulação e dados sintéticos vs sistemas com L40S | até 4x |
| Llama Nemotron Super em NVFP4 (1 RTX PRO 6000) vs FP8 em H100 | até 3x em preço/desempenho |
| Servidor 2U vs servidor 2U só com CPU | até 45x em desempenho e 18x em eficiência energética |

Repare que boa parte do ganho de inferência vem do FP4, que a L40S não suporta nativamente. Se o modelo que você vai servir não tem versão em FP4 com qualidade aceitável, o ganho real será menor. Vale entender o efeito da precisão em [quantização FP8 e INT4 e a memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/) e comparar as duas placas em [L40S ou RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/).

## RTX PRO Server ou HGX: qual escolher?

A escolha depende de quanto as GPUs precisam conversar entre si. No HGX, as GPUs SXM são ligadas por NVLink e usam memória HBM; no RTX PRO Server, a comunicação passa pelo PCIe (com o switch Gen 6 da ConnectX-8 nos modelos de 8 GPUs) e a memória é GDDR7. A comparação de arquitetura está em [GPU PCIe ou SXM: HGX e NVLink](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

| Critério | RTX PRO Server | HGX (H200, B200, B300) |
|---|---|---|
| Interconexão entre GPUs | PCIe Gen 5 + switch PCIe Gen 6 | NVLink |
| Tipo de memória | GDDR7, 96 GB por GPU | HBM |
| Melhor para | inferência, RAG, agentes, fine-tuning com LoRA, vídeo, gráficos, simulação | treino distribuído, fine-tuning completo de modelos grandes, inferência de modelos enormes com alta concorrência |
| Cargas gráficas e vídeo | sim (RT Cores, NVENC/NVDEC) | não é o foco |
| Formato | 2U a 6U, refrigeração a ar ou líquida | plataformas de 8 GPUs SXM |

Na prática, para a maioria das empresas brasileiras que vão rodar um ChatGPT interno, RAG sobre documentos, copiloto de código ou visão computacional, o RTX PRO Server cobre a carga com folga. O HGX passa a fazer sentido quando o plano inclui treinar ou ajustar modelos de dezenas de bilhões de parâmetros com frequência, ou servir modelos que não cabem confortavelmente em 768 GB.

## Exemplos de dimensionamento

Pontos de partida, a validar com o modelo e a carga reais:

| Cenário | Configuração inicial |
|---|---|
| Piloto de IA generativa, um departamento, modelo de até ~70B em FP8 | 2U com 2x RTX PRO 6000 (192 GB de GPU) |
| Vários modelos em produção (LLM, embeddings, reranker, OCR) para a empresa toda | 4U com 8x RTX PRO 6000, usando MIG para isolar cargas menores |
| IA + renderização ou gêmeo digital no mesmo hardware | 4U com 8x RTX PRO 6000, aproveitando RT Cores e codificadores de vídeo |
| Cluster de inferência com vários nós | nós de 8 GPUs com 4 x 400 Gb/s por servidor e switches Ethernet Spectrum-X |

Com até 4 instâncias MIG por GPU, um servidor de 8 GPUs pode oferecer até 32 fatias isoladas para equipes ou serviços diferentes, como detalhamos em [MIG NVIDIA: como dividir a GPU entre usuários](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/). Quando a carga ainda é de um time pequeno ou de prova de conceito, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma ou duas RTX PRO 6000 pode ser o passo anterior ao servidor.

## Erros comuns

- **Comprar pela contagem de GPUs e esquecer a energia.** Oito GPUs a 600 W somam 4,8 kW só nas placas. Antes do pedido, confira o kW disponível por rack, o nobreak e a refrigeração, como mostramos em [energia e refrigeração de servidor com GPU](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/).
- **Economizar em RAM e CPU.** A arquitetura de referência pede 128 GB de RAM por GPU e 7 núcleos por GPU; abaixo disso, a GPU espera pelo host.
- **Rede de 10/25 GbE em um nó de 8 GPUs.** O mínimo da referência é 4 x 200 Gb/s para tráfego entre nós e storage.
- **Esperar desempenho de HGX em treino distribuído.** Sem NVLink, o treino que divide o modelo entre muitas GPUs escala pior.
- **Contar com FP4 sem testar.** O ganho de 6x sobre a L40S depende de rodar o modelo em FP4 com qualidade aceitável.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU para IA, com marcas homologadas e consultoria desde o primeiro contato. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues. Partimos do seu caso de uso (modelos, usuários simultâneos, dados) para definir se um RTX PRO Server de 2, 4 ou 8 GPUs resolve, ou se o projeto pede outra arquitetura, incluindo rede, storage e energia.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU para data center](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – RTX PRO Server](https://www.nvidia.com/en-us/data-center/products/rtx-pro-server/)
- [NVIDIA – RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
- [NVIDIA Newsroom – NVIDIA RTX PRO Servers With Blackwell Coming to World's Most Popular Enterprise Systems (11/08/2025)](https://nvidianews.nvidia.com/news/nvidia-rtx-pro-servers-with-blackwell-coming-to-worlds-most-popular-enterprise-systems)
- [NVIDIA – RTX PRO AI Factory Enterprise Reference Architecture: Components](https://docs.nvidia.com/enterprise-reference-architectures/rtx-pro-ai-factory/latest/components.html)
