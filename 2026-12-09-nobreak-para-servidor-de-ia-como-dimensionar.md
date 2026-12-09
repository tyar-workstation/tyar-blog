---
title: "Nobreak para servidor de IA: como dimensionar kVA e autonomia"
slug: "nobreak-para-servidor-de-ia-como-dimensionar"
description: "Como dimensionar o nobreak de um servidor de IA com GPU: kW x kVA, folga de 20%, picos de carga, tomadas C19, redundância de fontes e autonomia."
date: "2026-12-09"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["nobreak para servidor de IA", "UPS", "kVA", "fator de potência", "C19/C20", "DGX B200", "picos de carga de GPU"]
focus_keyword: "nobreak para servidor de IA"
link_terms: ["nobreak para servidor de IA", "dimensionar UPS", "autonomia do nobreak", "picos de carga de GPU"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual o tamanho de nobreak para um servidor NVIDIA DGX B200?"
    a: "O DGX B200 consome até 14,3 kW. Aplicando a folga usual de 20% (operar o UPS em cerca de 80% da capacidade), o nobreak precisa entregar cerca de 18 kW. Em um UPS com fator de potência 0,9, isso equivale a aproximadamente 20 kVA."
  - q: "Por que um servidor de IA estressa mais o nobreak que um servidor comum?"
    a: "Porque o treino e a inferência em GPU mudam de carga muito rápido. A Vertiv descreve oscilações de ociosidade a plena carga em milissegundos e picos de 120% a 130% da carga nominal a cada segundo. Isso gera microdescargas que aceleram o envelhecimento das baterias e pode confundir geradores."
  - q: "Quantos minutos de autonomia o nobreak de um servidor de IA precisa?"
    a: "Com gerador, o nobreak só precisa segurar a carga até o gerador assumir, com margem; em data centers de grande porte, a referência caiu de 30 minutos em 2010 para cerca de 5 minutos. Sem gerador, a autonomia deve cobrir o tempo de salvar checkpoints e desligar o servidor com segurança, medido em teste."
  - q: "Posso ligar um servidor de IA em nobreak de 127 V?"
    a: "Servidores como o DGX B200 e o DGX H100/H200 usam fontes de 200 a 240 V com cabos C19/C20 de 20 A. O nobreak e as PDUs precisam ter saída nessa faixa e tomadas compatíveis; equipamentos de 127 V com tomadas comuns não atendem."
---

# Nobreak para servidor de IA: como dimensionar kVA e autonomia

Para dimensionar o nobreak de um servidor de IA, parta do consumo máximo do sistema na ficha técnica (não da média), acrescente cerca de 20% de folga e converta para kVA pelo fator de potência do UPS. Um NVIDIA DGX B200, de até 14,3 kW, pede um nobreak de cerca de 18 kW, ou perto de 20 kVA em um UPS com fator de potência 0,9. Depois, defina a autonomia pelo que acontece quando a energia cai: entrada do gerador ou desligamento seguro dos jobs.

Este artigo detalha um dos pontos do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Dimensione pelo consumo **máximo** do servidor: 10,2 kW no DGX H100/H200 e 14,3 kW no DGX B200, segundo a NVIDIA.
- Opere o UPS em torno de **80% da capacidade**; a conta de kVA depende do fator de potência (0,9 na maioria dos UPS comerciais, 1,0 nos mais recentes).
- Cargas de GPU oscilam em milissegundos e podem passar de 100% da carga nominal; isso afeta baterias e geradores.
- Servidores de 8 GPUs usam fontes de **200 a 240 V com cabos C19/C20**: nobreak e PDUs precisam ser compatíveis.
- Autonomia: com gerador, minutos bastam; sem gerador, o tempo para salvar checkpoints e desligar com segurança.

## Por que o nobreak de um servidor de IA é diferente?

Por dois motivos: a potência e o comportamento da carga.

Um único servidor de 8 GPUs consome tanto quanto um rack inteiro de servidores convencionais, como mostramos em [energia e refrigeração para servidor com GPU](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/). Isso já tira o projeto da faixa dos nobreaks de escritório.

O segundo motivo é menos conhecido. Em treino e inferência, as GPUs alternam fases de cálculo e de comunicação, e o consumo acompanha. Um white paper da Vertiv sobre UPS para cargas de IA descreve degraus de potência que vão "da ociosidade à plena carga em milissegundos", com variações de ociosidade para 80% a 100% a cada minuto e de 80%-100% para 120%-130% da carga nominal a cada segundo. A Schneider Electric fala em oscilações de 30% a até 150% em rajadas curtas e trata carga acima de 100% como comportamento normal nesse tipo de instalação.

Três consequências práticas:

1. **Baterias:** segundo a Vertiv, transições rápidas podem ser absorvidas em parte pelas baterias, com microdescargas frequentes que aceleram o envelhecimento.
2. **Sobrecarga:** picos acima do nominal geram estresse térmico na eletrônica de potência do UPS.
3. **Gerador:** geradores têm limite de rampa (kW por segundo). Se a variação passa desse limite, o gerador pode interpretar o transitório como falha. A Schneider cita como referência para proteção limites de 1% por segundo em turbinas a gás e 10% por segundo em geradores a diesel.

Por isso, em servidor de IA, o nobreak recomendado é do tipo online de dupla conversão, com capacidade de sobrecarga e de absorção de degraus de carga declarada pelo fabricante, e não um modelo line-interactive de uso geral.

## Como calcular a potência do nobreak?

### 1. Pegue o consumo máximo na ficha técnica

| Servidor | Consumo máximo | Fontes | Redundância | Alimentação |
|---|---|---|---|---|
| NVIDIA DGX H100/H200 | 10,2 kW | 6 × 3,3 kW | 4+2 | 200-240 V, cabos C19/C20 |
| NVIDIA DGX B200 | 14,3 kW | 6 × 3,3 kW | 5+1 | 200-240 V, cabos C19/C20 |
| Servidor com 4 RTX PRO 6000 Server Edition | até 2,4 kW só nas GPUs (600 W cada) + CPU, memória e discos | conforme o chassi | conforme o chassi | conforme o chassi |

Não use a soma das fontes como consumo: seis fontes de 3,3 kW somam 19,8 kW, mas o DGX H100 consome no máximo 10,2 kW. A redundância de fontes entra na distribuição elétrica, não na potência do UPS.

### 2. Aplique a folga de 20%

A recomendação usual de projeto é operar o UPS em torno de 80% da capacidade nominal. Abaixo de 40%, a operação fica ineficiente. A conta é:

**Potência do UPS (kW) = consumo máximo ÷ 0,8**

### 3. Converta para kVA pelo fator de potência

kVA é potência aparente; kW é a potência real que alimenta a TI. **kW = kVA × fator de potência.** UPS antigos eram especificados com FP 0,8 (100 kVA entregavam 80 kW); a maioria dos UPS comerciais atuais usa 0,9, e alguns já chegam a 1,0, com 25% mais capacidade útil que um 0,8 de mesmo kVA. As baterias, por sua vez, são dimensionadas em kW, então confira os dois valores na ficha.

**kVA do UPS = kW do UPS ÷ fator de potência de saída**

### Exemplos de dimensionamento

| Cenário | Consumo máximo | UPS com 20% de folga | Em UPS FP 0,9 | Em UPS FP 1,0 |
|---|---|---|---|---|
| Servidor de inferência com 4 RTX PRO 6000 (hipótese: 3,5 kW totais na ficha do chassi) | 3,5 kW | 4,4 kW | ~4,9 kVA | ~4,4 kVA |
| 1 × DGX H100/H200 | 10,2 kW | 12,75 kW | ~14,2 kVA | ~12,75 kVA |
| 1 × DGX B200 | 14,3 kW | ~17,9 kW | ~19,9 kVA | ~17,9 kVA |
| Rack com 2 × DGX H100 | 20,4 kW | 25,5 kW | ~28,3 kVA | 25,5 kVA |

No primeiro caso, confirme o consumo total na ficha do fabricante do servidor antes de fechar o nobreak; o valor de 3,5 kW é só ilustrativo. Para servidores e workstations de 1 a 4 GPUs, a configuração da máquina e da energia pode ser fechada junto, e uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPUs Max-Q de 300 W costuma caber em nobreaks de rack de menor porte.

Além da potência, verifique o **balanceamento de fases** em UPS trifásico. Se uma fase chega a 100% antes das outras, a capacidade restante fica presa: num exemplo da TechTarget, fases a 95%, 60% e 25% em um UPS de 100 kVA deixaram 40 kVA sem uso.

## Tomadas, tensão e redundância de fontes

Os DGX H100/H200 e B200 usam fontes de 3.300 W em 200-240 V e 16 A, com cabos de travamento C19/C20 de 250 V e 20 A. Na prática:

- O nobreak (ou as PDUs depois dele) precisa ter **saída em 200-240 V e tomadas C19**.
- A redundância das fontes só funciona se elas estiverem em **circuitos diferentes**. O DGX só liga com pelo menos três fontes ativas; no B200, com apenas duas fontes, o sistema desliga.
- No projeto de referência do DGX SuperPOD, a NVIDIA exige ao menos três fontes de rPDU por rack em caminhos independentes, cada uma dimensionada para 50% do pico, todas apoiadas por UPS e gerador. O esquema 2N tradicional (dois UPS espelhados) é classificado como "não aceitável" para racks de DGX H100. A preferência para alta densidade é 415 V, 32 A, trifásico.

Para quem tem um ou dois servidores, isso se traduz em ligar as fontes de forma distribuída entre circuitos e, se possível, entre dois UPS, sem nunca concentrar todas no mesmo ramal.

## Quanto tempo de autonomia o nobreak precisa?

Depende do que vem depois do nobreak.

**Com gerador**, o UPS só precisa segurar a carga até o gerador assumir, com margem. Normas como TIA-942, BICSI 002 e o padrão Tier do Uptime Institute definem essa função, não um tempo fixo. Em data centers hyperscale e colocation, a referência caiu de 30 minutos em 2010 para cerca de 5 minutos, desde que o tempo de transferência seja conhecido e o gerador tenha redundância N+1 ou melhor. Confirme também se o gerador suporta as rampas de carga das GPUs.

**Sem gerador**, a autonomia precisa cobrir o desligamento ordenado: salvar o checkpoint do treino, drenar as requisições de inferência e desligar o servidor. Esse tempo deve ser medido, não estimado. Durante o [teste de aceitação com burn-in das GPUs](https://blog.tyar.com.br/teste-de-aceitacao-servidor-de-ia-burn-in-gpu/), vale cronometrar quanto o sistema leva para chegar a um estado seguro em carga máxima.

A energia de bateria necessária, antes de perdas e envelhecimento, é:

**kWh = kW de carga × minutos ÷ 60**

Exemplo: 10 minutos de um DGX B200 a 14,3 kW exigem cerca de 2,4 kWh úteis. Acrescente as perdas do inversor e a degradação prevista das baterias ao longo da vida útil, conforme os dados do fabricante do UPS.

Se a sala da empresa não comporta UPS, gerador e refrigeração nessa escala, uma alternativa é levar o servidor para um data center, tema de [colocation para servidor de IA](https://blog.tyar.com.br/colocation-para-servidor-de-ia-quando-vale-a-pena/).

## Erros comuns

- **Dimensionar pela média de consumo.** Cargas de GPU chegam ao máximo e passam dele em picos curtos; o UPS precisa aguentar o teto.
- **Confundir kVA com kW.** Um nobreak de 20 kVA com FP 0,8 entrega só 16 kW.
- **Somar a potência das fontes.** Fontes redundantes não aumentam o consumo; aumentam o número de circuitos.
- **Ligar todas as fontes no mesmo circuito.** Uma falha de disjuntor derruba o servidor que tinha redundância no papel.
- **Ignorar as tomadas C19 e a tensão.** O servidor chega e não há onde ligá-lo.
- **Não monitorar a energia.** Medir o consumo real das GPUs, como mostramos em [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/), ajuda a calibrar a folga do UPS e a detectar picos.
- **Esquecer a bateria.** Microdescargas frequentes encurtam sua vida; inclua a troca no TCO.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU para IA considerando o ambiente onde eles vão operar: consumo máximo, tensão, tomadas, redundância de fontes e espaço em rack. São mais de 25 anos de experiência e mais de 3.600 projetos, com marcas homologadas e consultoria desde o primeiro contato.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – Introduction to NVIDIA DGX B200 Systems](https://docs.nvidia.com/dgx/dgxb200-user-guide/introduction-to-dgxb200.html)
- [NVIDIA – Introduction to NVIDIA DGX H100/H200 Systems](https://docs.nvidia.com/dgx/dgxh100-user-guide/introduction-to-dgxh100.html)
- [NVIDIA DGX SuperPOD – Electrical Specifications](https://docs.nvidia.com/dgx-superpod/design-guides/dgx-superpod-data-center-design-h100/latest/electrical.html)
- [Vertiv – Advanced UPS controls for AI workloads (white paper)](https://www.vertiv.com/4aebc7/globalassets/content---assets-2025/documents/advanced-ups-controls-for-ai-workloads-wp-en-gl-sl-80384-web.pdf)
- [Schneider Electric – The new power dynamic: AI data centers begin at the UPS](https://blog.se.com/datacenter/2026/07/03/power-dynamic-ai-data-centers-begin-ups/)
- [Fuji Electric – The Importance of Power Factor in Data Center UPS Selection](https://americas.fujielectric.com/the-importance-of-power-factor-in-data-center-ups-selection/)
- [TechTarget – How do I size a UPS unit?](https://www.techtarget.com/it-infrastructure/feature/How-do-I-size-a-UPS-unit)
- [Jason Agee – Right-Sizing UPS Runtime for the Modern Data Center](https://jasonagee.substack.com/p/right-sizing-ups-runtime-for-the)
- [NVIDIA RTX PRO 6000 Blackwell Series](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000-family/)
