---
title: "AlphaFold 3: requisitos de hardware, GPU e servidor"
slug: "alphafold-3-requisitos-de-hardware-gpu-e-servidor"
description: "Requisitos do AlphaFold 3: GPU A100 ou H100 de 80 GB, 64 GB de RAM, até 1 TB em SSD para as bases e limite de tokens por GPU. Veja como dimensionar."
date: "2026-12-30"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["AlphaFold 3", "predição de estrutura de proteínas", "Boltz-2", "BioNeMo NIM", "H100 80 GB", "bioinformática", "servidor com GPU"]
focus_keyword: "alphafold 3 requisitos de hardware"
link_terms: ["AlphaFold 3", "predição de estrutura de proteínas", "Boltz-2"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual GPU o AlphaFold 3 exige?"
    a: "Uma GPU NVIDIA com Compute Capability 8.0 ou superior. As oficialmente suportadas são a A100 80 GB e a H100 80 GB, que processam entradas de até 5.120 tokens em uma única placa. A A100 40 GB funciona com ajustes de configuração, mas com limite de 4.352 tokens e menor vazão."
  - q: "Quanta memória RAM e disco o AlphaFold 3 precisa?"
    a: "A documentação recomenda pelo menos 64 GB de RAM, e alerta que buscas com MSAs profundos podem precisar de bem mais. As bases genéticas somam cerca de 252 GB para download e 630 GB descompactadas; a orientação é reservar até 1 TB, de preferência em SSD."
  - q: "O AlphaFold 3 roda no Windows?"
    a: "Não. O AlphaFold 3 roda apenas em Linux (a instalação foi verificada no Ubuntu 22.04 LTS) e o contêiner Docker exige CUDA 12.6 no host."
  - q: "Posso usar o AlphaFold 3 em uma empresa?"
    a: "Os pesos do modelo são obtidos com o Google DeepMind e o uso está sujeito aos termos de uso dos pesos, que precisam ser lidos antes de qualquer projeto comercial. O próprio repositório informa que o fluxo do AlphaFold 3 no Google Cloud suporta uso comercial; alternativas como o Boltz-2 também devem ser avaliadas."
---

# AlphaFold 3: requisitos de hardware, GPU e servidor

Para rodar o AlphaFold 3 localmente você precisa de Linux, uma GPU NVIDIA com Compute Capability 8.0 ou superior (A100 80 GB ou H100 80 GB são as oficialmente suportadas), pelo menos 64 GB de RAM e até 1 TB de SSD para as bases genéticas. Com 80 GB de memória na GPU, o modelo processa complexos de até 5.120 tokens em uma única placa. O resto do projeto, CPU, RAM extra e storage, depende do volume de predições e da profundidade dos alinhamentos (MSA).

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Sistema e software:** só Linux (verificado no Ubuntu 22.04 LTS), Docker e CUDA 12.6 no host.
- **GPU:** Compute Capability 8.0+; A100 80 GB e H100 80 GB suportam até 5.120 tokens por predição.
- **RAM:** mínimo recomendado de 64 GB; MSAs profundos podem exigir bem mais.
- **Storage:** bases com ~252 GB para baixar e 630 GB descompactadas; reserve até 1 TB em SSD.
- **Duas cargas diferentes:** a busca de MSA roda na CPU e no disco; a inferência roda na GPU. Dimensione as duas.

## Quais são os requisitos oficiais do AlphaFold 3?

A documentação de instalação do AlphaFold 3, publicada pelo Google DeepMind, lista os requisitos abaixo.

| Item | Requisito documentado |
|---|---|
| Sistema operacional | Linux (Ubuntu 22.04 LTS verificado); outros sistemas não são suportados |
| GPU | NVIDIA com Compute Capability 8.0 ou superior |
| GPUs suportadas oficialmente | A100 80 GB e H100 80 GB |
| CUDA | 12.6 instalado no host (para o contêiner Docker) |
| RAM | Pelo menos 64 GB recomendados |
| Disco para bases genéticas | Até 1 TB, SSD recomendado (~252 GB baixados, 630 GB descompactados) |
| Tamanho máximo de entrada | 5.120 tokens em uma A100 80 GB ou H100 80 GB |

Como referência, o próprio guia de instalação usa como exemplo uma máquina virtual com 12 CPUs, 170 GB de RAM, 1 TB de disco e uma A100 80 GB. É um exemplo, não um mínimo, mas mostra a proporção que o desenvolvedor considera confortável.

## Qual GPU escolher para o AlphaFold 3?

O fator que manda é a memória da GPU, porque ela define o maior complexo (em tokens) que cabe em uma predição. A documentação de desempenho do AlphaFold 3 traz estes limites:

| GPU | Tokens por predição | Observação |
|---|---|---|
| H100 80 GB | 5.120 | Suportada oficialmente; precisão numérica verificada |
| A100 80 GB | 5.120 | Suportada oficialmente; precisão numérica verificada |
| A100 40 GB | 4.352 | Exige memória unificada e ajuste no `model_config.py`; vazão menor |
| V100 16 GB | 1.280 | Exige `--flash_attention_implementation=xla`; sem validação de precisão |

A memória unificada permite que o AlphaFold 3 "transborde" a memória da GPU para a RAM do servidor (variáveis `TF_FORCE_UNIFIED_MEMORY=true` e `XLA_CLIENT_MEM_FRACTION=3.2`). Isso viabiliza entradas maiores em placas menores, mas à custa de desempenho, e aumenta a necessidade de RAM no host.

Na prática, para um projeto novo, a escolha fica entre GPUs com 80 GB ou mais. A H100 é uma das duas oficialmente validadas. GPUs mais novas com mais memória, como H200 (141 GB) ou RTX PRO 6000 Blackwell (96 GB), atendem ao requisito de Compute Capability, mas não aparecem na lista oficial do AlphaFold 3: valide em teste antes de comprar. A comparação entre essas placas está em [RTX PRO 6000 Blackwell ou H200: qual GPU para IA](https://blog.tyar.com.br/rtx-pro-6000-blackwell-ou-h200-qual-gpu-para-ia/).

### Quanto tempo leva uma predição?

A tabela de desempenho da documentação mostra o tempo de GPU (sem compilação) em uma A100 80 GB:

| Tamanho da entrada | Tempo de GPU na A100 80 GB |
|---|---|
| 1.024 tokens | 62 s |
| 2.048 tokens | 275 s |
| 3.072 tokens | 703 s |
| 4.096 tokens | 1.434 s |
| 5.120 tokens | 2.547 s |

O tempo cresce bem mais rápido que o tamanho: dobrar de 2.048 para 4.096 tokens multiplica o tempo por cerca de 5. Para um laboratório que roda muitos complexos grandes, isso pesa mais no número de GPUs do que o volume de proteínas pequenas.

## Por que a CPU, a RAM e o disco importam tanto?

O AlphaFold 3 tem duas etapas. A primeira é o pipeline de dados: ferramentas como Jackhmmer e Nhmmer buscam sequências homólogas nas bases genéticas e montam o alinhamento múltiplo (MSA). Essa etapa roda na CPU e lê centenas de gigabytes do disco. A documentação avisa que o tempo dela varia muito conforme o tamanho da entrada, o número de homólogos encontrados e a velocidade do disco, e que MSAs profundos podem exigir RAM bem acima dos 64 GB recomendados.

Daí três consequências de projeto:

- **SSD NVMe para as bases.** Com 630 GB lidos repetidamente, disco mecânico vira gargalo. A diferença entre formatos de SSD está em [SSD NVMe enterprise: U.2, U.3 ou E3.S](https://blog.tyar.com.br/ssd-nvme-enterprise-u2-u3-ou-e3s/).
- **RAM com folga.** 64 GB é o ponto de partida; em servidor compartilhado ou com memória unificada ativada, 128 GB a 256 GB evitam travamentos.
- **CPU separada da GPU no fluxo.** A documentação permite rodar o pipeline de dados e a inferência em etapas separadas. Em ambientes com várias GPUs, faz sentido gerar os MSAs em nós de CPU e mandar só a inferência para os nós de GPU. O guia de HPC da Universidade do Arizona, por exemplo, recomenda não passar de oito núcleos de CPU por tarefa para melhor desempenho.

## E o Boltz-2 e outras alternativas?

O AlphaFold 3 não é a única opção para predição de estrutura de proteínas. A NVIDIA distribui o Boltz-2 como microsserviço BioNeMo NIM, com requisitos publicados: mínimo de 12 núcleos de CPU, 64 GB de RAM, 80 GB de SSD NVMe (a imagem ocupa cerca de 73 GB) e GPU com pelo menos 48 GB de memória. A lista de GPUs testadas inclui L40S e RTX 6000 Ada (48 GB), RTX PRO 6000 Blackwell Workstation Edition (96 GB), A100 80 GB, H100, H200, B200, B300 e o GB10 do DGX Spark. Exige driver 590.44.01 ou superior com CUDA 13.1.

Isso abre espaço para servidores e workstations com GPUs de 48 GB a 96 GB, que não estão na lista oficial do AlphaFold 3. Como o NIM roda em contêiner, o modelo de implantação é o mesmo descrito em [NVIDIA NIM on-premise: o que é e requisitos](https://blog.tyar.com.br/nvidia-nim-on-premise-o-que-e-requisitos/).

## Exemplos de dimensionamento

| Cenário | Configuração de partida |
|---|---|
| Pesquisador individual, prova de conceito | Workstation com 1 GPU de 80 GB a 96 GB, 128 GB de RAM, 2 TB NVMe |
| Grupo de pesquisa com fila diária | Servidor com 2 a 4 GPUs de 80 GB+, 256 GB a 512 GB de RAM, NVMe para bases e resultados |
| Núcleo de bioinformática ou indústria farmacêutica | Nós de CPU para MSA, nós de GPU para inferência, storage compartilhado e agendador (Slurm) |

Os números de RAM e disco acima dos mínimos oficiais são margem de projeto para MSAs profundos e vários usuários. Para quem vai começar por uma máquina de bancada, a Tyar configura [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 96 GB e NVMe para as bases. Em ambientes maiores, o desenho do cluster segue o mesmo raciocínio de [cluster para bioinformática e genômica](https://blog.tyar.com.br/cluster-para-bioinformatica-como-dimensionar-genomica/), e a escolha do agendador está em [Slurm ou Kubernetes para cluster de GPU](https://blog.tyar.com.br/slurm-ou-kubernetes-cluster-gpu/). Universidades que estão montando o ambiente do zero podem usar o roteiro de [como montar um laboratório de IA](https://blog.tyar.com.br/laboratorio-de-ia-como-montar-universidade-empresa/).

## Erros comuns

- **Comprar GPU pela velocidade e não pela memória.** O limite de tokens por predição vem da VRAM; uma placa rápida de 24 GB não processa complexos grandes.
- **Guardar as bases em disco mecânico ou em rede lenta.** O pipeline de MSA fica preso no I/O e a GPU passa a maior parte do tempo ociosa.
- **Dimensionar a RAM pelo mínimo.** MSAs profundos e memória unificada podem consumir bem mais que 64 GB.
- **Ignorar a licença dos pesos.** Leia os termos de uso dos pesos do AlphaFold 3 antes de usá-lo em projeto comercial e compare com alternativas como o Boltz-2.
- **Rodar MSA e inferência na mesma GPU em fila única.** Separar as etapas aumenta o aproveitamento das GPUs em equipes maiores.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores, workstations e clusters com GPU para pesquisa e IA, dimensionados a partir do software, do tamanho das entradas e do número de usuários, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos entregues.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os projetos de [cluster de alto desempenho](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [AlphaFold 3 – Installation (espelho da documentação oficial)](https://gitcode.com/github_mirrors_cn/alphafold3/blob/main/docs/installation.md)
- [AlphaFold 3 – Installation (Mintlify)](https://www.mintlify.com/google-deepmind/alphafold3/installation)
- [AlphaFold 3 – Performance (espelho UAB Research Computing)](https://code.rc.uab.edu/rc-data-science/community-containers/Alphafold3/-/blame/1d3e173b25504d70e4f49edee25730cdf20386d5/docs/performance.md?page=1)
- [NVIDIA BioNeMo NIM Boltz-2 – Support Matrix](https://docs.nvidia.com/nim/bionemo/boltz2/latest/support-matrix.html)
- [University of Arizona HPC – AlphaFold](https://hpcdocs.hpc.arizona.edu/software/popular_software/alphafold/)
