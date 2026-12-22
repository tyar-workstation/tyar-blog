---
title: "Refrigeração líquida para servidor de IA: quando é obrigatória"
slug: "refrigeracao-liquida-servidor-de-ia-quando-e-obrigatoria"
description: "A partir de quantos kW por rack o ar deixa de dar conta, quando a porta refrigerada resolve e quais servidores de IA já exigem refrigeração líquida."
date: "2026-12-22"
author: "Equipe Tyar"
category: "Servidores"
tags: ["refrigeração líquida", "direct-to-chip", "rear door heat exchanger", "CDU", "HGX B300", "GB300 NVL72", "kW por rack"]
focus_keyword: "refrigeração líquida servidor ia"
link_terms: ["refrigeração líquida direct-to-chip", "porta traseira refrigerada", "CDU", "rack de alta densidade"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/servidores"
faq:
  - q: "A partir de quantos kW por rack é preciso usar refrigeração líquida?"
    a: "A Vertiv indica que o ar convencional começa a chegar ao limite prático por volta de 20 kW por rack. Entre 20 e 80 kW, portas traseiras refrigeradas a água (RDHx) ainda mantêm os servidores refrigerados a ar. Acima disso, e em racks como o GB300 NVL72 (120 a 140 kW), a refrigeração líquida direta no chip é o caminho."
  - q: "Um servidor HGX B300 com 8 GPUs precisa de refrigeração líquida?"
    a: "Não necessariamente. A Supermicro oferece o HGX B300 em versão 8U refrigerada a ar, com até 15 kW por nó, e em versão 4U com refrigeração líquida direct-to-chip, que captura até 95% do calor por cold plates. A versão líquida dobra a densidade por rack, mas exige rack completo e infraestrutura de água."
  - q: "O GB300 NVL72 funciona com ar?"
    a: "Não. O GB300 NVL72 é um rack inteiro com refrigeração líquida direta, consumo de 120 kW segundo a NVIDIA e de até 140 kW segundo a ficha da Gigabyte, com CDU dentro do rack ou na fileira."
  - q: "O que a sala precisa ter para receber servidores com refrigeração líquida?"
    a: "Um circuito de água da instalação (facility water) com qualidade dentro das diretrizes de refrigeração líquida da ASHRAE, uma CDU dimensionada para a carga, tubulação até o rack, detecção de vazamentos e capacidade de ar residual para os componentes que continuam ventilados."
---

# Refrigeração líquida para servidor de IA: quando é obrigatória

A refrigeração líquida passa a ser obrigatória em dois casos: quando a plataforma escolhida só existe em versão líquida (como o rack GB300 NVL72, de 120 a 140 kW) e quando a densidade que você quer por rack passa do que o ar consegue remover, algo que começa a acontecer por volta de 20 kW por rack e se torna inviável acima de cerca de 80 kW mesmo com porta traseira refrigerada. Abaixo disso, servidores de IA com até 8 GPUs ainda funcionam a ar, desde que a sala entregue capacidade e fluxo suficientes.

Este artigo faz parte do nosso [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Ar convencional chega ao limite prático por volta de **20 kW por rack** (Vertiv); a densidade média dos racks ainda está abaixo de 8 kW.
- **Portas traseiras refrigeradas (RDHx)** estendem o ar para a faixa de **20 a 80 kW por rack**, sem trocar os servidores.
- O **HGX B300 a ar** ocupa 8U e consome até **15 kW por nó**; quatro nós somam **60 kW por rack**.
- O **HGX B300 líquido** cabe em **4U** e captura até **95% do calor** por cold plates, mas exige rack completo e serviço em campo.
- Racks **GB300 NVL72** (120 a 140 kW) só existem com refrigeração líquida direta e CDU.

## Por que o ar deixa de dar conta?

Quase toda a energia que um servidor consome vira calor. Um nó HGX B300 refrigerado a ar gera até 50.000 BTU/h em carga total, segundo a Supermicro. O ar tem pouca capacidade de carregar calor; a NVIDIA lembra que o líquido é quase mil vezes mais denso que o ar, o que explica por que ele remove a mesma carga com muito menos volume em movimento.

Na prática, o limite aparece na sala antes de aparecer no servidor. Fizemos a conta de BTU/h, toneladas de refrigeração e vazão de ar em [energia e refrigeração para servidor com GPU](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/); aqui o foco é decidir em que ponto o líquido deixa de ser opção e vira requisito.

## Quais são as faixas de densidade e a tecnologia de cada uma?

| Densidade por rack | Tecnologia de refrigeração | Exemplo de carga de IA |
|---|---|---|
| Até ~20 kW | Ar convencional, com contenção de corredor | 1 servidor HGX/DGX de 8 GPUs, ou alguns servidores com 2 a 4 GPUs PCIe |
| 20 a 80 kW | Ar + porta traseira refrigerada a água (RDHx), passiva ou ativa | 2 a 4 servidores HGX B300 a ar no mesmo rack (até 60 kW) |
| Acima de ~80 kW | Líquida direct-to-chip (cold plates + CDU) | HGX B300 em 4U líquido com alta densidade de nós |
| 120 a 140 kW | Líquida direct-to-chip, projeto de rack inteiro | GB300 NVL72 / GB200 NVL72 |

Os limites de 20 kW e de 20 a 80 kW vêm da Vertiv, fabricante de infraestrutura de data center; são referência de projeto, não regra absoluta.

### O que é uma porta traseira refrigerada (RDHx)?

É um trocador de calor ar-água instalado no lugar da porta traseira do rack. O ar quente que sai dos servidores passa pela serpentina com água gelada e volta à sala já resfriado. Na versão **passiva**, quem empurra o ar são os próprios ventiladores dos servidores; na **ativa**, a porta tem ventiladores próprios. A vantagem é manter servidores refrigerados a ar e ainda assim chegar a densidades maiores. A Vertiv observa que o mesmo circuito de água gelada pode, depois, alimentar CDUs de refrigeração direta no chip, o que faz da RDHx um passo intermediário útil.

### O que é refrigeração direct-to-chip?

Placas frias (cold plates) ficam montadas sobre GPUs e CPUs, e um líquido circula por elas levando o calor para uma **CDU** (Coolant Distribution Unit). A CDU troca calor com o circuito de água da instalação e controla vazão, pressão e temperatura do circuito secundário que vai aos servidores. Memória, discos e placas de rede seguem refrigerados a ar, por isso o servidor ainda tem alguns ventiladores.

## Quais servidores de IA já exigem refrigeração líquida?

### HGX B300: dá para escolher

A Supermicro oferece o HGX B300 em duas versões:

| Característica | SYS-822GS-NB3RT (ar) | SYS-422GS-NB3RT-ALC (líquido) |
|---|---|---|
| Altura | 8U | 4U |
| GPUs | 8 × B300 (1.100 W de TDP cada) | 8 × B300 SXM |
| Consumo / fontes | Até 15 kW por nó | 4 fontes de 6,6 kW (2+2) |
| Calor | Até 50.000 BTU/h por nó | Até 95% capturado pelas cold plates |
| Rack de referência | 4 nós = 60 kW por rack | Exige rack completo e serviço em campo |

A versão a ar é obrigatoriamente mais alta porque precisa de espaço para dissipadores e ventiladores. A versão líquida ocupa metade da altura, o que dobra quantos nós cabem fisicamente no rack, mas a Supermicro deixa claro que ela é vendida com rack completo e instalação no local. Em outras palavras: se a sala não tem água para o rack, a escolha é a versão a ar. As diferenças entre os formatos SXM e PCIe estão em [GPU PCIe ou SXM para servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

### GB300 NVL72: líquida é obrigatória

O GB300 NVL72 não é um servidor, é um rack de 48U com 18 bandejas de computação e 72 GPUs interligadas por NVLink. A NVIDIA cita densidade de 120 kW por rack; a ficha da Gigabyte fala em até 140 kW, com seis prateleiras de energia de 33 kW. A refrigeração é líquida direta, com CDU líquido-líquido no próprio rack (200 kW de capacidade) ou na fileira (1.350 kW). Não existe versão a ar. A própria NVIDIA resume: o ar tradicional "tem dificuldade nesses níveis de potência", e a empresa lembra que data centers operavam em torno de 20 kW por rack.

### Servidores com GPUs PCIe: ar continua suficiente

Servidores com 1 a 8 GPUs PCIe, como RTX PRO 6000 Server Edition ou L40S, seguem refrigerados a ar e raramente passam de 20 kW por rack quando bem distribuídos. Mostramos os formatos e quando cada um faz sentido em [servidor GPU: configurações de 1 a 8 GPUs](https://blog.tyar.com.br/servidor-gpu-configuracoes-de-1-a-8-gpus/).

## Exemplos de dimensionamento

**Caso 1: um HGX B300 em CPD corporativo.** Um nó a ar de 15 kW cabe num rack dedicado, sem refrigeração líquida, desde que o ar-condicionado tenha capacidade e redundância para mais 50.000 BTU/h e que o nobreak acompanhe a carga, tema de [como dimensionar o nobreak para servidor de IA](https://blog.tyar.com.br/nobreak-para-servidor-de-ia-como-dimensionar/).

**Caso 2: quatro HGX B300 a ar.** São 60 kW. Concentrados num rack, passam três vezes do limite prático do ar; isso pede porta traseira refrigerada (dentro da faixa de 20 a 80 kW) ou a divisão em quatro racks de 15 kW. A segunda opção ocupa mais espaço, mas dispensa água no rack.

**Caso 3: um rack GB300 NVL72.** Entre 120 e 140 kW num único rack. Não há caminho a ar: é preciso CDU, circuito de água da instalação e um data center preparado. Para a maioria das empresas, isso significa [colocar o servidor em colocation](https://blog.tyar.com.br/colocation-para-servidor-de-ia-quando-vale-a-pena/) em vez de adaptar a sala própria.

Na escala de bancada, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma ou duas GPUs resolve prototipagem e inferência sem nenhuma exigência de data center.

## O que a sala precisa ter para refrigeração líquida?

- **Circuito de água da instalação** com qualidade dentro das diretrizes de refrigeração líquida da ASHRAE, como exigem os fabricantes.
- **CDU** dimensionada para a carga, no rack ou na fileira, com redundância de bombas.
- **Tubulação e conexões** até o rack, com engates de desconexão rápida e detecção de vazamentos.
- **Ar residual**: mesmo com 95% do calor capturado pelas cold plates, os 5% restantes e os demais equipamentos ainda precisam de refrigeração a ar.
- **Equipe e contrato de serviço** para manutenção do circuito, que passa a ser tão crítico quanto o elétrico.

## Erros comuns

- **Comprar a versão líquida para ganhar espaço sem ter água no rack.** O servidor chega e não pode ser ligado.
- **Somar servidores a ar no mesmo rack sem refazer a conta térmica.** Quatro nós de 15 kW não são "um rack cheio"; são 60 kW.
- **Tratar RDHx como solução definitiva para qualquer densidade.** Ela cobre até cerca de 80 kW; racks de rack-scale estão acima disso.
- **Ignorar a temperatura de operação.** O HGX B300 líquido da Supermicro opera entre 10 °C e 35 °C de ambiente; a sala continua importando.
- **Decidir a refrigeração depois da GPU.** A escolha entre HGX a ar, HGX líquido e NVL72 deve partir do que o local comporta.

## Como escolher

1. Liste a carga de TI total em kW e quantos racks você tem disponíveis.
2. Divida para obter kW por rack. Até ~20 kW: ar. De 20 a 80 kW: ar com RDHx ou mais racks. Acima disso: líquida.
3. Verifique se a plataforma desejada existe em versão a ar.
4. Se a resposta exigir água e a sala não tiver, compare a obra com colocation.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores com GPU considerando o ambiente onde vão operar: consumo, carga térmica, formato e espaço em rack. Com mais de 25 anos de experiência e mais de 3.600 projetos, a consultoria começa no primeiro contato e ajuda a decidir entre ar, porta refrigerada ou refrigeração líquida antes da compra. Conheça as opções de [servidores](https://tyar.com.br/produtos/servidores) e de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial).

---

**Fontes:**

- [Vertiv – How rear door heat exchangers (RDHx) support high-density rack cooling](https://www.vertiv.com/en-us/insights/articles/educational-articles/how-rear-door-heat-exchangers-rdhx-support-high-density-rack-cooling/)
- [Supermicro – Datasheet NVIDIA AI Factories HGX B300](https://www.supermicro.com/datasheet/Datasheet_Supermicro_NVIDIA_AI_Factories_HGX_B300.pdf)
- [Supermicro – SYS-422GS-NB3RT-ALC (HGX B300 com refrigeração líquida)](https://www.supermicro.com/en/products/system/datasheet/sys-422gs-nb3rt-alc)
- [NVIDIA – Blackwell Platform Boosts Water Efficiency with Liquid Cooling](https://blogs.nvidia.com/blog/blackwell-platform-water-efficiency-liquid-cooling/)
- [Gigabyte – GIGAPOD NVIDIA GB300 NVL72](https://www.gigabyte.com/Enterprise/GIGAPOD-Pod-Scale/AI-DLC-POD_NVIDIA-GB300-NVL72)
- [Upsite – Data Center Trends (Uptime Institute Global Data Center Survey 2024)](https://www.upsite.com/blog/data-center-trends-rack-density-rises-while-pue-and-outage-frequency-remain-flat/)
