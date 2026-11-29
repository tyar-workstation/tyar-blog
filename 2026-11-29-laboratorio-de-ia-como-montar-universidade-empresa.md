---
title: "Laboratório de IA: como montar em universidade ou empresa"
slug: "laboratorio-de-ia-como-montar-universidade-empresa"
description: "Como montar um laboratório de IA: workstations, servidor com GPU particionada (MIG), Slurm ou Kubernetes, storage e exemplos de dimensionamento."
date: "2026-11-29"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["laboratório de IA", "MIG", "multi-instance GPU", "JupyterHub", "Slurm", "RTX PRO 6000 Blackwell", "H200"]
focus_keyword: "laboratório de IA"
link_terms: ["laboratório de IA", "GPU compartilhada", "MIG", "multi-instance GPU"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é preciso para montar um laboratório de IA?"
    a: "Três camadas: workstations com GPU para prototipagem, um ou mais servidores com GPU compartilhados entre os usuários e uma camada de software que distribui os recursos (agendador como Slurm ou Kubernetes e um portal como JupyterHub). Somam-se storage compartilhado, rede e energia compatíveis com a potência das GPUs."
  - q: "Uma GPU pode ser dividida entre vários alunos ou pesquisadores?"
    a: "Sim, com MIG (Multi-Instance GPU). Segundo a NVIDIA, uma H200 de 141 GB pode ser dividida em até 7 instâncias isoladas de 18 GB, e uma RTX PRO 6000 Blackwell de 96 GB em até 4 instâncias de 24 GB, cada uma com memória e núcleos dedicados."
  - q: "É melhor comprar workstations para cada aluno ou um servidor compartilhado?"
    a: "Para turmas e grupos com uso intermitente, um servidor compartilhado com GPUs particionadas costuma aproveitar melhor o investimento, porque GPUs em máquinas individuais ficam ociosas boa parte do tempo. Workstations fazem sentido para quem prototipa todos os dias, precisa de visualização local ou trabalha com dados que não podem sair da máquina."
  - q: "Slurm ou Kubernetes para um laboratório de IA?"
    a: "Slurm é o padrão em pesquisa e HPC, com filas, cotas e jobs em lote. Kubernetes é mais comum para serviços de inferência e MLOps. Muitos laboratórios usam Slurm para treino e Kubernetes para expor modelos, com JupyterHub como porta de entrada nos dois."
---

# Laboratório de IA: como montar em universidade ou empresa

Montar um laboratório de IA é combinar três camadas: workstations com GPU para quem prototipa, servidores com GPU compartilhados por vários usuários e um software que distribui esses recursos com filas, cotas e isolamento. O dimensionamento parte de quantas pessoas usam o ambiente ao mesmo tempo, que tipo de modelo cada uma treina ou executa e quanta memória de GPU cada tarefa exige. Com GPUs particionáveis (MIG), um único servidor pode atender uma turma inteira em aulas práticas e liberar a GPU completa para treinos pesados fora do horário de aula.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Comece pelo perfil de uso: aula prática, pesquisa com treino longo, ou time corporativo de ciência de dados.
- GPUs compartilhadas aproveitam melhor o investimento que uma GPU por pessoa, que fica ociosa grande parte do tempo.
- MIG divide uma H200 em até 7 instâncias de 18 GB e uma RTX PRO 6000 Blackwell em até 4 instâncias de 24 GB, com isolamento de memória e computação.
- Um agendador (Slurm ou Kubernetes) e um portal como JupyterHub transformam GPUs soltas em um serviço com fila, cota e autenticação.
- Storage compartilhado, rede, energia e refrigeração entram no projeto desde o início, não depois da compra.

## Quem vai usar o laboratório e para quê?

O mesmo orçamento gera laboratórios muito diferentes conforme o perfil dos usuários:

| Perfil | Padrão de uso | O que mais pesa |
|---|---|---|
| Disciplina de graduação ou pós | Muitos usuários simultâneos, tarefas curtas, modelos pequenos | Número de instâncias de GPU, facilidade de acesso via navegador |
| Grupo de pesquisa | Poucos usuários, treinos de horas ou dias, modelos maiores | VRAM por GPU, várias GPUs por job, storage para datasets e checkpoints |
| Time corporativo de ciência de dados | Prototipagem diária, fine-tuning, serviço de modelos internos | Workstations + servidor compartilhado, governança de dados |
| Centro de inovação / IA aplicada | Projetos com empresas parceiras, demonstrações | Isolamento entre projetos, inferência de LLMs, visualização |

Listar os projetos previstos para os próximos 12 a 24 meses, com o maior modelo de cada um, é o insumo principal. A regra de memória é a mesma de qualquer projeto: pesos do modelo + estados de treino ou KV cache + margem. A conta detalhada está em [como dimensionar GPU em um servidor para IA on-premise](https://blog.tyar.com.br/servidor-para-ia-on-premise-como-dimensionar-gpu/).

## Workstation por pessoa ou servidor compartilhado?

As duas opções convivem, mas cumprem papéis distintos:

- **Workstations com GPU** servem a quem trabalha todos os dias com dados locais, precisa de visualização (imagens médicas, nuvens de pontos, 3D) ou quer iterar sem depender de fila. A configuração ideal está descrita em [workstation para ciência de dados: como configurar](https://blog.tyar.com.br/workstation-para-ciencia-de-dados-como-configurar/).
- **Servidores compartilhados** concentram as GPUs mais caras em um ambiente refrigerado, monitorado e ligado 24×7. O uso de cada pessoa é intermitente; somado, mantém as GPUs ocupadas.

Em turmas e grupos grandes, a combinação mais eficiente costuma ser poucas workstations para os usuários intensivos e um servidor (ou cluster) compartilhado para todos os demais.

## Como dividir uma GPU entre vários usuários com MIG?

MIG (Multi-Instance GPU) particiona uma GPU física em instâncias com memória, cache e núcleos dedicados. A NVIDIA descreve as instâncias como totalmente isoladas, com qualidade de serviço garantida e isolamento de falhas: o job de um aluno não derruba nem desacelera o de outro. Segundo a documentação oficial de perfis MIG:

| GPU | Memória total | Máximo de instâncias | Menor perfil | Outros perfis |
|---|---|---|---|---|
| H100 80 GB | 80 GB | 7 | 1g.10gb | 2g.20gb (×3), 3g.40gb (×2), 7g.80gb (×1) |
| H200 141 GB | 141 GB | 7 | 1g.18gb | 2g.35gb (×3), 3g.71gb (×2), 7g.141gb (×1) |
| RTX PRO 6000 Blackwell (Workstation, Max-Q e Server Edition) | 96 GB | 4 | 1g.24gb | 2g.48gb (×2), 4g.96gb (×1) |

Na prática, um servidor com 4 GPUs H200 configuradas em 7 instâncias cada oferece 28 ambientes isolados de 18 GB, suficientes para exercícios com redes convolucionais, modelos de linguagem pequenos e notebooks de aula. À noite, as mesmas GPUs podem voltar ao perfil completo para treinos de pesquisa.

A RTX PRO 6000 Blackwell Server Edition, refrigerada passivamente para rodar 24×7 em datacenter, divide-se em até 4 instâncias de 24 GB. Segundo a NVIDIA, ela entrega até 5 vezes mais vazão de inferência de LLM que a L40S, que não aparece na lista de GPUs com suporte a MIG. Para laboratórios que também fazem visualização, a documentação de MIG indica perfis com gráficos (+gfx) na RTX PRO 6000. A comparação entre as duas famílias está em [RTX PRO 6000 Blackwell ou H200: qual GPU para IA](https://blog.tyar.com.br/rtx-pro-6000-blackwell-ou-h200-qual-gpu-para-ia/).

## Qual software organiza o laboratório?

Sem uma camada de gestão, o laboratório vira uma disputa por terminal SSH. Os componentes típicos são:

1. **Agendador de recursos.** Slurm para filas, cotas por grupo e jobs em lote; Kubernetes para serviços contínuos e MLOps. A escolha está em [Slurm ou Kubernetes para cluster de GPU](https://blog.tyar.com.br/slurm-ou-kubernetes-cluster-gpu/).
2. **Portal de acesso.** JupyterHub dá a cada aluno um notebook no navegador, com o kernel rodando no servidor. A documentação do NVIDIA Base Command Manager lista Slurm, LSF e Kubernetes como formas de provisionar esses kernels. Open OnDemand é outro portal comum em clusters acadêmicos.
3. **Ambientes padronizados.** Contêineres com versões fixas de CUDA, PyTorch e bibliotecas evitam o "funciona na minha máquina" e permitem repetir experimentos.
4. **Autenticação e cotas.** Integração com o diretório da instituição (LDAP/AD) e limites de GPU por usuário, por grupo ou por disciplina.
5. **Monitoramento.** Uso, memória e temperatura por GPU para saber se há fila demais ou GPU ociosa. Veja [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## Como dimensionar: três exemplos

Pontos de partida a validar com os modelos reais de cada instituição:

| Cenário | Configuração inicial | Lógica |
|---|---|---|
| Disciplina com 30 alunos, exercícios de deep learning | 1 servidor com 4 GPUs RTX PRO 6000 Blackwell Server Edition em MIG (16 instâncias de 24 GB) ou 4 H200 (28 instâncias de 18 GB) + JupyterHub | Nem todos rodam ao mesmo tempo; as instâncias atendem picos de aula com fila curta |
| Grupo de pesquisa com 8 pessoas treinando modelos de visão e LLMs médios | 1 servidor com 8 GPUs (PCIe ou HGX) + Slurm + storage compartilhado NVMe | Jobs pedem GPUs inteiras; a fila organiza prioridades e prazos de artigos |
| Time corporativo com 5 cientistas de dados + LLM interno | 5 workstations com GPU de 48 a 96 GB + 1 servidor com 2 a 4 GPUs para fine-tuning e serviço do modelo | Prototipagem local, treino e inferência centralizados sob governança |

Para a camada de workstations, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) permite escolher GPU, memória e armazenamento conforme o perfil de cada pesquisador.

## E storage, rede e energia?

- **Storage:** datasets de imagem e vídeo crescem rápido, e vários usuários leem ao mesmo tempo. Um volume compartilhado em NVMe para dados ativos e uma camada de maior capacidade para histórico evitam cópias duplicadas em cada máquina. Detalhes em [storage para IA: como dimensionar](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).
- **Rede:** 25 GbE ou mais entre servidores e storage costuma ser o mínimo para não deixar GPUs esperando dados; treinos distribuídos entre vários servidores pedem rede de baixa latência.
- **Energia e refrigeração:** a RTX PRO 6000 varia de 300 W (Max-Q) a 600 W por placa, e um servidor com várias GPUs passa facilmente de alguns kW. Salas de aula adaptadas raramente comportam isso; o servidor deve ficar no datacenter ou em sala técnica com climatização dedicada.

## Erros comuns ao montar um laboratório de IA

- **Comprar uma GPU de consumo por aluno.** Ficam ociosas, sem ECC e sem gestão central, e o orçamento se dilui.
- **Ignorar o MIG na escolha da GPU.** Nem toda GPU de data center se particiona; para turmas, isso muda o número de usuários atendidos.
- **Não prever o software de gestão.** Sem agendador e portal, o laboratório depende de uma pessoa administrando acessos à mão.
- **Esquecer o storage compartilhado.** Cada usuário copiando o mesmo dataset multiplica o espaço e o tempo perdido.
- **Instalar servidores em sala sem climatização adequada.** Superaquecimento derruba o desempenho e encurta a vida útil.
- **Não definir política de uso de dados.** Pesquisas com dados de pacientes ou de clientes precisam de controle de acesso e trilha de auditoria desde o primeiro dia.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para IA, das workstations de pesquisa aos servidores com GPU e clusters compartilhados. Com mais de 25 anos de experiência, mais de 3.600 projetos e mais de 4.000 consultorias, partimos do perfil de uso do laboratório (turmas, grupos, modelos e dados) para dimensionar GPUs, particionamento, storage, rede e energia, com marcas homologadas e suporte pós-venda.

👉 Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [clusters para pesquisa e HPC](https://tyar.com.br/produtos/cluster).

---

**Fontes:**

- [NVIDIA – MIG User Guide: Supported MIG Profiles](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/supported-mig-profiles.html)
- [NVIDIA – Multi-Instance GPU](https://www.nvidia.com/en-us/technologies/multi-instance-gpu/)
- [NVIDIA Blog – RTX PRO 6000 Blackwell Server Edition](https://blogs.nvidia.com/blog/rtx-pro-6000-blackwell-server-edition/)
- [NVIDIA – RTX PRO 6000 Blackwell Workstation Edition](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/)
- [NVIDIA Base Command Manager – Jupyter](https://docs.nvidia.com/base-command-manager/product-manuals/admin/jupyter)
- [Open OnDemand](https://www.openondemand.org/)
