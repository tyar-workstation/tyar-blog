---
title: "Cluster para bioinformática: como dimensionar para genômica"
slug: "cluster-para-bioinformatica-como-dimensionar-genomica"
description: "Como dimensionar um cluster para bioinformática: GPUs para Parabricks, RAM por GPU, storage por genoma (FASTQ, BAM, CRAM) e Slurm para filas de análise."
date: "2026-12-28"
author: "Equipe Tyar"
category: "Cluster"
tags: ["bioinformática", "genômica", "NVIDIA Parabricks", "GATK", "sequenciamento WGS", "Slurm", "CRAM"]
focus_keyword: "cluster para bioinformática"
link_terms: ["cluster para bioinformática", "Parabricks", "storage para genômica", "análise de genoma completo"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/cluster"
faq:
  - q: "Quanto tempo leva para analisar um genoma 30x com GPU?"
    a: "A NVIDIA informa que o Parabricks analisa um genoma humano 30x em cerca de 10 minutos, contra cerca de 30 horas em métodos só com CPU. No benchmark oficial, fq2bam levou 7,28 min e HaplotypeCaller 4,17 min com 4 GPUs H100."
  - q: "Qual GPU mínima o Parabricks exige?"
    a: "Qualquer GPU NVIDIA com pelo menos 16 GB de memória e arquitetura suportada. Algumas ferramentas, como HaplotypeCaller e minimap2, pedem 18 GB por padrão e precisam do modo de baixa memória para rodar em 16 GB."
  - q: "Quanto de storage um genoma completo ocupa?"
    a: "Como faixa de planejamento, um genoma humano 30x gera cerca de 100 a 200 GB de FASTQ, 80 a 100 GB de BAM, 30 a 60 GB de CRAM e cerca de 1 GB de VCF. Guardar tudo fica perto de 250 GB por genoma."
  - q: "Quanta memória RAM o servidor precisa por GPU no Parabricks?"
    a: "A documentação pede no mínimo 100 GB de RAM e 24 threads para 2 GPUs, 196 GB e 32 threads para 4 GPUs e 392 GB e 48 threads para 8 GPUs."
---

# Cluster para bioinformática: como dimensionar para genômica

Um cluster para bioinformática é dimensionado por três números: quantos genomas (ou exomas) entram por mês, quanto tempo cada análise pode levar e por quanto tempo os dados precisam ficar guardados. Com aceleração por GPU (NVIDIA Parabricks), o processamento de um genoma 30x cai de cerca de 30 horas para algo em torno de 10 minutos, e o gargalo passa a ser o storage, não o processamento.

## Resumo rápido

- **GPU:** o Parabricks exige GPU NVIDIA com pelo menos 16 GB; a NVIDIA não recomenda rodar com uma só GPU. Nós com 2, 4 ou 8 GPUs são o padrão.
- **RAM e CPU por nó:** 100 GB/24 threads (2 GPUs), 196 GB/32 threads (4 GPUs) e 392 GB/48 threads (8 GPUs), segundo a documentação.
- **Storage:** planeje cerca de 250 GB por genoma 30x com retenção completa, ou cerca de metade guardando CRAM em vez de FASTQ + BAM.
- **Fila:** Slurm continua sendo o padrão para pipelines (Nextflow, Snakemake, GATK), misturando nós com GPU e nós só com CPU.
- **Regra prática:** em laboratórios de sequenciamento, o storage cresce mais rápido que a necessidade de GPU; dimensione os dois separadamente.

## O que muda em um cluster para bioinformática?

Diferente de um [cluster HPC para CFD](https://blog.tyar.com.br/cluster-hpc-para-cfd-como-dimensionar-ansys-fluent/), em que um único caso grande usa muitos núcleos ao mesmo tempo com comunicação intensa entre nós, a genômica costuma ser **muitos trabalhos independentes**: cada amostra passa pelo mesmo pipeline (alinhamento, ordenação, marcação de duplicatas, chamada de variantes) sem conversar com as outras. Isso tem três consequências:

1. A rede entre nós importa menos para o cálculo e mais para o acesso ao storage compartilhado.
2. O agendador de filas e o gerenciador de workflow são tão importantes quanto o hardware.
3. O volume de dados por amostra é grande e se acumula durante anos, por exigência científica, clínica ou regulatória.

Para laboratórios que também rodam modelos de IA sobre dados clínicos, vale ler o artigo sobre [IA na saúde on-premise e hardware para hospitais](https://blog.tyar.com.br/ia-na-saude-on-premise-hardware-para-hospitais/), que trata das mesmas restrições de dados sensíveis.

## Quanto a GPU acelera a análise de um genoma?

A NVIDIA publica benchmarks do Parabricks para um genoma humano 30x (Illumina). Os números abaixo são da versão 4.5.0 e servem como referência; o próprio fabricante avisa que variam com o conjunto de dados, a CPU do host e a memória disponível.

| Etapa (30x WGS) | 2× H100 SXM | 4× H100 | 2× L4 | 4× L4 |
|---|---|---|---|---|
| fq2bam (BWA-MEM) | 10,10 min | 7,28 min | 35,10 min | 19,28 min |
| HaplotypeCaller | 8,63 min | 4,17 min | 14,2 min | 7,03 min |
| DeepVariant | 7,60 min | 5,90 min | 13,83 min | 8,03 min |
| Giraffe (pangenoma) | 60,10 min | 37,68 min | 81,43 min | 44,57 min |

Fonte: documentação do NVIDIA Parabricks v4.5.1.

Para comparação, a AWS registrou que o mesmo pipeline germline em uma instância só com CPU e software padrão "pode levar perto de 30 horas". Em outras palavras: uma única máquina com GPUs faz em um dia o que antes exigia dezenas de nós de CPU.

### Quais GPUs são suportadas?

A documentação atual (v4.8.0) aceita qualquer GPU NVIDIA com pelo menos 16 GB e lista como testadas desde T4, L4 e L40 até H100, H200, B200, B300 e a RTX PRO 6000 Blackwell Server Edition. Pontos de atenção:

- HaplotypeCaller, Mutect e minimap2 pedem **18 GB por GPU** por padrão; em placas de 16 GB é preciso usar as opções de baixa memória.
- rna_fq2bam pede **24 GB** por padrão.
- **MIG não é suportado**; vGPU com time-slicing é.
- Uma GPU só funciona, mas a NVIDIA não recomenda.

Se a dúvida é entre placas PCIe e SXM, o artigo [GPU PCIe ou SXM em servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/) explica as diferenças de formato, consumo e custo.

## Como dimensionar os nós de processamento?

A documentação do Parabricks dá o mínimo de RAM e de threads de CPU por quantidade de GPUs no nó:

| GPUs no nó | RAM mínima | Threads de CPU mínimas |
|---|---|---|
| 2 | 100 GB | 24 |
| 4 | 196 GB | 32 |
| 8 | 392 GB | 48 |

Ferramentas de pangenoma (giraffe, pangenome_germline) podem pedir mais. Na prática, vale arredondar para a configuração de memória que preenche todos os canais do processador, como explicado em [CPU e memória RAM para servidor de IA](https://blog.tyar.com.br/cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar/).

### Exemplo de dimensionamento

Um laboratório que sequencia **500 genomas 30x por ano** (cerca de 10 por semana):

- **Processamento:** com 4× L4, fq2bam + HaplotypeCaller somam cerca de 26 minutos por genoma no benchmark. Mesmo com folga de 3× para variação de dados e etapas extras, um único nó processa a semana inteira em menos de um dia. Um segundo nó entra por redundância e para outras ferramentas, não por capacidade.
- **Nós de CPU:** etapas que não rodam em GPU (controle de qualidade, anotação, scripts R/Python) ficam em nós só com CPU, geralmente com bastante RAM.
- **Storage:** 500 genomas × ~250 GB = ~125 TB por ano com retenção completa. Em 5 anos, a referência usada pela Lab Manager chega a ~625 TB (ou ~325 TB guardando CRAM).

O processamento cabe em um ou dois servidores; o storage é que define o projeto.

## Quanto storage a genômica realmente consome?

Faixas de planejamento por genoma humano 30x:

| Formato | Tamanho aproximado | Para que serve |
|---|---|---|
| FASTQ (bruto) | 100 a 200 GB | Leituras do sequenciador; necessário para reanálise do zero |
| BAM (alinhado) | 80 a 100 GB | Leituras alinhadas ao genoma de referência |
| CRAM | 30 a 60 GB | BAM comprimido sem perda, com referência |
| VCF | ~1 GB | Variantes chamadas |

Na escala do sequenciador, a Illumina dá como exemplo, para um NovaSeq X com dois flow cells 25B, cerca de 14,5 TB de FASTQ gzip, 12,7 TB de BAM e 4,9 TB de CRAM por corrida. O formato FASTQ ORA reduz o mesmo FASTQ para 2,9 TB.

Por isso o storage costuma ser separado em camadas:

- **Camada rápida (scratch):** NVMe ou sistema de arquivos paralelo para os arquivos temporários do pipeline. O comparativo [Lustre ou BeeGFS](https://blog.tyar.com.br/lustre-ou-beegfs-sistema-de-arquivos-paralelo/) ajuda a escolher.
- **Camada de trabalho:** NAS de alta capacidade para projetos ativos.
- **Arquivo:** object storage ou discos de alta capacidade para CRAM e VCF de longo prazo, com proteção contra exclusão. Lembre que capacidade bruta não é capacidade útil; veja [como calcular a capacidade útil de storage](https://blog.tyar.com.br/capacidade-util-de-storage-como-calcular/).

## Slurm, Kubernetes ou os dois?

Pipelines de bioinformática (nf-core/Nextflow, Snakemake, Cromwell/WDL) já têm executores prontos para Slurm, que continua sendo a escolha mais comum em universidades e centros de pesquisa. Kubernetes faz sentido quando o mesmo cluster também serve aplicações e modelos de IA em produção. O artigo [Slurm ou Kubernetes para cluster de GPU](https://blog.tyar.com.br/slurm-ou-kubernetes-cluster-gpu/) compara os dois em detalhe.

Para a rede, como as amostras são processadas de forma independente, o tráfego dominante é de leitura e escrita de arquivos entre os nós e o storage; Ethernet bem dimensionada para a banda do storage costuma atender. InfiniBand entra quando o mesmo cluster roda simulação MPI ou treino distribuído; veja [InfiniBand ou Ethernet para cluster HPC e IA](https://blog.tyar.com.br/infiniband-ou-ethernet-para-cluster-hpc-e-ia/).

## Erros comuns

1. **Dimensionar pelo número de núcleos e esquecer o storage.** Com GPU, o processamento deixa de ser gargalo; o disco enche antes.
2. **Guardar FASTQ, BAM e CRAM ao mesmo tempo para sempre.** Defina uma política de retenção (por exemplo, CRAM + VCF no arquivo) com a equipe científica e jurídica.
3. **Usar GPU de 16 GB sem testar as ferramentas.** Várias exigem 18 a 24 GB por padrão.
4. **Planejar uma GPU por servidor.** A NVIDIA não recomenda Parabricks em GPU única; 2 ou 4 por nó é o ponto de partida.
5. **Colocar scratch no mesmo volume do arquivo.** Arquivos temporários grandes degradam o desempenho de todos os usuários.
6. **Ignorar a estação de análise.** Bioinformatas também precisam de máquina local para visualização (IGV), R e testes; uma [workstation para ciência de dados sob medida](https://workstations.tyar.com.br/) evita que tudo vá para a fila do cluster.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega clusters com nós de GPU, nós de CPU e storage dimensionados para o volume de amostras de cada laboratório, com consultoria desde o primeiro contato e suporte pós-venda. Veja as opções de [cluster HPC](https://tyar.com.br/produtos/cluster) e de [storage de alta capacidade](https://tyar.com.br/produtos/storage) para dados de sequenciamento.

---

**Fontes:**

- [NVIDIA Parabricks: installation requirements (v4.8.0)](https://docs.nvidia.com/clara/parabricks/v4.8.0/get-started/installation-requirements)
- [NVIDIA Parabricks v4.5.1: Overview e benchmarks](https://docs.nvidia.com/clara/parabricks/4.5.1/Overview.html)
- [AWS HPC Blog: Benchmarking the NVIDIA Clara Parabricks germline pipeline on AWS](https://aws.amazon.com/blogs/hpc/benchmarking-the-nvidia-clara-parabricks-germline-pipeline-on-aws)
- [Lab Manager: How Big Is NGS Data? Sizing Storage for Your Sequencing Volume](https://www.labmanager.com/how-big-is-ngs-data-sizing-storage-for-your-sequencing-volume-35842)
- [Illumina: NovaSeq X Data Output and Storage](https://support-docs.illumina.com/IN/NovaSeqX/Content/OutputData.htm)
