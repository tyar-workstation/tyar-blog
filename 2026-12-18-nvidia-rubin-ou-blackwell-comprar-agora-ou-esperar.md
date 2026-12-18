---
title: "NVIDIA Rubin ou Blackwell: comprar agora ou esperar?"
slug: "nvidia-rubin-ou-blackwell-comprar-agora-ou-esperar"
description: "Vera Rubin já está sendo entregue. Veja specs oficiais da Rubin x Blackwell, quem recebe primeiro e quando vale comprar HGX B300 agora ou esperar."
date: "2026-12-18"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["NVIDIA Rubin", "Vera Rubin NVL72", "HGX Rubin NVL8", "Blackwell Ultra", "HBM4", "Rubin CPX", "roadmap NVIDIA"]
focus_keyword: "nvidia rubin ou blackwell"
link_terms: ["NVIDIA Rubin", "Vera Rubin", "HGX Rubin NVL8", "esperar a próxima geração de GPU"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "A NVIDIA Rubin já está disponível?"
    a: "Sim, mas primeiro para grandes clientes. A NVIDIA informou o início das entregas de produção da Vera Rubin em agosto de 2026, e nuvens como CoreWeave, Google Cloud e OCI anunciaram instâncias entre setembro e outubro. A própria NVIDIA espera oferta limitada pelo menos até o fim do seu ano fiscal de 2028."
  - q: "Qual a diferença entre Rubin e Blackwell Ultra (B300)?"
    a: "Pelos dados oficiais da NVIDIA, cada GPU Rubin tem 288 GB de HBM4 a 22 TB/s e 50 PFLOPS de NVFP4 para inferência, contra cerca de 8 TB/s de banda de memória na geração Blackwell. O NVLink dobra de 1,8 para 3,6 TB/s por GPU. Na plataforma de 8 GPUs, a memória total é parecida: 2 TB na HGX Rubin NVL8 contra 2,1 TB na HGX B300."
  - q: "Vale a pena esperar a Rubin para montar um servidor de IA na empresa?"
    a: "Na maioria dos casos corporativos, não. Quem roda inferência de modelos de até algumas centenas de bilhões de parâmetros em 1 a 8 GPUs tem hoje opções em entrega (RTX PRO 6000, H200, B200, B300). Esperar faz mais sentido para quem planeja clusters grandes de treino, tem data center com refrigeração líquida e prazo de projeto em 2027."
  - q: "O que é a Rubin CPX?"
    a: "É uma GPU da família Rubin voltada à fase de contexto (prefill) da inferência, com 128 GB de GDDR7 e até 30 PFLOPS em NVFP4. A NVIDIA a anunciou em setembro de 2025 com disponibilidade prevista para o fim de 2026, dentro de racks Vera Rubin NVL144 CPX."
---

# NVIDIA Rubin ou Blackwell: comprar agora ou esperar?

Para a maioria das empresas, a resposta é comprar Blackwell agora: a Vera Rubin começou a ser entregue em agosto de 2026, mas as primeiras unidades vão para nuvens e grandes data centers com refrigeração líquida, e a própria NVIDIA prevê oferta limitada até 2028. Esperar a Rubin só compensa em projetos de treino em larga escala, com data center preparado para alta densidade e cronograma em 2027.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Status:** Rubin anunciada em produção na CES (janeiro de 2026); entregas de produção iniciadas em agosto de 2026; CoreWeave, Google Cloud e OCI anunciaram instâncias entre setembro e outubro.
- **Salto técnico:** 288 GB de HBM4 a 22 TB/s por GPU, 50 PFLOPS de NVFP4 (inferência, com esparsidade) e NVLink de 3,6 TB/s, o dobro da Blackwell.
- **Na plataforma de 8 GPUs, a memória total quase não muda:** HGX Rubin NVL8 tem 2 TB; HGX B300, 2,1 TB. O ganho está na banda e no cálculo.
- **Gargalo de oferta:** a NVIDIA espera que o fornecimento continue limitado pelo menos até o fim do seu ano fiscal de 2028.
- **Regra prática:** inferência e fine-tuning em 1 a 8 GPUs → Blackwell ou RTX PRO agora; treino de modelos grandes em vários racks com refrigeração líquida → avaliar Rubin.

## O que é a plataforma Vera Rubin?

Rubin é a geração de GPUs de data center que sucede a Blackwell. A NVIDIA chama de "Vera Rubin" a plataforma completa, que junta a GPU Rubin, a CPU Vera (88 núcleos Arm próprios, até 1,5 TB de LPDDR5X), o NVLink de sexta geração, as placas de rede ConnectX-9, as DPUs BlueField-4 e os switches Spectrum-6.

Ela chega em três formatos principais:

| Formato | O que é | Para quem |
|---|---|---|
| Vera Rubin NVL72 | Rack com 72 GPUs Rubin e 36 CPUs Vera num único domínio NVLink | Nuvens, "fábricas de IA", treino de modelos de fronteira |
| HGX Rubin NVL8 | Placa com 8 GPUs Rubin SXM ligadas por NVLink, para servidores com CPU x86 (ou Vera, na versão Vera Rubin NVL8) | Data centers corporativos e provedores que usam servidores de 8 GPUs |
| Rubin CPX | GPU com 128 GB de GDDR7 e até 30 PFLOPS NVFP4, voltada à fase de contexto (prefill) de LLMs | Inferência com contextos muito longos, em racks NVL144 CPX |

Se a diferença entre módulo SXM e placa PCIe ainda não está clara, vale ler antes [GPU PCIe ou SXM: qual formato escolher](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

## Rubin x Blackwell: o que muda nos números?

A comparação abaixo usa a plataforma de 8 GPUs, que é o formato que uma empresa compra para o próprio data center. Os valores são da página oficial NVIDIA HGX.

| Item (sistema de 8 GPUs) | HGX B200 | HGX B300 | HGX Rubin NVL8 |
|---|---|---|---|
| Memória total | 1,4 TB HBM3e | 2,1 TB HBM3e | 2 TB HBM4 |
| Banda de memória total | — | — | 130 TB/s |
| NVLink por GPU | 1,8 TB/s | 1,8 TB/s | 3,6 TB/s |
| FP4/NVFP4 com esparsidade | 144 PFLOPS | 144 PFLOPS | 400 PFLOPS |
| FP4/NVFP4 denso | 72 PFLOPS | 108 PFLOPS | 270 PFLOPS |
| FP8 denso | 36 PFLOPS | 36 PFLOPS | 130 PFLOPS |
| FP16/BF16 | 36 PFLOPS | 36 PFLOPS | 32 PFLOPS |
| FP64 | 296 TFLOPS | 10 TFLOPS | 265 TFLOPS |
| Rede (bidirecional) | 0,8 TB/s | 1,6 TB/s | 1,8 TB/s |
| Status na página da NVIDIA | Em entrega | Em entrega | Em rampa de produção |

FP8 denso de B200 e B300 calculado como metade dos 72 PFLOPS com esparsidade informados pela NVIDIA. A página não traz a banda de memória total da HGX B200 e B300; por GPU, a Blackwell Ultra fica em cerca de 8 TB/s, contra 22 TB/s da Rubin.

Quatro leituras práticas da tabela:

1. **Capacidade de memória não é o motivo para esperar.** Um sistema HGX Rubin NVL8 tem praticamente a mesma memória de uma HGX B300. Se o seu modelo cabe hoje em 2 TB, ele cabe nas duas.
2. **A banda de memória é o grande salto.** Na inferência de LLMs, a geração de tokens costuma ser limitada pela banda, e não pelo cálculo. Por isso a Rubin rende muito mais tokens por segundo por GPU. Entenda o efeito em [banda de memória da GPU para LLM: HBM ou GDDR7](https://blog.tyar.com.br/banda-de-memoria-gpu-para-llm-hbm-ou-gddr7/).
3. **FP8 e FP4 sobem muito; BF16 fica parecido.** Quem treina ou serve em BF16 verá ganho bem menor do que os números de NVFP4 sugerem.
4. **O FP64 volta.** A B300 tinha cortado a dupla precisão para 10 TFLOPS; a Rubin NVL8 volta a 265 TFLOPS, o que interessa a quem mistura simulação científica e IA.

As promessas da NVIDIA para o rack NVL72 (até 10 vezes menos custo por token e um quarto das GPUs para treinar modelos mixture-of-experts, em comparação com Blackwell) são números do fabricante em cenários específicos. Os primeiros resultados independentes saíram no MLPerf Inference v6.1, em setembro de 2026, ainda na categoria preview.

## Quem recebe a Rubin primeiro?

A sequência pública de 2026 mostra quem está na frente da fila:

| Data | Marco |
|---|---|
| 5 jan 2026 | NVIDIA anuncia a plataforma Rubin "em produção total" na CES |
| 16 mar 2026 | GTC: produtos dos parceiros previstos para o segundo semestre |
| ago 2026 | NVIDIA informa o início das entregas de produção da Vera Rubin |
| 30 set 2026 | CoreWeave anuncia disponibilidade |
| 21 out 2026 | Google Cloud anuncia instâncias A5X em Vera Rubin NVL72 |
| 27 out 2026 | NVL72 disponível comercialmente na OCI |

Ou seja: o primeiro lote foi para nuvens e grandes laboratórios, em racks NVL72. A NVIDIA também afirmou, na teleconferência de resultados de agosto, que espera a oferta como gargalo pelo menos até o fim do seu ano fiscal de 2028. Para um comprador corporativo no Brasil, isso significa prazo de entrega incerto e prioridade baixa na fila em 2027.

## O data center da empresa comporta a Rubin?

Este é o filtro que mais elimina candidatos. A NVIDIA especifica temperatura de entrada de 45 °C para a Vera Rubin NVL8 e para o rack NVL72, parâmetro de refrigeração líquida com água morna, e as bandejas do NVL72 são descritas como sem ventiladores. A NVIDIA não divulga, nas páginas consultadas, a potência por rack do NVL72.

Para comparação, a geração atual já exige muito: um DGX B300 com 8 GPUs consome cerca de 14 kW, acima do que a maioria das salas corporativas refrigeradas a ar suporta por rack. Antes de pensar em Rubin, faça a conta de [energia e refrigeração em kW por rack](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/). Sem infraestrutura de refrigeração líquida, a Rubin não é uma opção real, independentemente do preço.

## Quando comprar Blackwell agora e quando esperar a Rubin?

| Situação | Recomendação |
|---|---|
| Chatbot interno, RAG, copiloto de código, modelos de 8B a 120B | Comprar agora: RTX PRO 6000, H200 ou B200/B300 resolvem |
| Inferência de modelos de centenas de bilhões de parâmetros com muitos usuários | Comprar B300 agora se há demanda hoje; a memória total é a mesma da Rubin NVL8 |
| Sala com refrigeração a ar e limite de 10 a 20 kW por rack | Comprar agora, em GPUs PCIe ou HGX de menor densidade |
| Treino de modelos grandes em vários racks, com refrigeração líquida pronta e projeto para 2027 | Avaliar Rubin e negociar prazo com o fornecedor |
| Projeto que mistura HPC em FP64 e IA | B200 agora ou Rubin depois; evitar B300 |
| Necessidade imediata, mas sem certeza da escala | Começar com GPUs na nuvem ou workstation e decidir o servidor depois |

Um ponto pesa a favor de comprar agora: o servidor de IA começa a gerar valor no dia em que entra em produção. Uma GPU parada à espera de uma geração nova, com prazo incerto, custa meses de projeto. E a geração seguinte nunca deixa de existir: depois da Rubin, a NVIDIA já anunciou a Rubin Ultra para o segundo semestre de 2027. Para planejar o ciclo de troca com números, veja [vida útil de GPU para IA: quando trocar o servidor](https://blog.tyar.com.br/vida-util-de-gpu-para-ia-quando-trocar-servidor/).

### Exemplo de dimensionamento

Uma empresa quer servir um modelo de 70B em FP8 para 200 usuários internos. O modelo ocupa cerca de 84 GB com overhead (70 × 1 byte × 1,2). Cabe numa única H200 (141 GB) ou numa RTX PRO 6000 Blackwell (96 GB), com espaço para cache KV; com duas a quatro GPUs há folga para concorrência. Nesse cenário, a Rubin traria mais tokens por segundo, mas o problema já tem solução em entrega, em servidor refrigerado a ar. Para essa faixa, compare também [H200, B200 ou B300](https://blog.tyar.com.br/h200-b200-ou-b300-qual-gpu-nvidia-escolher/).

Na fase de prova de conceito, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU Blackwell PCIe permite validar modelo, quantização e número de usuários antes de comprar o servidor de produção.

## Erros comuns

1. **Esperar a Rubin por causa da memória.** Na plataforma de 8 GPUs, a capacidade total é praticamente a mesma da HGX B300.
2. **Comparar só NVFP4.** Se o seu software roda em BF16, o ganho real é muito menor que os 400 PFLOPS anunciados.
3. **Ignorar a refrigeração.** Rubin foi projetada para refrigeração líquida; sem ela, o projeto não sai do papel.
4. **Contar com prazo de entrega de lançamento.** Com oferta limitada até 2028, segundo a NVIDIA, clientes corporativos menores tendem a receber depois.
5. **Tomar números de marketing como benchmark.** "Até 10 vezes" vale para cenários específicos; valide com o seu modelo e o seu motor de inferência.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores de IA com GPUs NVIDIA, com marcas homologadas e consultoria desde o primeiro contato. Com mais de 25 anos de experiência e mais de 3.600 projetos, fazemos com você a conta de memória, energia e refrigeração para decidir entre comprar Blackwell agora ou planejar a migração para Rubin. Conheça as soluções de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [cluster de GPU](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [NVIDIA: Rubin platform, seis novos chips (CES 2026)](https://nvidianews.nvidia.com/news/rubin-platform-ai-supercomputer)
- [NVIDIA: Vera Rubin Opens Agentic AI Frontier (GTC 2026)](https://nvidianews.nvidia.com/news/nvidia-vera-rubin-platform)
- [NVIDIA: Vera Rubin Ramps Into Full Production](https://nvidianews.nvidia.com/news/vera-rubin-full-production-agentic-ai-factory)
- [NVIDIA HGX Platform: especificações HGX Rubin NVL8, B300 e B200](https://www.nvidia.com/en-us/data-center/hgx/)
- [NVIDIA: Rubin CPX para inferência com contexto longo](https://nvidianews.nvidia.com/news/nvidia-unveils-rubin-cpx-a-new-class-of-gpu-designed-for-massive-context-inference)
- [gpuwerk: Vera Rubin para compradores (cronograma e oferta)](https://gpuwerk.com/blog/nvidia-vera-rubin-for-buyers/)
- [Inside Deep Tech: guia da Vera Rubin NVL72](https://www.insidedeeptech.com/nvidia-vera-rubin-nvl72-full-guide/)
- [Glenn K. Lockwood: NVIDIA Rubin](https://glennklockwood.com/garden/processors/r200)
- [Wikipedia: Rubin (microarchitecture)](https://en.wikipedia.org/wiki/Rubin_(microarchitecture))
