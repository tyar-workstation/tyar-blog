---
title: "NVIDIA AI Enterprise: licença, preço e quando sua empresa precisa"
slug: "nvidia-ai-enterprise-licenca-preco-quando-precisa"
description: "Como funciona a licença NVIDIA AI Enterprise: cobrança por GPU, preços em dólar, GPUs que já incluem 5 anos, NIM gratuito para testes e quando vale pagar."
date: "2026-12-05"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["NVIDIA AI Enterprise", "licenciamento de GPU", "NVIDIA NIM", "H200 NVL", "vGPU for Compute", "Business Critical Support", "TCO de IA"]
focus_keyword: "NVIDIA AI Enterprise licença"
link_terms: ["NVIDIA AI Enterprise", "licença NVIDIA AI Enterprise", "licenciamento por GPU", "NIM em produção"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanto custa a licença NVIDIA AI Enterprise?"
    a: "No guia de preços da NVIDIA, a assinatura custa US$ 4.500 por GPU por ano, com suporte Business Standard incluído. O plano de 5 anos sai pelo preço de 4 (US$ 18.000 por GPU) e a licença perpétua com 5 anos de suporte custa US$ 22.500 por GPU. Na nuvem, o uso sob demanda custa US$ 1 por GPU por hora, mais a instância."
  - q: "A licença é cobrada por servidor ou por GPU?"
    a: "Por GPU. A NVIDIA exige uma licença para cada GPU instalada no servidor ou workstation que executa qualquer software do pacote. Placas com mais de uma GPU precisam de uma licença por GPU. Só em máquinas sem GPU NVIDIA a regra é uma licença por servidor."
  - q: "Quais GPUs já vêm com NVIDIA AI Enterprise incluído?"
    a: "Segundo o guia de licenciamento da NVIDIA, cada H100 PCIe ou NVL e cada H200 NVL inclui uma assinatura de cinco anos, que precisa ser ativada pelo número de série. Nos sistemas DGX Blackwell, a licença é comprada à parte."
  - q: "Preciso de NVIDIA AI Enterprise para rodar LLM on-premise?"
    a: "Não necessariamente. Servidores de inferência open source como vLLM e Ollama não exigem a licença. Ela é obrigatória para usar os microsserviços NIM em produção e para ter suporte corporativo da NVIDIA, branches com manutenção de longo prazo e vGPU for Compute."
---

# NVIDIA AI Enterprise: licença, preço e quando sua empresa precisa

A licença NVIDIA AI Enterprise é cobrada por GPU: a NVIDIA lista US$ 4.500 por GPU por ano em assinatura, ou US$ 22.500 por GPU na licença perpétua com cinco anos de suporte. Algumas GPUs, como H100 PCIe/NVL e H200 NVL, já trazem cinco anos de assinatura incluídos. Ela é necessária para usar os microsserviços NIM em produção e para ter suporte corporativo da NVIDIA; quem roda LLM com ferramentas open source, como vLLM, não precisa dela.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O licenciamento é por GPU instalada, não por servidor, usuário ou núcleo de CPU.
- Preço de lista: US$ 4.500 por GPU por ano; 5 anos pelo preço de 4 (US$ 18.000); perpétua com 5 anos de suporte por US$ 22.500. Instituições de ensino e membros do Inception pagam 25% desses valores.
- H100 PCIe/NVL e H200 NVL incluem 5 anos de assinatura; DGX Blackwell e as demais GPUs exigem compra separada.
- Desenvolvimento e testes com NIM são gratuitos para membros do NVIDIA Developer Program em até 16 GPUs; produção exige a licença.
- Antes de comprar, decida se a empresa vai usar NIM, vGPU e suporte NVIDIA ou uma pilha open source. Essa escolha muda o TCO.

## O que é o NVIDIA AI Enterprise?

É o pacote de software corporativo da NVIDIA para IA em produção. Segundo a visão geral do guia de licenciamento, ele inclui:

- **Microsserviços NIM:** contêineres prontos para servir modelos com API. Alguns NIM só funcionam com a licença; outros são livres.
- **vGPU for Compute:** virtualização da GPU em hipervisores suportados, para dividir placas entre máquinas virtuais.
- **Branches de produção e de longo prazo (LTS):** versões com API estável e correções de segurança. No suporte Business Standard, os branches de longo prazo recebem manutenção por até 3 anos a partir do lançamento.
- **Suporte corporativo NVIDIA** com prazos de resposta (SLA).
- **NVIDIA Omniverse e NVIDIA Run:ai**, segundo a mesma página.

A implantação pode ser em bare metal, em Kubernetes ou em ambiente virtualizado. Para ter suporte, a NVIDIA exige que o software rode em **sistemas NVIDIA-Certified**. Esse ponto pesa na escolha do servidor.

## Como a licença NVIDIA AI Enterprise é contada?

A regra está no guia oficial: é preciso uma licença **para cada GPU instalada** no servidor ou workstation que vai executar qualquer software do pacote. Três detalhes:

1. **Placas com mais de uma GPU** pedem uma licença por GPU da placa.
2. **Máquinas sem GPU NVIDIA** pagam uma licença por servidor ou instância, independentemente do número de CPUs.
3. **A licença fica presa ao hardware.** A assinatura é ativada pelo número de série das GPUs e só pode ser instalada no sistema certificado onde essas GPUs estão, não em outro servidor.

Na prática, um servidor com 8 GPUs precisa de 8 licenças, mesmo que só parte delas rode o software NVIDIA em determinado momento. Se você planeja dividir GPUs entre equipes com vGPU ou MIG, veja as opções em [MIG NVIDIA: como dividir uma GPU entre usuários](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/).

## Quanto custa? Tabela de preços

Valores de lista em dólar, por GPU, publicados no guia de preços da NVIDIA (venda pela rede de parceiros). A coluna EDU/Inception vale para instituições de ensino e pesquisa qualificadas e para membros dos programas Inception ou Connect.

| Modalidade | Preço de lista por GPU | EDU / Inception | Suporte |
|---|---|---|---|
| Assinatura 1 ano | US$ 4.500 | US$ 1.125 | Business Standard incluído |
| Assinatura 3 anos | US$ 13.500 | US$ 3.375 | Business Standard incluído |
| Assinatura 5 anos (paga 4) | US$ 18.000 | US$ 4.500 | Business Standard incluído |
| Perpétua | US$ 22.500 | US$ 5.625 | 5 anos de Business Standard, renovável anualmente depois |
| Nuvem (marketplace) | US$ 1 por GPU/hora + instância | — | Limitado a 3 chamados |

O suporte **Business Critical (24/7)** e um gerente técnico de conta (TAM) são opcionais, com preço sob consulta. O Inception permite comprar até 64 assinaturas anuais com desconto em 12 meses; o Connect, até 16.

Os valores não incluem impostos de importação nem câmbio. Peça a cotação em reais ao seu fornecedor.

## Quais GPUs já incluem a licença?

| Hardware | O que vem incluído |
|---|---|
| NVIDIA H100 PCIe ou NVL | Assinatura de 5 anos (exige ativação) |
| NVIDIA H200 NVL | Assinatura de 5 anos (exige ativação) |
| NVIDIA A800 40GB Active | Assinatura de 3 anos (exige ativação) |
| DGX com arquitetura Hopper | Incluída no pacote de software DGX |
| DGX com arquitetura Blackwell | Não incluída: compra separada |
| Demais GPUs (L40S, RTX PRO 6000, B200 etc.) | Não constam na lista de inclusão: compra separada |

Atenção ao prazo: a assinatura incluída começa a contar a partir da data de envio da placa ao fabricante do servidor, **mais 90 dias**, e essa data não pode ser alterada. Se o servidor demora para ser implantado, parte dos cinco anos é consumida antes do uso. Ative a licença assim que o equipamento chegar.

Isso pesa na comparação entre GPUs. Em um orçamento de 4 GPUs com assinatura de 5 anos, a licença representa US$ 72.000 de lista (4 × US$ 18.000) em placas que não a incluem. Nas H200 NVL, esse valor já está embutido. Coloque esse custo na planilha ao comparar modelos de GPU, como em [H200, B200 ou B300: qual GPU NVIDIA escolher](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/) e [NVIDIA L40S ou RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/).

## Minha empresa precisa do NVIDIA AI Enterprise?

Depende da pilha de software que a equipe vai usar.

**Você precisa da licença se:**
- vai colocar **NIM em produção**. A FAQ do NIM diz que qualquer uso além de desenvolvimento, teste, pesquisa ou avaliação é produção e exige a licença;
- vai virtualizar as GPUs com **vGPU for Compute** em VMware, Proxmox ou outro hipervisor suportado;
- precisa de **suporte da NVIDIA com SLA** para o software, exigência comum em bancos, saúde e governo;
- quer **branches de longo prazo** com correções de segurança sem trocar de versão a cada mês.

**Provavelmente não precisa se:**
- vai servir modelos com **vLLM, Ollama, TGI ou llama.cpp**, que são open source, e a equipe mantém a pilha. Comparamos as opções em [vLLM ou Ollama: qual usar para LLM na empresa](https://blog.tyar.com.br/vllm-ou-ollama-qual-usar-para-llm-na-empresa/);
- está em fase de **prototipação**. Membros do NVIDIA Developer Program podem usar NIM hospedado por conta própria para pesquisa, desenvolvimento e experimentação em até 16 GPUs, sem custo;
- usa as GPUs em **bare metal** com Kubernetes e ferramentas open source de orquestração, como descrito em [Kubernetes com GPU para IA: GPU Operator e DRA](https://blog.tyar.com.br/kubernetes-com-gpu-para-ia-gpu-operator-e-dra/).

Para testar a versão de produção, a NVIDIA oferece uma **licença de avaliação gratuita de 90 dias**, que inclui uso comercial.

## Exemplos de dimensionamento do custo de licença

Contas com preço de lista em dólar, apenas para ordem de grandeza:

| Cenário | GPUs | Licença necessária | Custo de lista estimado |
|---|---|---|---|
| Piloto de chatbot com vLLM em workstation | 1 RTX PRO 6000 | Nenhuma (pilha open source) | US$ 0 |
| Mesmo piloto usando NIM em produção | 1 RTX PRO 6000 | 3 anos de assinatura | US$ 13.500 |
| Servidor de inferência com NIM | 4 × H200 NVL | Já incluída (5 anos) | US$ 0 adicional, ativar a licença |
| Servidor com vGPU para várias equipes | 8 × L40S | 5 anos de assinatura | 8 × US$ 18.000 = US$ 144.000 |
| Laboratório universitário com NIM | 4 GPUs sem licença incluída | 5 anos, preço EDU | 4 × US$ 4.500 = US$ 18.000 |

O último caso mostra por que vale checar a elegibilidade ao preço educacional antes de montar um [laboratório de IA em universidade ou empresa](https://blog.tyar.com.br/laboratorio-de-ia-como-montar-universidade-empresa/). Para um piloto, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 48 a 96 GB permite validar a pilha antes de licenciar um servidor inteiro.

## Erros comuns

- **Licenciar por servidor.** A conta é por GPU. Um servidor de 8 GPUs precisa de 8 licenças.
- **Esquecer de ativar a licença incluída.** O prazo das H100/H200 NVL corre desde o envio ao fabricante mais 90 dias, com ou sem ativação.
- **Assumir que todo DGX inclui a licença.** Isso vale para DGX Hopper; nos DGX Blackwell a compra é separada.
- **Levar NIM do teste para a produção sem licença.** O acesso gratuito do Developer Program cobre apenas pesquisa, desenvolvimento e testes.
- **Montar em hardware não certificado.** Sem sistema NVIDIA-Certified, o suporte do pacote não vale.
- **Comparar GPU sem o software no TCO.** A licença pode mudar qual opção sai mais barata em 5 anos. Veja o método em [GPU na nuvem ou servidor próprio para IA: TCO](https://blog.tyar.com.br/gpu-na-nuvem-ou-servidor-proprio-para-ia-tco/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations para IA, com marcas homologadas e consultoria desde o primeiro contato. Com mais de 25 anos de experiência e mais de 3.600 projetos, ajudamos a decidir entre pilha open source e NVIDIA AI Enterprise e a escolher GPUs que já incluem a licença quando isso reduz o custo total.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores para IA](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA AI Enterprise Licensing Guide – Pricing](https://docs.nvidia.com/ai-enterprise/planning-resource/licensing-guide/latest/pricing.html)
- [NVIDIA AI Enterprise Licensing Guide – Licensing](https://docs.nvidia.com/ai-enterprise/planning-resource/licensing-guide/latest/licensing.html)
- [NVIDIA AI Enterprise Licensing Guide – Overview](https://docs.nvidia.com/ai-enterprise/planning-resource/licensing-guide/latest/overview.html)
- [NVIDIA NIM – General FAQ](https://docs.api.nvidia.com/nim/docs/product)
- [NVIDIA Technical Blog – Access to NVIDIA NIM Now Available Free to Developer Program Members](https://developer.nvidia.com/blog/access-to-nvidia-nim-now-available-free-to-developer-program-members)
- [NVIDIA – Ways to Get Started With NVIDIA AI Enterprise](https://www.nvidia.com/en-gb/data-center/products/ai-enterprise/get-started/)
