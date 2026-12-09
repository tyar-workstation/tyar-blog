---
title: "Spark com GPU (RAPIDS): quando vale e como dimensionar"
slug: "spark-com-gpu-rapids-como-dimensionar"
description: "Spark com GPU e pandas acelerado com RAPIDS cuDF: ganhos medidos, quando compensa e como dimensionar GPU, CPU, RAM, NVMe e rede no servidor de dados."
date: "2026-12-09"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["Spark com GPU", "RAPIDS", "cuDF", "cudf.pandas", "Apache Spark", "TPC-DS", "engenharia de dados"]
focus_keyword: "spark com gpu"
link_terms: ["Spark com GPU", "RAPIDS cuDF", "pandas na GPU", "ETL acelerado por GPU"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Preciso reescrever meus jobs Spark para rodar na GPU?"
    a: "Não. O plugin RAPIDS (cuDF plugin for Apache Spark) acelera operações SQL e DataFrame sem mudança de código; basta instalar o plugin e ativar spark.rapids.sql.enabled. Operações não suportadas continuam na CPU."
  - q: "Quanto mais rápido fica o Spark com GPU?"
    a: "Depende da carga. No teste publicado pela AWS em agosto de 2026, com TPC-DS de 3 TB em 8 nós com uma RTX PRO 4500 Blackwell de 32 GB cada, o tempo caiu de cerca de 17 minutos para 4,7 minutos (até 3,7x), com custo por execução até 31% menor. A mediana por consulta foi 2,94x."
  - q: "Quais GPUs o RAPIDS suporta?"
    a: "GPUs NVIDIA com compute capability 7.0 ou superior (Volta em diante: Turing, Ampere, Ada, Hopper e Blackwell). O suporte a Pascal foi removido na versão 24.02. Roda em Linux com glibc 2.28 ou mais recente e, com uma única GPU, no Windows 11 via WSL2."
  - q: "O dataset precisa caber na memória da GPU?"
    a: "Para o pandas acelerado (cudf.pandas), o ideal é que sim: a própria NVIDIA recomenda dimensionar os dados para caber inteiros na memória da GPU para obter a aceleração máxima. A memória unificada permite ultrapassar esse limite em Linux, com perda de desempenho. No Spark, os dados são processados em partições e o excedente vai para a RAM e o disco (spill)."
---

# Spark com GPU (RAPIDS): quando vale e como dimensionar

Rodar Spark com GPU vale a pena quando os jobs são pesados em SQL, joins, agregações e leitura de Parquet sobre volumes de centenas de gigabytes a terabytes. Com o plugin RAPIDS da NVIDIA, o código não muda, e testes publicados mostram tempos de 3 a 4 vezes menores em TPC-DS. Para dimensionar, a regra básica é uma GPU por executor, CPU e RAM suficientes para alimentar a placa, NVMe local para spill e rede rápida para o shuffle.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O RAPIDS acelera Apache Spark (via plugin cuDF) e pandas (via `cudf.pandas`) sem reescrever código; o que a GPU não suporta volta para a CPU.
- Referência pública: TPC-DS de 3 TB em 8 nós com RTX PRO 4500 Blackwell (32 GB) rodou em 4,7 min contra 16,8 a 17,4 min em CPU, com custo por execução até 31% menor.
- No Spark, o plugin exige uma GPU por executor; a memória da GPU define o tamanho dos lotes e quantas tarefas rodam ao mesmo tempo.
- Requisitos: GPU NVIDIA com compute capability 7.0+ (Volta ou mais nova), Linux com glibc 2.28+, CUDA 12 ou 13.
- Ganham mais as consultas com joins grandes e agregações; arquivos pequenos e jobs curtos ganham pouco.

## O que é o RAPIDS e o que ele acelera?

O RAPIDS é o conjunto de bibliotecas de ciência de dados da NVIDIA. Duas partes interessam para engenharia e análise de dados:

| Componente | Onde atua | Como ativa | Mudança de código |
|---|---|---|---|
| cuDF plugin for Apache Spark (RAPIDS Accelerator) | Spark SQL e DataFrame em cluster | Plugin no Spark + `spark.rapids.sql.enabled=true` | Nenhuma |
| `cudf.pandas` | pandas em uma máquina | `%load_ext cudf.pandas` no Jupyter ou `python -m cudf.pandas script.py` | Nenhuma |

Nos dois casos, as operações rodam na GPU quando há suporte e caem para a CPU quando não há. Isso torna o piloto barato: o mesmo job roda com e sem o plugin, e a comparação é direta.

Esse tipo de carga costuma ser a primeira etapa de qualquer projeto de IA: preparar, limpar e juntar dados antes do treino ou da indexação. Se a sua equipe já tem servidor com GPU para IA, ele pode atender também o ETL em janelas em que as GPUs estão ociosas.

## Quanto o Spark fica mais rápido com GPU?

O teste mais recente e bem documentado é o da AWS, publicado em agosto de 2026:

| Item | Cluster GPU | Cluster CPU |
|---|---|---|
| Nós | 8 × g7.4xlarge | 8 × m9gd / m8id / m8a 4xlarge |
| Por nó | 16 vCPU, 64 GB RAM, 1 RTX PRO 4500 Blackwell (32 GB), 875 GB NVMe, 80 Gbit/s | 16 vCPU, até 15 a 17 Gbit/s |
| Carga | TPC-DS 3 TB, 103 consultas, Parquet | Mesma |
| Tempo | 281 s (4,7 min) | 1.010 a 1.043 s (16,8 a 17,4 min) |
| Custo por execução (sob demanda) | US$ 2,06 | US$ 2,93 a 3,18 |

Alguns detalhes ajudam a calibrar a expectativa:

- A GPU foi mais rápida em 102 das 103 consultas, mas a mediana por consulta foi 2,94x, não 3,7x. As maiores acelerações foram de 11,4x (q93), 9,0x (q76) e 7,9x (q50).
- Uma consulta (q16) foi 1,5x mais rápida em CPU. Nem tudo ganha.
- Atualizar só o plugin, da versão 25.08 para a 26.04, reduziu o tempo em 36% a 38%. Software importa tanto quanto hardware.
- O cluster GPU custa mais por hora (US$ 26,35 contra US$ 10,43 a 10,99), mas termina antes, por isso sai mais barato por job.

A NVIDIA também cita casos de clientes: a AT&T processou 2,8 trilhões de linhas em cinco horas, 3,3x mais rápido e com custo 60% menor, e a Receita Federal americana (IRS) relatou mais de 20x de ganho em um conjunto de mais de 3 TB, pela metade do custo. São resultados de fabricante, úteis como ordem de grandeza.

## E o pandas na GPU?

Para cientistas de dados que trabalham em uma máquina, o `cudf.pandas` tem números ainda maiores. A NVIDIA publicou:

| Teste | Hardware | Dataset | Resultado |
|---|---|---|---|
| DuckDB/H2O.ai benchmark | Grace Hopper vs. Xeon Platinum 8480C | 5 GB | até ~150x (minutos no pandas, 1 a 2 s no cuDF) |
| DuckDB modificado, com memória unificada | T4 16 GB vs. Xeon Gold 6130 | 10 GB | até 30x em joins, 5x em group-by avançado |

O limite aqui é a memória da GPU. Na T4 de 16 GB, antes da memória unificada, datasets acima de 4 GB já perdiam desempenho, porque o uso de pico da GPU durante o processamento passa do tamanho dos dados de entrada. A memória unificada (só em Linux) permite ultrapassar a VRAM, mas a própria NVIDIA recomenda dimensionar os dados para caber inteiros na GPU quando o objetivo é aceleração máxima.

Para esse perfil, uma workstation com GPU de bastante memória costuma resolver; a configuração completa está em [workstation para ciência de dados: como configurar](https://blog.tyar.com.br/workstation-para-ciencia-de-dados-como-configurar/).

## Como dimensionar um servidor ou cluster Spark com GPU?

### GPU

- **Uma GPU por executor.** O plugin só suporta mapeamento de um para um. Um servidor com 4 GPUs roda 4 executores.
- **Memória da GPU define o lote.** O guia de tuning recomenda lotes de `min(2 GiB, (memória da GPU − 1 GiB) / tarefas simultâneas na GPU / 4)`. Em uma GPU de 32 GB com 2 tarefas simultâneas, isso dá o teto de 2 GiB; em uma de 16 GB com 4 tarefas, cerca de 0,9 GiB. Mais memória permite lotes maiores, e a GPU rende mais com lotes grandes.
- **Tarefas simultâneas.** Nas versões recentes, `spark.rapids.sql.concurrentGpuTasks` é ajustado automaticamente pela memória disponível; manualmente, valores entre 2 e 4 são os indicados, com 2 trazendo o maior benefício na maioria dos casos.
- **Compatibilidade.** Compute capability 7.0 ou superior. Placas Pascal não são mais suportadas desde a versão 24.02.

### CPU e RAM

A GPU precisa de CPU para ler arquivos, descomprimir e orquestrar tarefas. O exemplo do guia oficial usa nós de 24 núcleos com 4 GPUs (6 núcleos por executor), e o teste da AWS usou 16 vCPU e 64 GB de RAM por GPU de 32 GB. Uma proporção de 6 a 16 núcleos e 64 GB ou mais de RAM por GPU é um ponto de partida razoável.

Reserve também memória fixada (pinned) para cada executor. Por padrão o plugin não aloca nenhuma, mas o guia recomenda usar o suficiente para as partições de entrada das tarefas simultâneas. Com 4 GB por executor e 4 executores, são 16 GiB do servidor só para isso.

### Disco local e rede

O guia alerta que spill em disco lento é especialmente caro. Use NVMe local para `spark.local.dir` (o nó da AWS tinha 875 GB de NVMe). A diferença entre modelos de SSD para essa função está em [SSD NVMe enterprise U.2, U.3 ou E3.S](https://blog.tyar.com.br/ssd-nvme-enterprise-u2-u3-ou-e3s/).

O shuffle entre nós também cresce em importância quando a GPU acelera o processamento: os nós GPU da AWS tinham 80 Gbit/s, contra 15 a 17 Gbit/s nos nós CPU. Em cluster on-premise, 25 GbE por servidor é o mínimo sensato e 100 GbE faz sentido com várias GPUs por nó.

O storage de origem precisa entregar leitura sequencial compatível: com dados em Parquet e partições de 256 a 512 MB (o guia recomenda arquivos da ordem de alguns gigabytes), o gargalo migra facilmente para o storage. Veja [storage para IA: como dimensionar](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).

### Exemplos de ponto de partida

| Cenário | Configuração inicial |
|---|---|
| Cientista de dados com pandas, datasets de 5 a 40 GB | Workstation com 1 GPU de 48 a 96 GB, 128 a 256 GB de RAM, NVMe |
| ETL departamental, até alguns TB por job | 1 servidor com 2 a 4 GPUs de 32 a 96 GB, 16 núcleos por GPU, 64 a 128 GB de RAM por GPU, NVMe para spill, 25/100 GbE |
| Data lake corporativo, vários TB por dia | 4 a 8 nós com GPU, NVMe local, 100 GbE e storage paralelo ou de objetos |

Para fechar a configuração com base nos seus jobs reais, a Tyar monta [workstation para IA e ciência de dados sob medida](https://workstations.tyar.com.br/) e servidores com GPU para o cluster.

## Quando o Spark com GPU não compensa?

- **Dados pequenos.** Abaixo de algumas dezenas de GB, o tempo de inicialização e de transferência domina e a CPU resolve.
- **Muitos arquivos pequenos.** A GPU rende com partições grandes; milhares de arquivos de poucos MB anulam o ganho.
- **Jobs dominados por UDFs em Python ou operações sem suporte.** Elas caem para a CPU e geram idas e vindas de dados.
- **Gargalo no storage ou na rede.** Se a leitura já satura o disco, acelerar o processamento não reduz o tempo total.

## Erros comuns

- **Comparar só o preço por hora.** O que importa é custo por job; no teste da AWS, a hora da GPU custou 2,4x mais e o job saiu mais barato.
- **Usar versão antiga do plugin.** Uma atualização sozinha cortou mais de um terço do tempo.
- **Esquecer a memória fixada e o spill.** Sem pinned memory e sem NVMe local, a GPU fica esperando dados.
- **Não medir antes.** Rode os jobs atuais com e sem o plugin e compare consulta a consulta.
- **Ignorar o TCO.** Para cargas recorrentes, compare nuvem e servidor próprio com o método de [GPU na nuvem ou servidor próprio para IA](https://blog.tyar.com.br/gpu-na-nuvem-ou-servidor-proprio-para-ia-tco/).

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU, storage e clusters para dados e IA, partindo do volume real de dados, do formato dos arquivos e dos jobs que precisam terminar dentro da janela. São mais de 25 anos de experiência e mais de 3.600 projetos, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [clusters para processamento de dados](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [AWS Big Data Blog – GPU-accelerated Apache Spark with Amazon EMR and NVIDIA RTX PRO 4500 on Amazon EC2 G7 instances](https://aws.amazon.com/blogs/big-data/gpu-accelerated-apache-spark-with-amazon-emr-and-nvidia-rtx-pro-4500-on-amazon-ec2-g7-instances-runs-up-to-3-7x-faster/)
- [NVIDIA – cuDF plugin for Apache Spark: Overview](https://docs.nvidia.com/cudf-spark/latest/overview.html)
- [NVIDIA – Spark RAPIDS Tuning Guide](https://docs.nvidia.com/spark-rapids/user-guide/26.04/tuning-guide.html)
- [NVIDIA – RAPIDS Installation Guide](https://docs.nvidia.com/datascience/install/)
- [NVIDIA – RAPIDS Platform Support](https://docs.nvidia.com/datascience/platform-support/)
- [NVIDIA Technical Blog – RAPIDS cuDF Accelerates pandas Nearly 150x with Zero Code Changes](https://developer.nvidia.com/blog/rapids-cudf-accelerates-pandas-nearly-150x-with-zero-code-changes)
- [NVIDIA Technical Blog – RAPIDS cuDF Unified Memory Accelerates pandas up to 30x on Large Datasets](https://developer.nvidia.com/blog/rapids-cudf-unified-memory-accelerates-pandas-up-to-30x-on-large-datasets/)
- [NVIDIA Blog – Saving Green: Accelerated Analytics Cuts Costs and Carbon](https://blogs.nvidia.com/blog/spark-rapids-energy-efficiency)
