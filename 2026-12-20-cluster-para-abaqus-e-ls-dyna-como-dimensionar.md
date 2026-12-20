---
title: "Cluster para Abaqus e LS-DYNA: como dimensionar"
slug: "cluster-para-abaqus-e-ls-dyna-como-dimensionar"
description: "Como dimensionar um cluster para Abaqus e LS-DYNA: núcleos x tokens, RAM por núcleo, scratch NVMe, GPU FP64, InfiniBand e erros comuns em simulação FEA."
date: "2026-12-20"
author: "Equipe Tyar"
category: "Cluster"
tags: ["Abaqus", "LS-DYNA", "cluster HPC", "simulação FEA", "tokens Abaqus", "MPP", "InfiniBand"]
focus_keyword: "cluster para Abaqus e LS-DYNA"
link_terms: ["cluster para Abaqus", "LS-DYNA MPP", "tokens Abaqus", "simulação estrutural em cluster"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/cluster"
faq:
  - q: "Quantos tokens o Abaqus consome por número de núcleos?"
    a: "Pela fórmula int(5 × N^0,422): 1 núcleo usa 5 tokens, 8 núcleos usam 12, 16 usam 16, 32 usam 21, 64 usam 28 e 128 usam 38. O custo por núcleo cai à medida que o job cresce."
  - q: "Abaqus/Standard e Abaqus/Explicit precisam do mesmo hardware?"
    a: "Não. O Standard (implícito) consome muito mais memória e grava scratch em disco, então pede bastante RAM e NVMe rápido. O Explicit não grava scratch em disco e se beneficia mais de banda de memória (canais) e cache L3."
  - q: "GPU acelera o Abaqus e o LS-DYNA?"
    a: "No Abaqus/Standard, a GPU acelera o solver direto esparso, o eigensolver AMS e a resposta em frequência modal, em modelos grandes e com GPU de dupla precisão (FP64). Em análises explícitas, o ganho vem principalmente de mais núcleos de CPU."
  - q: "Preciso de InfiniBand em um cluster para LS-DYNA?"
    a: "Para jobs MPP distribuídos em vários nós, uma rede de baixa latência com RDMA é o padrão. Um estudo da HPE mostrou que InfiniBand FDR já tinha banda suficiente para o modelo Car2Car até 1.024 núcleos."
---

# Cluster para Abaqus e LS-DYNA: como dimensionar

Um cluster para Abaqus e LS-DYNA se dimensiona a partir de três números: quantos núcleos a licença permite usar em paralelo, quanta memória o maior modelo exige e quão rápido o solver lê e grava dados temporários (scratch). Na prática, isso leva a nós com CPUs de alto clock e muitos canais de memória, SMT desligado, NVMe local para scratch, rede de baixa latência (InfiniBand ou RoCE) e, no Abaqus/Standard, GPU com bom desempenho em dupla precisão.

## Resumo rápido

- No Abaqus, o número de tokens cresce mais devagar que o de núcleos: 16 núcleos usam 16 tokens; 64 núcleos usam 28. Escalar o job costuma compensar.
- Abaqus/Standard (implícito) pede muita RAM e scratch NVMe rápido; Abaqus/Explicit e LS-DYNA pedem núcleos, banda de memória e cache.
- Por padrão, o Abaqus reserva 80% da memória física detectada em cada nó.
- GPU ajuda o Abaqus/Standard em modelos grandes, mas exige FP64. GPUs AMD não são suportadas.
- Paralelismo tem limite: escalar um modelo pequeno para muitos núcleos desperdiça licença e hardware.

Este artigo complementa o nosso guia de [cluster HPC para CFD com Ansys Fluent](https://blog.tyar.com.br/cluster-hpc-para-cfd-como-dimensionar-ansys-fluent/). A lógica de nós, rede e scheduler é parecida, mas o comportamento de memória da análise estrutural é outro.

## Como funciona o paralelismo no Abaqus e no LS-DYNA?

**Abaqus/Standard** roda em paralelo em máquinas de memória compartilhada e em clusters nas operações de elemento, no solver direto esparso e no solver iterativo. Em um único nó ele usa threads; em vários nós usa MPI; em nós com vários núcleos combina os dois (MPI híbrido com threads), controlado pelos parâmetros `cpus` e `threads_per_mpi_process`. A documentação do Abaqus 2025 recomenda que o número de threads por processo MPI seja divisor do número de núcleos de cada nó.

Nem todo procedimento escala em cluster. Segundo a mesma documentação, não têm suporte a MPI: Quasi-Newton, response spectrum, random response, dinâmica linear baseada em modos, extração de autovalores complexos e malha adaptativa. A dinâmica em regime permanente baseada em modos também roda só com threads, dentro de um nó. Se esses procedimentos são o seu dia a dia, um nó "gordo" vale mais que muitos nós pequenos.

**LS-DYNA** tem duas versões principais: SMP (memória compartilhada, um único nó) e MPP (MPI, distribuída em vários nós). Para clusters, a versão MPP é a escolha. A equipe do laboratório TRACC, da Argonne, registra que as versões híbridas foram "consideravelmente mais lentas" que o MPP puro nos testes dela. Vale testar com o seu modelo antes de fixar o modo.

## Quantos núcleos comprar? Primeiro, olhe a licença

No Abaqus, o consumo de tokens por job segue a fórmula int(5 × N^0,422), em que N é o número de núcleos:

| Núcleos no job | Tokens Abaqus | Tokens por núcleo |
|---|---|---|
| 1 | 5 | 5,0 |
| 8 | 12 | 1,5 |
| 16 | 16 | 1,0 |
| 32 | 21 | 0,66 |
| 64 | 28 | 0,44 |
| 128 | 38 | 0,30 |

A consequência para o hardware: com 28 tokens, uma equipe pode rodar um job de 64 núcleos ou dois jobs de 16 núcleos (32 tokens, que não cabem). Por isso, o tamanho do nó e o número de nós devem ser escolhidos junto com o pool de tokens, não depois. O Abaqus/CAE consome um token separado (ou seat interativo) por usuário ativo.

No LS-DYNA, a licença costuma ser contada por processo (núcleo) em execução. Confirme o modelo do seu contrato com o fornecedor antes de definir quantos núcleos colocar no cluster.

O segundo limite é a escalabilidade do próprio modelo. No exemplo documentado pela Argonne, um job de LS-DYNA com cerca de 120 mil elementos teve aceleração real de 2,79 vezes em 8 núcleos (ideal seria 8), e pedir mais de 16 núcleos não trazia benefício. Modelos de crash completos, com milhões de elementos, escalam muito mais: o estudo da HPE com o modelo Car2Car (2,4 milhões de elementos) foi até 1.024 núcleos.

## Quanta memória cada nó precisa?

Aqui Standard e Explicit se separam.

- **Abaqus/Standard (implícito):** a memória é o recurso crítico. O arquivo `.dat` do data check traz a estimativa "MINIMUM MEMORY REQUIRED" e "MEMORY TO MINIMIZE I/O". Dimensione a RAM pelo segundo valor do seu maior modelo, para evitar que o solver mande dados para disco. Por padrão, o Abaqus usa 80% da memória física detectada.
- **Abaqus/Explicit e LS-DYNA:** consomem bem menos memória por núcleo, mas são sensíveis à banda. A GoEngineer observa que mais canais de memória trazem ganho significativo ao solver explícito, mas não ao implícito. No estudo da HPE, aumentar 10% a frequência da memória rendeu cerca de 2% no LS-DYNA MPP, e canais de memória vazios custaram até 17% de desempenho.

Como referência, os nós de exemplo que a GoEngineer descreve (sem caráter de recomendação de compra) têm 512 GB para 32 núcleos no Standard (16 GB por núcleo) e 768 GB para 64 núcleos no Explicit (12 GB por núcleo). Regra prática: preencha todos os canais de memória da plataforma, sempre com módulos idênticos. Isso pesa na escolha entre [Xeon 6 e AMD EPYC](https://blog.tyar.com.br/xeon-6-ou-amd-epyc-qual-processador-para-servidor/), que têm número de canais e cache diferentes.

## Scratch, storage e rede

O Abaqus/Standard grava dados temporários durante a solução, e a documentação é direta: garantir alta velocidade de I/O nos discos de scratch é essencial para o desempenho. Use NVMe local em cada nó de cálculo para scratch (a GoEngineer recomenda no mínimo 1 TB no disco principal). O Abaqus/Explicit não grava scratch em disco.

Para resultados (`.odb`, `d3plot`) e arquivos de entrada, um storage compartilhado basta, mas NFS pode virar gargalo com muitos nós gravando ao mesmo tempo. O estudo da HPE mediu NFS lento e Lustre com desempenho equivalente ao armazenamento local. Comparamos as opções em [Lustre ou BeeGFS: qual sistema de arquivos paralelo](https://blog.tyar.com.br/lustre-ou-beegfs-sistema-de-arquivos-paralelo/).

Na rede, jobs MPI distribuídos trocam mensagens pequenas a cada passo de tempo, e a latência pesa mais que a banda bruta. O mesmo estudo concluiu que InfiniBand FDR já tinha banda suficiente para o Car2Car até 1.024 núcleos, e que o EDR, com até 90% mais banda, não trouxe ganho proporcional. Para entender quando Ethernet com RoCE resolve, veja [InfiniBand ou Ethernet para cluster HPC e IA](https://blog.tyar.com.br/infiniband-ou-ethernet-para-cluster-hpc-e-ia/).

## E a GPU?

No Abaqus/Standard, a GPU acelera o solver direto esparso, o eigensolver AMS e a resposta em frequência modal. Na dinâmica em regime permanente com solução direta em cluster, a documentação recomenda uma GPU por domínio MPI, porque mais GPUs por domínio podem não escalar bem. A GoEngineer acrescenta três ressalvas: o modelo precisa ser grande, a GPU precisa ter bom desempenho em dupla precisão (FP64, como H100) e GPUs AMD não são suportadas. GPUs com foco em IA e gráficos, de FP64 baixo, entregam pouco nesse cenário. Em análises explícitas, o investimento rende mais em núcleos de CPU.

## Exemplos de dimensionamento

| Perfil | Configuração de partida | Observação |
|---|---|---|
| Escritório de engenharia, Abaqus/Standard, 1 a 3 analistas | 1 a 2 nós com 32 núcleos de alto clock, 512 GB de RAM, NVMe local para scratch, GPU FP64 opcional | Tokens limitam mais que o hardware; um nó grande atende procedimentos sem MPI |
| Crash e impacto com LS-DYNA MPP | 4 a 8 nós com 64 núcleos cada, todos os canais de memória preenchidos, InfiniBand, storage paralelo | Teste a decomposição do modelo antes de comprar mais nós |
| Centro de pesquisa com Standard e Explicit | Partições separadas no Slurm: nós com muita RAM e GPU para implícito, nós densos em núcleos para explícito | Fila por tipo de job evita desperdício de tokens |

As configurações são pontos de partida para orçamento, não especificação final: o correto é medir com o seu maior modelo. Para pré e pós-processamento, os analistas também precisam de estações locais; uma [workstation para simulação sob medida](https://workstations.tyar.com.br/) com GPU certificada e bastante RAM evita carregar resultados pesados pela rede.

## Erros comuns

1. **Comprar núcleos sem olhar os tokens.** Um cluster de 256 núcleos com licença para 32 deixa a maior parte do hardware parada.
2. **Deixar SMT (Hyper-Threading) ligado.** A GoEngineer recomenda desativá-lo na BIOS, porque não traz ganho ao Abaqus.
3. **Canais de memória incompletos.** Até 17% de perda no LS-DYNA MPP, segundo o estudo da HPE.
4. **Scratch em rede ou HDD.** O Standard fica limitado por I/O.
5. **GPU sem FP64.** Não acelera o solver do Abaqus como se espera.
6. **Escalar modelo pequeno para muitos núcleos.** Acima de certo ponto, o tempo não cai e a licença fica presa.
7. **Não usar scheduler.** Um gerenciador como o Slurm organiza filas por tipo de job e tokens; comparamos opções em [Slurm ou Kubernetes para cluster](https://blog.tyar.com.br/slurm-ou-kubernetes-cluster-gpu/).

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega clusters de simulação para empresas e centros de pesquisa, com marcas homologadas e consultoria desde o primeiro contato: do cálculo de núcleos por token à escolha de rede, storage e scheduler. Veja as soluções de [cluster HPC](https://tyar.com.br/produtos/cluster) e de [servidores](https://tyar.com.br/produtos/servidores) para os nós de cálculo e de login.

---

**Fontes:**

- [How Does Abaqus Token Usage Work – Missouri S&T](https://tdx.umsystem.edu/TDClient/48/Portal/KB/Article/733/How-Does-Abaqus-Token-Usage-Work)
- [Abaqus 2025 – Parallel execution in Abaqus/Standard](https://docs.software.vt.edu/abaqusv2025/English/SIMACAEEXCRefMap/simaexc-c-stdparallel.htm)
- [Abaqus 2025 – Understanding Resource Use](https://docs.software.vt.edu/abaqusv2025/English/SIMACAEEXCRefMap/simaexc-c-memory.htm)
- [The Ultimate Guide to Abaqus Computing – GoEngineer](https://goengineer.com/blog/ultimate-guide-to-abaqus-computing)
- [A Study of MPP LS-DYNA Performance on Hardware Configurations – HPE (14th International LS-DYNA Conference)](https://dynalook.com/conferences/14th-international-ls-dyna-conference/computingtechnologies/a-study-of-mpp-ls-dyna-r-performance-on-hardware-configurations)
- [LS-DYNA – Argonne TRACC Wiki](https://wiki.anl.gov/tracc/LS-DYNA)
