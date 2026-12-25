---
title: "DAC, AOC ou transceptor óptico: cabos para rede de IA 400G/800G"
slug: "dac-aoc-ou-transceptor-optico-cabos-para-rede-de-ia"
description: "Cobre passivo (DAC), cobre ativo ou fibra com transceptor? Alcance, consumo e quando usar cada cabo na rede 400G/800G de servidores e clusters de IA."
date: "2026-12-25"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["cabo DAC", "AOC", "transceptor OSFP", "800G", "InfiniBand NDR", "fibra multimodo", "rede para IA"]
focus_keyword: "cabo DAC ou transceptor óptico"
link_terms: ["cabo DAC", "transceptor 800G", "fibra multimodo SR4", "cobre ativo LACC"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/cluster"
faq:
  - q: "Qual o alcance máximo de um cabo DAC de 400G ou 800G?"
    a: "Nos cabos NVIDIA LinkX, o DAC passivo OSFP de 400G/800G chega a 3 metros e o QSFP-DD de 400G a 2,5 metros. Acima disso é preciso cobre ativo (até 5 m) ou fibra com transceptor."
  - q: "Quando usar fibra multimodo e quando usar monomodo na rede de IA?"
    a: "Transceptores multimodo SR4 atendem até 50 metros e são mais baratos; é a escolha mais comum porque a maioria dos clusters de IA tem enlaces abaixo disso. Monomodo DR4 vai a 500 m e FR4 a 2 km, para ligar switches distantes."
  - q: "Quanto consome um transceptor óptico de 800G?"
    a: "Os transceptores twin-port de 800G OSFP da NVIDIA dissipam de 15 a 17 W cada. Um transceptor single-port de 400G fica entre 8 e 9 W. O DAC passivo praticamente não consome energia."
  - q: "Existe cabo DAC passivo para InfiniBand XDR (800G por porta)?"
    a: "Não. Com sinalização de 200G-PAM4 o cobre passivo funcionaria só abaixo de 0,7 m, então a NVIDIA oferece apenas cobre ativo (LACC ou AEC), com alcance de 2,5 a 3 metros, além de fibra monomodo."
---

# DAC, AOC ou transceptor óptico: qual cabo usar na rede de IA 400G/800G

Use cabo DAC (cobre passivo) quando o servidor de IA está a até 3 metros do switch, normalmente no mesmo rack; cobre ativo até cerca de 5 metros; e fibra com transceptor óptico para tudo que passa disso. Entre as fibras, multimodo SR4 resolve até 50 metros com menor custo, e monomodo DR4/FR4 cobre de 500 m a 2 km. A escolha muda consumo, custo e até o layout do rack, por isso deve ser feita junto com o projeto do cluster, não depois.

## Resumo rápido

- **DAC passivo:** até 3 m em OSFP 400G/800G (2,5 m em QSFP-DD), consumo quase nulo e menor latência; ideal dentro do rack.
- **Cobre ativo (LACC/AEC):** até 5 m em 400G/800G NDR; em XDR (200G-PAM4) cai para 2,5 a 3 m e passa a ser a única opção de cobre.
- **Fibra multimodo SR4:** até 50 m, mais barata que monomodo; o caso mais comum entre racks de um mesmo cluster.
- **Fibra monomodo DR4/FR4:** 500 m e 2 km, para interligar switches em salas ou andares diferentes.
- **Energia conta:** cada transceptor twin-port de 800G dissipa de 15 a 17 W; em dezenas de portas isso vira centenas de watts.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/), na parte de rede.

## Por que o cabo importa em um servidor de IA?

