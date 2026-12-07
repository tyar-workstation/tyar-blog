---
title: "Teste de aceitação de servidor de IA: burn-in e validação de GPU"
slug: "teste-de-aceitacao-servidor-de-ia-burn-in-gpu"
description: "Como fazer o teste de aceitação de um servidor de IA: níveis do dcgmi diag, nvbandwidth, NCCL tests e carga real, com checklist e critérios de aprovação."
date: "2026-12-07"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["teste de aceitação", "burn-in de GPU", "dcgmi diag", "NCCL tests", "nvbandwidth", "busbw", "servidor de IA"]
focus_keyword: "teste de aceitação de servidor de IA"
link_terms: ["teste de aceitação de servidor de IA", "burn-in de GPU", "NCCL tests", "nvbandwidth"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanto tempo leva o teste de aceitação de um servidor com 8 GPUs?"
    a: "Só o diagnóstico DCGM em nível 4 leva menos de 2,25 horas em um sistema Hopper de 8 GPUs, segundo a NVIDIA. Somando NCCL tests, nvbandwidth e um teste de carga com o modelo real, reserve de meio dia a um dia por servidor."
  - q: "Qual a diferença entre algbw e busbw no NCCL tests?"
    a: "O algbw é o tamanho dos dados dividido pelo tempo. O busbw aplica um fator de correção (2*(n-1)/n no AllReduce) para refletir a velocidade do gargalo de hardware, como NVLink, PCIe ou rede, e por isso é o número a comparar com a referência do fabricante."
  - q: "O dcgmi diag substitui o teste com a aplicação real?"
    a: "Não. Ele valida hardware, memória, PCIe, NVLink e energia. Desempenho de inferência ou treino depende também de driver, software e configuração, então o aceite deve terminar com um teste de carga usando o modelo e o motor de inferência que vão para produção."
  - q: "Quando repetir o teste de aceitação?"
    a: "Depois de qualquer troca de GPU, placa-mãe, fonte ou cabo de rede, após atualização de driver ou firmware e quando aparecerem erros Xid. A NVIDIA indica o nível 1 como verificação de prontidão e os níveis 3 e 4 para análise após falhas."
---

# Teste de aceitação de servidor de IA: burn-in e validação de GPU

O teste de aceitação de servidor de IA é a bateria de testes que comprova, antes da entrada em produção, que GPUs, memória, PCIe, NVLink, rede e energia entregam o que foi contratado. Na prática, ele combina o diagnóstico longo do NVIDIA DCGM (`dcgmi diag -r 3` ou `-r 4`), medições de banda com nvbandwidth e NCCL tests e um teste de carga com o modelo real. Feito na entrega, ele separa defeito de fábrica de problema de configuração enquanto a garantia ainda é simples de acionar.

Este artigo detalha um dos capítulos do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- O DCGM tem quatro níveis de diagnóstico; em sistemas Hopper, o nível 3 leva menos de 35 minutos e o nível 4 menos de 2,25 horas com 8 GPUs.
- Os níveis 3 e 4 já incluem estresse de GPU, teste de potência, PCIe/NVLink, nvbandwidth e NCCL tests; o nível 4 acrescenta memtest e teste de pulso na fonte.
- No NCCL tests, compare o **busbw** (não o algbw) com a referência do fabricante.
- Feche o aceite com um teste de carga do modelo real e guarde os resultados como linha de base.
- Repita o teste após troca de peça, atualização de driver ou firmware.

## Por que fazer teste de aceitação em um servidor de IA?

Um servidor com 4 ou 8 GPUs concentra a maior parte do investimento em poucos componentes que trabalham perto do limite térmico e elétrico. Defeitos comuns de entrega, como uma GPU negociando PCIe com menos lanes, um cabo NVLink ou de rede mal encaixado, memória com linhas a remapear ou uma fonte que não segura picos, nem sempre aparecem no primeiro boot. Eles surgem depois, sob carga, como lentidão difícil de diagnosticar ou como erros Xid no meio de um treino.

O teste de aceitação resolve isso de três formas: valida o hardware sob estresse controlado, mede o desempenho de interconexão contra uma referência e cria a linha de base que o [monitoramento de GPU com DCGM e Prometheus](https://blog.tyar.com.br/monitoramento-de-gpu-servidor-de-ia-dcgm-prometheus/) vai usar depois. Também dá argumento objetivo para acionar a garantia; vale alinhar antes o nível de atendimento, tema de [garantia de servidor NBD ou 4 horas](https://blog.tyar.com.br/garantia-de-servidor-nbd-ou-4-horas-qual-contratar/).

## Etapa 1: o que o dcgmi diag testa em cada nível?

O DCGM Diagnostics é a ferramenta oficial da NVIDIA para avaliar a prontidão de GPUs de datacenter. Cada nível inclui todos os testes dos níveis anteriores:

| Nível | Testes incluídos | Duração (Hopper, 4 GPUs) | Duração (Hopper, 8 GPUs) |
|---|---|---|---|
| `-r 1` (rápido) | software (driver, CUDA, NVML, páginas e linhas de memória pendentes) | < 2,5 segundos | < 2,5 segundos |
| `-r 2` (médio) | + pcie (PCIe e NVLink), memory, memory_bandwidth | < 2,5 minutos | < 10,5 minutos |
| `-r 3` (longo) | + diagnostic, targeted_stress, targeted_power, nvbandwidth, nccl_tests | < 10 minutos | < 35 minutos |
| `-r 4` (estendido) | + memtest e pulse test | < 45 minutos | < 2,25 horas |

O que cada teste verifica:

- **software:** reprova se há páginas de memória pendentes de retirada, remapeamentos de linha pendentes ou com falha, driver nouveau carregado ou outros processos gráficos nas GPUs.
- **pcie:** mede banda e latência host↔GPU e entre GPUs (por NVLink quando disponível), verifica a correção do P2P e conta retransmissões (replays) no barramento. Os parâmetros aceitam limites mínimos de banda, geração e largura de link, o que permite reprovar uma GPU que subiu em x8 em vez de x16.
- **diagnostic:** multiplicações de matrizes grandes enquanto copia dados pela memória da GPU; falha com erros de memória irrecuperáveis, violações de temperatura ou Xid.
- **targeted_stress e targeted_power:** sustentam carga de cálculo e mantêm a GPU perto do TDP, expondo limitação térmica ou elétrica.
- **memtest:** padrões de teste de memória mais longos (nível 4).
- **pulse test:** gera picos de corrente para verificar se a fonte aguenta mudanças bruscas de carga (nível 4).

A própria documentação posiciona o nível 1 como verificação de prontidão, o nível 2 como checagem após uma falha e os níveis 3 e 4 como diagnóstico aprofundado. Para aceitar um servidor novo, use o nível 4 se a janela permitir, ou no mínimo o nível 3. Os logs ficam em `/var/log/nvidia-dcgm/nvvs.log`; arquive-os junto com o número de série do equipamento.

## Etapa 2: como medir banda com nvbandwidth e NCCL tests?

O diagnóstico do DCGM diz se o hardware passa ou falha. As duas ferramentas abaixo dizem **quanto** ele entrega, o que importa para comparar com a especificação.

### nvbandwidth: host↔GPU e GPU↔GPU

O nvbandwidth mede a banda de cópias de memória entre CPU e GPUs e entre pares de GPUs, usando os copy engines (APIs memcpy) ou kernels nos SMs. A saída é uma matriz por par, o que facilita achar a GPU fora do padrão: se uma coluna mostra metade da banda das outras, investigue slot, riser ou configuração de BIOS. O projeto recomenda manter o buffer padrão de 512 MiB para medir pico, já que buffers menores subestimam a vazão.

Esse teste é especialmente útil para confirmar a topologia escolhida na compra. Em servidores com GPUs PCIe, a banda entre placas passa pelo switch PCIe ou pela CPU; em plataformas HGX, pelo NVLink. A diferença entre os dois desenhos está em [GPU PCIe ou SXM no servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

### NCCL tests: a comunicação coletiva

Treino distribuído e inferência com tensor parallelism dependem de operações coletivas como AllReduce. O `all_reduce_perf` do NCCL tests mede isso e devolve duas colunas:

| Métrica | Fórmula | Para que serve |
|---|---|---|
| algbw | tamanho / tempo | Banda percebida pela aplicação |
| busbw | algbw × 2(n−1)/n no AllReduce | Velocidade do gargalo de hardware (NVLink, PCIe ou rede); comparável com o pico do hardware independentemente do número de GPUs |

Use mensagens grandes (centenas de MB a alguns GB) para avaliar banda; mensagens pequenas medem latência. Compare o busbw com a referência publicada pelo fabricante do sistema para a mesma topologia. Em clusters, rode também entre nós: um link de rede com problema aparece como busbw bem abaixo dos demais pares. O dimensionamento dessa camada está em [rede para servidor de IA: NICs e banda por GPU](https://blog.tyar.com.br/rede-para-servidor-de-ia-nics-e-banda-por-gpu/).

## Etapa 3: teste de carga com o modelo real

Hardware aprovado não garante desempenho na aplicação. A última etapa roda o modelo e o motor de inferência (ou o script de treino) que vão para produção, com concorrência próxima do pico esperado, durante pelo menos algumas horas. Registre tempo até o primeiro token, tokens por segundo e uso do KV cache, seguindo o método de [benchmark de LLM com TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/).

Durante essa carga, acompanhe temperatura, clock dos SMs e consumo. Clock caindo enquanto a temperatura sobe indica refrigeração ou fornecimento de energia aquém da carga, e o problema costuma estar no rack, não no servidor; os parâmetros de projeto estão em [energia e refrigeração para servidor com GPU](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/).

## Exemplo prático: aceite de um servidor com 8 GPUs

| Etapa | Ferramenta | Tempo estimado | Critério de aprovação |
|---|---|---|---|
| Inventário | `nvidia-smi`, `lspci` | 15 min | Modelos, VRAM, versões de driver e firmware conforme o pedido; todas as GPUs no link PCIe esperado |
| Diagnóstico completo | `dcgmi diag -r 4` | < 2,25 h (Hopper) | Todos os testes em PASS, sem Xid novo |
| Banda local | nvbandwidth | 15–30 min | Nenhum par de GPUs ou GPU↔host fora do padrão dos demais |
| Comunicação coletiva | `all_reduce_perf` | 15–30 min | busbw dentro da referência do fabricante para a topologia |
| Carga real | Modelo + vLLM ou script de treino | 4–8 h | Metas de latência e vazão atingidas, clocks estáveis |
| Registro | Relatório + logs | 30 min | Linha de base arquivada por número de série |

Para equipes que validam o modelo antes de comprar o servidor, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) permite fazer a etapa de carga real em pequena escala e chegar ao aceite do servidor já com metas de latência definidas.

## Erros comuns

- **Aceitar só com o `nvidia-smi`.** Ele mostra que as GPUs foram detectadas, não que aguentam carga sustentada.
- **Rodar apenas o nível 1 ou 2 do DCGM.** Estresse, potência e NCCL só entram a partir do nível 3.
- **Olhar o algbw em vez do busbw.** O algbw muda com o número de GPUs e não é comparável com a especificação do hardware.
- **Testar em bancada e instalar em outro rack.** O teste de potência e a carga real precisam rodar na infraestrutura elétrica e térmica definitiva.
- **Não guardar a linha de base.** Sem os números da entrega, não dá para provar degradação meses depois.
- **Não repetir após manutenção.** Troca de GPU, cabo ou atualização de firmware pede novo diagnóstico.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores com GPU para IA, com consultoria desde o primeiro contato para definir configuração, topologia e critérios de entrega. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas e suporte pós-venda.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – DCGM Diagnostics](https://docs.nvidia.com/datacenter/dcgm/latest/user-guide/dcgm-diagnostics.html)
- [NVIDIA – dcgmi diag (referência de linha de comando)](https://docs.nvidia.com/datacenter/dcgm/latest/reference/command-line-reference/dcgmi/dcgmi-diag.html)
- [NVIDIA – DCGM PCIe GPU Bandwidth Plugin](https://docs.nvidia.com/datacenter/dcgm/latest/user-guide/diag-pcie-plugin.html)
- [NVIDIA – nvbandwidth (GitHub)](https://github.com/NVIDIA/nvbandwidth)
- [NVIDIA – NCCL tests (GitHub)](https://github.com/NVIDIA/nccl-tests)
- [NVIDIA – NCCL tests: Performance (algbw e busbw)](https://github.com/NVIDIA/nccl-tests/blob/master/doc/PERFORMANCE.md)
