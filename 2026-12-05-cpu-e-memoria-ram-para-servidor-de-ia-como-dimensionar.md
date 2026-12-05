---
title: "CPU e memória RAM para servidor de IA: como dimensionar"
slug: "cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar"
description: "Quanta RAM e quantos núcleos de CPU um servidor de IA com GPU precisa: regra de 2x a memória das GPUs, 6 núcleos por GPU, PCIe e exemplos de configuração."
date: "2026-12-05"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["servidor de IA", "memória RAM", "CPU para servidor de GPU", "NVIDIA-Certified Systems", "PCIe Gen5", "NUMA", "DGX B200"]
focus_keyword: "memória RAM para servidor de IA"
link_terms: ["CPU e memória RAM do servidor de IA", "RAM por GPU", "núcleos de CPU por GPU"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanta memória RAM um servidor de IA com GPU precisa?"
    a: "O guia de configuração dos NVIDIA-Certified Systems recomenda no mínimo 2 vezes a memória total das GPUs, distribuída igualmente entre os soquetes e canais de memória. Um servidor com 4 GPUs de 96 GB (384 GB de VRAM) deve ter pelo menos 768 GB de RAM."
  - q: "Quantos núcleos de CPU por GPU são necessários?"
    a: "O mesmo guia pede no mínimo 6 núcleos físicos de CPU por GPU, com clock base de pelo menos 2,0 GHz e pelo menos dois soquetes. Um servidor com 8 GPUs precisa de no mínimo 48 núcleos físicos no total."
  - q: "Servidor de IA para inferência precisa de menos CPU e RAM que para treinamento?"
    a: "Nas recomendações da NVIDIA para servidores certificados, CPU, memória, rede e storage local são os mesmos para inferência e treinamento. A diferença é que, em servidores de inferência de custo menor, o switch PCIe é opcional."
  - q: "Colocar mais RAM permite rodar um modelo maior que a VRAM?"
    a: "Sim, com perda de desempenho. O vLLM tem a opção cpu-offload-gb, que usa a RAM como extensão da memória da GPU, mas parte do modelo é transferida da CPU para a GPU a cada passo. Serve para testes, não para produção com muitos usuários."
---

# CPU e memória RAM para servidor de IA: como dimensionar

Um servidor de IA com GPU deve ter pelo menos o dobro da memória total das GPUs em RAM e no mínimo 6 núcleos físicos de CPU por GPU, segundo o guia de configuração dos sistemas certificados pela NVIDIA. Na prática, 4 GPUs de 96 GB pedem 768 GB de RAM ou mais e 24 núcleos ou mais, distribuídos em dois soquetes com todos os canais de memória ocupados de forma igual. Subdimensionar CPU e RAM não aparece na ficha técnica, mas deixa GPUs caras esperando dados.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- RAM do sistema: mínimo de 2x a memória total das GPUs, espalhada igualmente por todos os soquetes e canais de memória.
- CPU: mínimo de 6 núcleos físicos por GPU, clock base de 2,0 GHz ou mais, dois soquetes e suporte a PCIe Gen5.
- Cada GPU precisa de um slot PCIe x16 na geração correta (Gen5 para RTX PRO 6000 e H200 NVL; Gen4 para L40S), com GPUs, placas de rede e NVMe equilibrados entre os soquetes.
- Os requisitos de CPU e RAM são os mesmos para inferência e treinamento; muda a quantidade de GPUs, e com ela a conta.
- Referência de mercado: o DGX B200 da NVIDIA traz 112 núcleos e 2 TB de RAM (expansível a 4 TB) para 1.440 GB de memória de GPU.

## Por que CPU e RAM importam em um servidor de GPU?

A GPU faz a conta pesada, mas quem alimenta a GPU é o resto do servidor. A CPU e a memória do sistema participam de várias etapas:

- **Carregar o modelo.** Os pesos saem do disco, passam pela RAM e só então chegam à GPU. Com pouca RAM, reiniciar o serviço ou trocar de modelo fica lento.
- **Preparar os dados.** No treinamento e no fine-tuning, a leitura, a decodificação e o pré-processamento dos lotes rodam na CPU. Poucos núcleos fazem a GPU ficar ociosa entre um lote e outro.
- **Servir requisições.** Na inferência, tokenização, agendamento das requisições e a API do servidor de modelos rodam na CPU.
- **Estender a memória da GPU.** O vLLM permite usar a RAM como apoio: `--swap-space` reserva espaço de troca na CPU por GPU (4 GiB por padrão) e `--cpu-offload-gb` usa a RAM como "extensão" da VRAM, com a ressalva da própria documentação de que parte do modelo é carregada da CPU para a GPU a cada passo, o que exige interconexão rápida.
- **Rodar o que fica ao lado da IA.** Banco vetorial do RAG, filas, monitoramento e contêineres costumam dividir o mesmo host.

Por isso a NVIDIA define mínimos de CPU e memória no programa NVIDIA-Certified Systems, e não apenas de GPU.

## Quanta memória RAM o servidor de IA precisa?

A recomendação do guia de configuração da NVIDIA, igual para servidores de inferência e de treinamento, é **no mínimo 2 vezes a memória total das GPUs**. O mesmo guia pede que a memória seja distribuída igualmente entre todos os soquetes e canais, observando que ocupar todos os slots pode aumentar a largura de banda.

Dois cuidados práticos:

1. **Some a VRAM de todas as GPUs.** Quatro RTX PRO 6000 Blackwell de 96 GB somam 384 GB; a RAM mínima é 768 GB.
2. **Arredonde para uma configuração balanceada.** A capacidade final depende do número de canais do processador e do tamanho dos módulos. É melhor chegar a 1 TB com todos os canais ocupados por módulos iguais do que a 768 GB com canais vazios.

Os sistemas da própria NVIDIA mostram como a regra é aplicada na prática:

| Sistema | GPUs | Memória total de GPU | CPU | RAM do sistema |
|---|---|---|---|---|
| DGX H100 | 8x H100 | 640 GB | 2x Xeon 8480C (56 núcleos cada) | 2 TB (32 módulos) |
| DGX H200 | 8x H200 | 1.128 GB | 2x Xeon 8480C (56 núcleos cada) | 2 TB (32 módulos) |
| DGX B200 | 8x B200 | 1.440 GB | 2x Xeon 8570 (56 núcleos cada) | 2 TB, expansível a 4 TB |

Nos sistemas mais novos, os 2 TB padrão ficam abaixo de 2x a memória das GPUs; a NVIDIA oferece expansão para 4 TB no DGX B200. Em um servidor montado sob medida, a regra de 2x é o ponto de partida mais seguro.

## Quantos núcleos de CPU por GPU?

O guia da NVIDIA estabelece:

| Item | Recomendação mínima |
|---|---|
| Núcleos | 6 núcleos físicos por GPU |
| Clock | 2,0 GHz de clock base |
| Soquetes | 2 soquetes |
| Geração | CPU com PCIe Gen5, como Intel Xeon (Emerald Rapids), AMD Turin ou NVIDIA Grace |

Com 8 GPUs, são pelo menos 48 núcleos físicos. Os DGX citados acima usam 112. A margem extra é útil quando o servidor também faz pré-processamento pesado (imagens e vídeo para visão computacional, por exemplo), roda o banco vetorial do RAG ou hospeda vários serviços em contêineres. A comparação entre as duas famílias de processadores de servidor está em [Xeon 6 ou AMD EPYC: qual processador para servidor](https://blog.tyar.com.br/xeon-6-ou-amd-epyc-qual-processador-para-servidor/).

Uma observação sobre inferência em CPU: rodar o modelo inteiro sem GPU é outro problema, com outra conta de memória e largura de banda, tratado em [LLM em CPU sem GPU: quando vale a pena](https://blog.tyar.com.br/llm-em-cpu-sem-gpu-quando-vale-a-pena/).

## Como o PCIe e o NUMA afetam o desempenho?

Em servidores com GPUs PCIe, a topologia interna pesa tanto quanto a quantidade de núcleos. O guia da NVIDIA recomenda:

- **Slot certo para cada GPU:** RTX PRO 6000 e H200 NVL em PCIe Gen5 x16 ou superior; L40S em PCIe Gen4 x16 ou superior.
- **Equilíbrio entre soquetes:** GPUs distribuídas igualmente entre os soquetes e as raízes PCIe.
- **Proximidade:** placas de rede e NVMe sob o mesmo switch PCIe ou complexo raiz que as GPUs que vão usá-los.
- **Switch PCIe:** switches Gen5 são recomendados, mas opcionais em servidores de inferência de menor custo; com uma ou duas GPUs por soquete, dependendo das linhas PCIe da CPU, o switch pode não ser necessário.

Na prática, isso significa evitar que uma GPU ligada ao soquete 0 leia dados de um NVMe ou de uma placa de rede ligada ao soquete 1, cruzando o barramento entre processadores. Em servidores HGX com GPUs SXM a comunicação entre GPUs passa pelo NVLink, mas a ligação com CPU, rede e storage continua sendo PCIe; a diferença entre os formatos está em [GPU PCIe ou SXM: HGX e NVLink no servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

## E rede e storage local?

O mesmo guia completa a configuração com:

- **Storage local:** um NVMe por soquete de CPU, com no mínimo 1 TB.
- **Rede:** no mínimo 200 Gb/s para inferência distribuída em vários nós, e até 400 Gb/s por GPU.

Como referência, os DGX H100/H200 e B200 usam 2 SSDs M.2 de 1,92 TB em RAID 1 para o sistema e 8 SSDs U.2 de 3,84 TB em RAID 0 como cache de dados, além de 8 portas de 400 Gb/s para o cluster. O dimensionamento de placas de rede por GPU está em [rede para servidor de IA: NICs e banda por GPU](https://blog.tyar.com.br/rede-para-servidor-de-ia-nics-e-banda-por-gpu/), e o de capacidade e desempenho de disco em [storage para IA: como dimensionar](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).

## Exemplos de dimensionamento

Aplicando os mínimos do guia da NVIDIA (2x a VRAM em RAM, 6 núcleos por GPU). A coluna "configuração prática" arredonda para cima, pensando em canais de memória completos e margem para os serviços do host.

| Cenário | GPUs | VRAM total | RAM mínima | Núcleos mínimos | Configuração prática |
|---|---|---|---|---|---|
| Piloto de chatbot ou RAG | 2x RTX PRO 6000 (96 GB) | 192 GB | 384 GB | 12 | 2 soquetes, 32+ núcleos, 512 GB |
| Inferência departamental | 4x L40S (48 GB) | 192 GB | 384 GB | 24 | 2 soquetes, 32+ núcleos, 512 GB |
| Inferência corporativa ou fine-tuning | 4x RTX PRO 6000 (96 GB) | 384 GB | 768 GB | 24 | 2 soquetes, 48+ núcleos, 1 TB |
| Modelos grandes, vários usuários | 4x H200 NVL (141 GB) | 564 GB | 1.128 GB | 24 | 2 soquetes, 48+ núcleos, 1,5 TB ou mais |
| Servidor de 8 GPUs | 8x H200 NVL (141 GB) | 1.128 GB | 2.256 GB | 48 | 2 soquetes, 64+ núcleos, 2 a 3 TB |

A quantidade e o modelo de GPU vêm antes desta conta; o método para escolher as GPUs pelo tamanho do modelo está em [como dimensionar GPU em um servidor para IA on-premise](https://blog.tyar.com.br/servidor-para-ia-on-premise-como-dimensionar-gpu/). Para um piloto com uma ou duas GPUs, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) segue a mesma lógica de RAM e núcleos por GPU, em formato de torre.

## Erros comuns

- **Comprar GPUs de ponta com a RAM do servidor anterior.** Um servidor de 256 GB recebendo quatro GPUs de 96 GB fica com menos de um terço da RAM recomendada.
- **Ocupar só parte dos canais de memória.** A capacidade bate, mas a largura de banda cai; o guia da NVIDIA pede distribuição igual entre soquetes e canais.
- **Escolher CPU pelo menor número de núcleos.** Abaixo de 6 núcleos por GPU, o pré-processamento e o carregamento de dados viram gargalo, principalmente em fine-tuning e visão computacional.
- **Ignorar a geração do PCIe.** Uma GPU Gen5 em slot Gen4 ou com menos linhas perde banda para carregar modelos e dados.
- **Desequilibrar a topologia.** Todas as GPUs em um soquete e a rede no outro obriga o tráfego a atravessar o barramento entre CPUs.
- **Contar com o offload para a RAM como solução definitiva.** Usar a RAM como extensão da VRAM ajuda a testar um modelo maior, mas reduz o desempenho; em produção, o modelo deve caber na memória das GPUs.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations para IA, com mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues. Dimensionamos o conjunto completo, e não só as GPUs: processador, memória balanceada por canal, topologia PCIe, rede e storage, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e a linha de [servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – NVIDIA-Certified Systems Configuration Guide](https://docs.nvidia.com/certification-programs/nvidia-certified-configuration-guide/)
- [NVIDIA – Introduction to NVIDIA DGX B200 Systems](https://docs.nvidia.com/dgx/dgxb200-user-guide/introduction-to-dgxb200.html)
- [NVIDIA – Introduction to NVIDIA DGX H100/H200 Systems](https://docs.nvidia.com/dgx/dgxh100-user-guide/introduction-to-dgxh100.html)
- [vLLM – Engine Arguments](https://docs.vllm.ai/en/v0.8.5/serving/engine_args.html)