Em um cluster de GPU, cada GPU costuma ter sua própria placa de rede de 400 Gb/s (ou mais) para tráfego entre servidores, como explicamos em [rede para servidor de IA: NICs e banda por GPU](https://blog.tyar.com.br/rede-para-servidor-de-ia-nics-e-banda-por-gpu/). Um servidor com 8 GPUs pode ter 8 enlaces de 400G só na rede de computação, mais rede de storage e de gerenciamento. Multiplicando por vários servidores, os cabos e transceptores viram uma linha relevante do orçamento, da potência elétrica e do espaço nas bandejas.

Outro ponto: com 100G-PAM4 (NDR) e 200G-PAM4 (XDR), o sinal elétrico se degrada rápido no cobre. Quanto maior a velocidade por canal, menor o alcance do cabo de cobre. É por isso que regras que valiam em 10/25G não servem mais.

## Quais são os tipos de cabo e transceptor?

| Tipo | Como funciona | Alcance (400G/800G NDR) | Consumo | Uso típico |
|---|---|---|---|---|
| DAC (cobre passivo) | Cabo de cobre sem eletrônica de sinal | 3 m (OSFP); 2,5 m (QSFP-DD) | Muito baixo | Servidor ↔ switch no mesmo rack |
| LACC / ACC (cobre ativo linear) | Cobre com amplificador linear | 5 m | ~4 W por ponta (XDR) | Rack vizinho, switch ↔ adaptador |
| AEC (cobre ativo com DSP) | Cobre com retemporização por DSP | até 3 m (XDR) | ~27 W por ponta | Switch ↔ switch |
| Transceptor multimodo SR4 / 2xSR4 | Laser + fibra multimodo (MPO-12/APC) | 50 m | 8 W (400G) a 15 W (800G twin-port) | Entre racks da mesma sala |
| Transceptor monomodo DR4 / 2xDR4 | Fibra monomodo, 1310 nm (MPO) | 100 m ou 500 m | 17 W (800G twin-port) | Entre salas, switch ↔ switch |
| Transceptor monomodo 2xFR4 | 4 comprimentos de onda em um par de fibras (LC) | 2 km | 17 W (800G twin-port) | Interligar prédios/andares |

Valores da linha NVIDIA LinkX para InfiniBand NDR e Ethernet Spectrum-4. Outros fabricantes têm números próximos, mas sempre confira a lista de compatibilidade do switch e da placa de rede.

### E o AOC (cabo óptico ativo)?

O AOC é uma fibra com os transceptores já fundidos nas pontas. Ele foi muito usado em gerações anteriores (HDR 200G), mas a NVIDIA informa que **não oferece AOC twin-port de 800G**; nessa geração o caminho é transceptor separado + cordão de fibra. A vantagem prática é que a fibra pode ser trocada ou passada por patch panel sem descartar o transceptor.

## Quando usar cada um?

### Dentro do rack: DAC

Se o switch top-of-rack e os servidores estão no mesmo rack, o DAC é a opção mais simples: praticamente não consome energia, tem a menor latência e não exige limpeza de conectores ópticos. Os cabos também existem em versão breakout (uma porta 800G do switch dividida em duas de 400G, por exemplo). A limitação é física: 3 m somem rápido em um rack de 42U com gerenciamento de cabos, e o cabo de cobre grosso pesa e atrapalha o fluxo de ar.

### Rack vizinho: cobre ativo

Quando o switch fica no rack ao lado, o cobre ativo estende o alcance para 5 m (em NDR) mantendo consumo bem abaixo de um par de transceptores. É o meio-termo para clusters pequenos montados em dois ou três racks lado a lado.

### Entre racks da mesma sala: fibra multimodo

Segundo a NVIDIA, o 2xSR4 multimodo é a opção mais popular porque a maioria dos sistemas de IA e HPC tem enlaces abaixo de 50 m, e ele é mais barato que a óptica monomodo. O limite de 50 m já considera dois patch panels no caminho. Os cordões MPO-12/APC são vendidos de 3 m a 150 m (multimodo e monomodo, conforme o modelo).

### Entre salas ou prédios: monomodo

DR4 é tipicamente usado de 50 a 100 m, com versão de 500 m para ligar switches; FR4 chega a 2 km. São os enlaces da camada spine ou que conectam o cluster ao storage em outra sala. Para entender quando a malha precisa de InfiniBand ou Ethernet, veja [InfiniBand ou Ethernet para cluster HPC e IA](https://blog.tyar.com.br/infiniband-ou-ethernet-para-cluster-hpc-e-ia/).

## O que muda com XDR e 800G por porta?

Na geração XDR (1,6T por porta de switch, 800G por adaptador ConnectX-8), a sinalização passa a 200G-PAM4 por canal. Consequências diretas, segundo a documentação da NVIDIA:

- **Não há DAC passivo:** a distância útil ficaria abaixo de 0,7 m. Todo cobre é ativo (LACC ou AEC), com 2,5 a 3 m.
- **Não há multimodo nem AOC:** a óptica XDR é monomodo (2xDR4 de 500 m ou 2xFR4 de 2 km), com transceptores de até 33,5 W por módulo twin-port de 1,6T.
- **Só OSFP:** versões com dissipador integrado (IHS) para switches refrigerados a ar e com dissipador "riding" (RHS) para placas ConnectX-8 e switches com refrigeração líquida.

Quem projeta hoje um cluster que pode migrar para XDR deve considerar cabeamento estruturado monomodo desde o início, mesmo que use SR4 na primeira fase.

## Exemplo prático de dimensionamento

Cenário: 4 servidores com 8 GPUs cada, uma NIC de 400G por GPU, ligados a um switch NDR com portas OSFP twin-port 800G.

- **Enlaces:** 4 × 8 = 32 enlaces de 400G.
- **Lado do switch:** 16 transceptores twin-port 2xSR4 (cada um atende 2 × 400G).
- **Lado dos servidores:** 32 transceptores single-port 400G SR4.
- **Consumo das ópticas (valores máximos de catálogo):** 16 × 15 W + 32 × 8 W = 496 W, somados ao consumo dos servidores e do switch.
- **Fibra:** 32 cordões MPO-12/APC multimodo, no mesmo comprimento sempre que possível (a luz leva cerca de 4,5 ns por metro, e a NVIDIA recomenda casar comprimentos para equilibrar latência).

Se switch e servidores couberem no mesmo rack a até 3 m, o mesmo cenário pode ser atendido com DAC breakout, eliminando quase todo esse consumo. Por outro lado, 4 servidores de 8 GPUs podem ultrapassar a potência de um único rack refrigerado a ar; veja [energia e refrigeração para servidor com GPU](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/). Ou seja, o cabo depende do layout, e o layout depende da energia.

Em projetos menores, com uma ou duas máquinas para inferência ou desenvolvimento, a rede costuma ser 25/100G em cobre e o foco está na GPU. Nesse caso vale começar por uma [workstation para IA sob medida](https://workstations.tyar.com.br/) e deixar a malha de alta velocidade para quando houver cluster.

## Erros comuns

- **Comprar cabos antes de definir o layout dos racks.** O comprimento real (com subida em bandeja e folga) quase sempre é maior que a distância em linha reta.
- **Misturar fibra reta e fibra splitter no mesmo transceptor twin-port.** As duas fibras de um módulo devem ser do mesmo tipo.
- **Ignorar compatibilidade de forma.** Transceptores twin-port com dissipador "finned" são para switches; placas como ConnectX-7 usam módulos single-port OSFP ou QSFP112. Errar o modelo impede o encaixe.
- **Esquecer a potência das ópticas** no cálculo do nobreak e da refrigeração.
- **Não prever limpeza e inspeção de conectores MPO.** Conector óptico sujo gera erros de enlace, que no treinamento distribuído viram retransmissão e GPU ociosa.
- **Planejar só a primeira fase.** Se o cluster vai crescer com [Slurm ou Kubernetes](https://blog.tyar.com.br/slurm-ou-kubernetes-cluster-gpu/), reserve portas e infraestrutura de fibra para os próximos nós.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e clusters de GPU com a rede de alta velocidade já especificada: placas, switches, cabos e transceptores compatíveis entre si e com o layout do seu rack. Com mais de 25 anos de experiência e mais de 3.600 projetos, fazemos a consultoria desde o primeiro contato e damos suporte pós-venda. Conheça nossas soluções de [cluster de GPU e HPC](https://tyar.com.br/produtos/cluster) e de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial).

---

**Fontes:**

- [NVIDIA LinkX Cables and Transceivers (especificações e FAQ)](https://www.nvidia.com/en-us/networking/interconnect/)
- [NVIDIA: Transceivers and Fiber Details 100G-PAM4 (400G/800G)](https://docs.nvidia.com/networking/display/400G100GPAM4Ovpub/Transceivers+and+Fiber+Details+100G-PAM4)
- [NVIDIA: 800Gbps XDR (200G-PAM4) Transceivers, Copper Cables, and Fiber Parts List](https://docs.nvidia.com/networking/display/800G200GPAM4List)
- [NVIDIA MMA4Z00-NS 800Gb/s Twin-port OSFP 2xSR4 50m](https://docs.nvidia.com/networking/display/800GMMA4Z00NS/Overview)
- [NVIDIA MMS4X00-NM16 800Gbps OSFP DR8 500m](https://docs.nvidia.com/networking/display/MMS4X00NM16)
