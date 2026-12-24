---
title: "JupyterHub com GPU: como montar ambiente de IA para equipes"
slug: "jupyterhub-com-gpu-ambiente-de-ia-para-equipes"
description: "JupyterHub com GPU: TLJH ou Kubernetes, MIG ou time-slicing, como calcular RAM, CPU e disco por usuário e exemplos de servidor para equipes de IA."
date: "2026-12-24"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["JupyterHub", "TLJH", "Zero to JupyterHub", "GPU compartilhada", "MIG", "time-slicing", "ciência de dados"]
focus_keyword: "JupyterHub com GPU"
link_terms: ["JupyterHub", "JupyterHub com GPU", "notebooks com GPU para equipes"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "O que é JupyterHub?"
    a: "É um servidor multiusuário de notebooks Jupyter: cada pessoa faz login pelo navegador e recebe seu próprio ambiente, enquanto CPU, memória e GPU ficam centralizadas em um servidor ou cluster gerenciado pela TI."
  - q: "Quantos usuários o The Littlest JupyterHub (TLJH) suporta?"
    a: "A documentação oficial posiciona o TLJH para um número pequeno de usuários, de 0 a 100, em um único servidor. Acima disso, ou com vários servidores, o caminho é o Zero to JupyterHub sobre Kubernetes."
  - q: "Como dar acesso à GPU no JupyterHub?"
    a: "No Kubernetes, cria-se um perfil (profileList) que pede o recurso nvidia.com/gpu e usa uma imagem com CUDA e PyTorch. Para dividir a placa entre usuários, usa-se MIG (com isolamento de memória) ou time-slicing (sem isolamento)."
  - q: "Como calcular a memória RAM de um servidor JupyterHub?"
    a: "A fórmula do TLJH é: usuários simultâneos × pico de memória por usuário + 128 MB. A recomendação é estimar de 40% a 60% do total de usuários como simultâneos e somar de 20% a 40% de folga ao pico medido por usuário."
  - q: "Time-slicing de GPU serve para JupyterHub?"
    a: "Serve para notebooks e cargas leves e intermitentes, mas a NVIDIA avisa que não há isolamento de memória nem de falhas entre as réplicas. Se um usuário ocupar toda a VRAM, os outros falham; para isolamento, use MIG."
---

# JupyterHub com GPU: como montar ambiente de IA para equipes

JupyterHub com GPU é a forma mais direta de colocar uma equipe inteira de ciência de dados ou IA trabalhando em um servidor central: cada pessoa abre o notebook no navegador e recebe sua fatia de CPU, RAM e GPU. Para até cerca de 100 usuários em uma única máquina, o The Littlest JupyterHub resolve; acima disso, o Zero to JupyterHub em Kubernetes. A GPU é dividida por MIG, quando é preciso isolamento, ou por time-slicing, quando o objetivo é atender mais gente.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **TLJH** (The Littlest JupyterHub) é feito para 0 a 100 usuários em um único servidor; **Zero to JupyterHub** roda em Kubernetes e escala para centenas de usuários.
- O dimensionamento parte dos **usuários simultâneos**, não do total: a documentação do TLJH sugere começar com 40% a 60% da turma ou equipe.
- **RAM é o recurso mais crítico**: sem CPU suficiente o notebook fica lento; sem memória, o kernel cai.
- **MIG** entrega fatias de GPU isoladas (até 4 na RTX PRO 6000 Blackwell, até 7 na H200 e B200); **time-slicing** atende mais usuários, sem isolamento de memória.
- O **idle culler** desliga servidores ociosos e devolve recursos ao pool, o que muda muito a conta de capacidade.

## Por que centralizar notebooks em um servidor com GPU?

Distribuir uma GPU por pessoa é caro e deixa placas ociosas a maior parte do dia. A documentação de planejamento de capacidade do JupyterHub descreve três padrões de uso: aprendizado (consumo baixo), código de produção (uso intenso e contínuo) e rajadas (ocioso na maior parte do tempo, com picos curtos). Equipes de ciência de dados costumam estar no terceiro grupo, que é justamente o que mais se beneficia de recursos compartilhados.

Além do custo, a centralização resolve problemas de operação: ambientes padronizados (mesma versão de CUDA, PyTorch e bibliotecas), dados que não saem do servidor, backup em um só lugar e controle de acesso pela TI. Para quem ainda decide entre máquinas individuais e servidor, vale ler [quando sair da workstation para um servidor GPU de data science](https://blog.tyar.com.br/servidor-gpu-para-data-science-quando-sair-da-workstation/).

## TLJH ou Zero to JupyterHub: qual distribuição usar?

| Critério | The Littlest JupyterHub (TLJH) | Zero to JupyterHub (Kubernetes) |
|---|---|---|
| Escala indicada | 0 a 100 usuários (documentação oficial) | De 100 a mais de 1.000 usuários (UC Berkeley) |
| Infraestrutura | Um único servidor | Cluster Kubernetes com um ou mais nós |
| Recursos | Estáticos (o que o servidor tem) | Elásticos (nós entram e saem) |
| GPU | Toda a GPU do servidor visível aos usuários, salvo configuração adicional | Perfis com `nvidia.com/gpu`, MIG e time-slicing via GPU Operator |
| Complexidade | Baixa | Alta: exige equipe que opere Kubernetes |

A UC Berkeley, que opera hubs para milhares de alunos, recomenda o TLJH para turmas de até 100 pessoas e o JupyterHub em Kubernetes acima disso. Na prática, empresas com uma equipe de 10 a 40 cientistas de dados e um único servidor GPU ficam bem no TLJH. Quando há vários servidores, filas de GPU ou necessidade de perfis diferentes (CPU, GPU pequena, GPU inteira), o Kubernetes compensa a complexidade. O artigo sobre [Kubernetes com GPU, GPU Operator e DRA](https://blog.tyar.com.br/kubernetes-com-gpu-para-ia-gpu-operator-e-dra/) detalha essa camada.

## Como entregar a GPU para cada usuário

No Zero to JupyterHub, a GPU é oferecida por perfis na seção `singleuser.profileList`. Cada perfil define imagem, memória garantida e o limite `nvidia.com/gpu: "1"`. A documentação da 2i2c destaca dois cuidados: a variável `NVIDIA_DRIVER_CAPABILITIES=compute,utility` precisa estar definida, ou a GPU não fica acessível, e a imagem deve trazer as ferramentas de ML (PyTorch, CUDA) com versão fixa, nunca a tag `latest`.

Quando há mais usuários do que GPUs, há três formas de dividir a placa:

| Método | Isolamento de memória | Usuários por GPU | Indicado para |
|---|---|---|---|
| GPU inteira por usuário | Total | 1 | Treino e fine-tuning pesados |
| MIG | Sim, no hardware | Até 4 (RTX PRO 6000 Blackwell) ou 7 (H200, B200) | Equipes com cargas reais e previsíveis |
| Time-slicing | Não | Configurável (réplicas) | Notebooks leves, aulas, exploração |

A documentação do GPU Operator é explícita: no time-slicing, ao contrário do MIG, "não há isolamento de memória nem de falhas entre as réplicas". Se um usuário carregar um modelo que ocupa toda a VRAM, os demais na mesma placa recebem erro de memória. Também não há divisão proporcional de computação, e o DCGM-Exporter deixa de associar métricas a cada container. MIG e time-slicing podem ser combinados: time-slicing dentro de uma fatia MIG contém o impacto a um grupo menor. Os perfis de cada GPU estão no artigo sobre [como dividir uma GPU entre usuários com MIG](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/).

## Como calcular RAM, CPU e disco do servidor JupyterHub?

A documentação do TLJH traz fórmulas simples, que valem como ponto de partida também para o Kubernetes:

| Recurso | Fórmula (documentação TLJH) | Base |
|---|---|---|
| Memória RAM | Usuários simultâneos × pico de memória por usuário + 128 MB | Simultâneos |
| CPU | Usuários simultâneos × pico de CPU por usuário + 20% | Simultâneos |
| Disco | Total de usuários × uso máximo de disco por usuário + 2 GB | Todos os usuários |

Três regras acompanham as fórmulas: estimar de 40% a 60% do total como simultâneos, somar de 20% a 40% de folga ao pico de memória medido por usuário e nunca superalocar memória. O guia de capacidade do JupyterHub resume: "quando falta CPU, as coisas ficam lentas; quando falta memória, as coisas quebram". O próprio Hub e o proxy consomem pouco, cerca de 25% de um núcleo e 500 MB de RAM no total, segundo medições no mybinder.org.

### Exemplo de dimensionamento: equipe de 30 cientistas de dados

As premissas abaixo são hipotéticas e devem ser substituídas pelos picos medidos na sua equipe:

- **Simultâneos**: 50% de 30 = 15 usuários.
- **RAM**: se o pico medido for 24 GB por usuário (carregando dataframes e um modelo pequeno), com 30% de folga, cada um precisa de cerca de 31 GB. 15 × 31 GB ≈ 470 GB; um servidor com 512 GB atende.
- **CPU**: com pico de 4 núcleos por usuário, 15 × 4 = 60 núcleos + 20% = 72 núcleos.
- **Disco**: com 200 GB de home por usuário, 30 × 200 GB + 2 GB ≈ 6 TB úteis, sem contar datasets compartilhados, que ficam em um volume à parte.
- **GPU**: duas RTX PRO 6000 Blackwell em MIG `1g.24gb` entregam 8 fatias isoladas de 24 GB. Com time-slicing dentro de cada fatia, as 15 sessões simultâneas cabem, desde que o uso de GPU seja intermitente. Quem precisar de 96 GB inteiros recebe um perfil dedicado com fila.

Para a relação entre RAM do sistema e VRAM, o artigo sobre [CPU e memória RAM para servidor de IA](https://blog.tyar.com.br/cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar/) aprofunda as proporções. Se a equipe é pequena (até 3 ou 4 pessoas), uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com uma ou duas GPUs e JupyterHub instalado pode ser suficiente antes de partir para o rack.

## Erros comuns

1. **Dimensionar pelo total de usuários.** O documento de capacidade do JupyterHub dá o exemplo: 10 mil usuários com 100 ativos ao mesmo tempo exigem planejamento para 100.
2. **Não ativar o idle culler.** Servidores de notebook ociosos continuam reservando memória e GPU. O `jupyterhub-idle-culler` encerra sessões paradas e devolve os recursos.
3. **Time-slicing em cargas que disputam VRAM.** Sem isolamento, um único notebook com vazamento de memória derruba todos os colegas da placa.
4. **Imagem sem versão fixa.** Atualizações silenciosas de CUDA ou PyTorch quebram notebooks que funcionavam ontem.
5. **Sem medição.** O guia recomenda Prometheus e Grafana para medir o uso real e ajustar limites; para a GPU, veja [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/).

## Como escolher a arquitetura

- **Até ~40 usuários, um servidor**: TLJH, GPU com suporte a MIG e limites de memória por usuário.
- **Turmas e laboratórios acadêmicos**: o desenho completo está no artigo sobre [como montar um laboratório de IA em universidade ou empresa](https://blog.tyar.com.br/laboratorio-de-ia-como-montar-universidade-empresa/).
- **Vários servidores ou mais de 100 usuários**: Zero to JupyterHub em Kubernetes, com perfis de GPU (fatia MIG, GPU inteira) e autoescala de nós.
- **Treino distribuído**: notebooks para desenvolvimento, mas os jobs grandes vão para fila em Slurm ou Kubernetes com GPUs inteiras, já que o MIG não suporta NCCL.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega servidores e workstations para IA dimensionados pelo número de usuários e pelos modelos que a equipe vai usar, incluindo a escolha de GPUs com suporte a MIG, memória, storage e o suporte pós-venda. São mais de 25 anos de experiência e mais de 3.600 projetos. Conheça as soluções de [servidores para Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [The Littlest JupyterHub: documentação oficial](https://tljh.jupyter.org/en/latest/)
- [TLJH: Estimate Memory / CPU / Disk needed](https://tljh.jupyter.org/en/latest/howto/admin/resource-estimation.html)
- [JupyterHub: Capacity planning](https://jupyterhub.readthedocs.io/en/5.5.1/_sources/explanation/capacity-planning.md.txt)
- [UC Berkeley CDSS: Choosing the right JupyterHub infrastructure](https://cdss.berkeley.edu/choosing-right-jupyterhub-infrastructure)
- [2i2c: Enable access to GPUs](https://2i2c.readthedocs.io/projects/infrastrucure/en/latest/howto/features/gpu.html)
- [NVIDIA GPU Operator: Time-Slicing GPUs in Kubernetes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html)
- [NVIDIA MIG User Guide: Supported MIG Profiles](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/supported-mig-profiles.html)
