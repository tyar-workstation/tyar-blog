---
title: "Geração de vídeo com IA on-premise: qual hardware usar"
slug: "geracao-de-video-com-ia-on-premise-hardware"
description: "Quanta VRAM e qual GPU rodar Wan 2.2, HunyuanVideo 1.5 e LTX-2 na empresa: requisitos oficiais, tempos de geração e como dimensionar o servidor."
date: "2026-12-18"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["geração de vídeo com IA", "Wan 2.2", "HunyuanVideo 1.5", "LTX-2", "VRAM", "ComfyUI", "IA generativa on-premise"]
focus_keyword: "geração de vídeo com IA on-premise"
link_terms: ["geração de vídeo com IA", "Wan 2.2", "HunyuanVideo", "texto para vídeo"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Quanta VRAM preciso para gerar vídeo com IA localmente?"
    a: "Depende do modelo. O Wan 2.2 TI2V-5B pede pelo menos 24 GB de VRAM com offload, e o HunyuanVideo 1.5 roda a partir de 14 GB com offload ativado. Para rodar sem offload, o próprio Wan 2.2 TI2V-5B pede 80 GB, e modelos maiores, como o Wan 2.2 A14B (27 bilhões de parâmetros no total), pedem GPUs de alta memória ou várias GPUs."
  - q: "Quanto tempo leva para gerar um vídeo de 5 segundos em 720p?"
    a: "Segundo a Wan-AI, o Wan 2.2 TI2V-5B gera um vídeo de 5 segundos em 720p em menos de 9 minutos numa única GPU de consumo. Modelos destilados, como a versão step-distilled do HunyuanVideo 1.5 em 480p, ficam em torno de 75 segundos numa RTX 4090."
  - q: "Geração de vídeo com IA precisa de várias GPUs?"
    a: "Não para começar: uma GPU com bastante VRAM roda os modelos abertos atuais. Várias GPUs servem para reduzir o tempo por vídeo ou atender vários usuários; o Wan 2.2 já traz suporte a FSDP e DeepSpeed Ulysses para dividir a inferência em até 8 GPUs."
  - q: "Workstation ou servidor para gerar vídeo com IA?"
    a: "Uma workstation com uma GPU de 32 a 96 GB atende um artista ou uma pequena equipe. Quando a fila de geração cresce ou vários usuários compartilham o recurso, um servidor com várias GPUs e storage NVMe compartilhado é mais adequado."
---

# Geração de vídeo com IA on-premise: qual hardware usar

Para gerar vídeo com IA on-premise, o fator que mais pesa é a VRAM da GPU: os modelos abertos atuais pedem de 14 GB (HunyuanVideo 1.5 com offload) a 24 GB (Wan 2.2 TI2V-5B com offload) para funcionar, e 80 GB ou mais para rodar os modelos maiores sem descarregar pesos para a RAM. Uma workstation com uma GPU profissional de alta memória atende um estúdio pequeno; filas grandes ou vários usuários pedem um servidor com várias GPUs.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **VRAM é o gargalo:** o Wan 2.2 TI2V-5B exige pelo menos 24 GB com offload; o HunyuanVideo 1.5 (8,3 bilhões de parâmetros) roda a partir de 14 GB com offload.
- **Tempo de geração é alto:** a Wan-AI informa menos de 9 minutos para 5 segundos em 720p numa GPU de consumo; versões destiladas reduzem bastante esse tempo.
- **Offload economiza VRAM, mas custa tempo:** com mais memória na GPU, os pesos ficam residentes e a geração fica mais rápida.
- **Várias GPUs aceleram cada vídeo** (FSDP e sequence parallel) ou atendem mais usuários em paralelo.
- **Storage e RAM importam:** só o checkpoint do LTX-2.5 tem cerca de 66 GiB para baixar.

## Por que gerar vídeo com IA dentro da empresa?

Agências, produtoras, departamentos de marketing, museus e indústrias que fazem treinamento em vídeo já usam texto-para-vídeo e imagem-para-vídeo em storyboards, animações de produto e conteúdo para redes. Rodar on-premise faz sentido quando:

- o material de entrada é confidencial (produto não lançado, imagem de cliente, dados de projeto);
- o volume de gerações torna o custo por segundo de vídeo em serviços na nuvem difícil de prever;
- a equipe quer controle total do fluxo (ComfyUI, LoRAs próprias, modelos fixos por versão).

A lógica é a mesma da [geração de imagens com IA on-premise com Flux](https://blog.tyar.com.br/geracao-de-imagens-com-ia-on-premise-hardware-flux/), só que com uma diferença de escala: um vídeo de 5 segundos a 24 fps tem cerca de 120 quadros, e o modelo processa todos eles juntos no espaço latente. Isso multiplica a memória de ativação e o tempo de cálculo.

## Quanta VRAM cada modelo aberto pede?

A tabela reúne o que os próprios desenvolvedores publicam. Os números de "pesos em BF16" são uma estimativa nossa (2 bytes por parâmetro) e não incluem codificador de texto, VAE nem ativações.

| Modelo | Parâmetros | Resolução nativa | Requisito publicado | Pesos em BF16 (estimativa) |
|---|---|---|---|---|
| Wan 2.2 TI2V-5B | 5 bi | 720p a 24 fps (1280×704) | ≥ 24 GB com offload; ≥ 80 GB sem offload | ~10 GB |
| Wan 2.2 T2V/I2V-A14B | MoE, 27 bi no total, 14 bi ativos | 480p e 720p | Mínimo não informado; exemplos oficiais com 8 GPUs (FSDP + Ulysses) | ~54 GB |
| HunyuanVideo 1.5 | 8,3 bi | 480p e 720p, super-resolução até 1080p | ≥ 14 GB com offload | ~17 GB |
| LTX-2.5 (Lightricks) | 22 bi (checkpoint "22b") | até 1024×1536 a 24 fps, com áudio sincronizado | Não informado no README; download de ~66 GiB | ~44 GB |

Três leituras práticas:

1. **"Roda em 24 GB" quase sempre significa "roda com offload".** Parte do modelo fica na RAM do sistema e vai para a GPU sob demanda. Funciona, mas o tempo por vídeo sobe.
2. **Modelos MoE, como o Wan 2.2 A14B, ativam 14 bilhões de parâmetros por passo, mas os dois especialistas precisam estar disponíveis.** Para memória, conta o total.
3. **Quantização ajuda.** O LTX-2 oferece modos FP8 (`fp8-cast` e `fp8-scaled-mm`, este para Hopper ou mais nova), e a NVIDIA informa que a versão NVFP8 do modelo no ComfyUI é cerca de 30% menor e até 2x mais rápida em GPUs RTX. A lógica é a mesma da [quantização FP8 e INT4 em LLMs](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/): menos bytes por peso, menos VRAM, com alguma perda de qualidade a validar.

## Quanto tempo leva para gerar um vídeo?

Os números abaixo vêm dos desenvolvedores, em hardware diferente; servem como ordem de grandeza, não como comparação direta entre modelos.

| Cenário publicado | Resultado |
|---|---|
| Wan 2.2 TI2V-5B, 5 s em 720p, uma GPU de consumo | menos de 9 minutos |
| HunyuanVideo 1.5 I2V step-distilled, 480p, 8 ou 12 passos, RTX 4090 | em torno de 75 segundos (redução de 75% no tempo total) |
| HunyuanVideo 1.5 com atenção esparsa, 10 s em 720p | 1,87x mais rápido que FlashAttention-3 (exige GPU da série H) |
| LTX-2 em pipeline destilado | 8 passos no 1º estágio e 4 no 2º |

Na prática, o tempo cresce com resolução, duração, número de passos e uso de offload. Para uma produtora que gera dezenas de variações por dia, a diferença entre 9 minutos e 1 minuto por clipe define se uma GPU basta ou se é preciso um servidor.

## Como dimensionar o hardware para vídeo com IA

### 1 usuário ou equipe pequena: workstation

Uma workstation com uma GPU de 32 a 96 GB cobre os modelos abertos atuais. Com 96 GB, como na RTX PRO 6000 Blackwell, os modelos de 5 a 22 bilhões de parâmetros ficam residentes em BF16 ou FP8 sem offload. A escolha entre as versões Workstation, Max-Q e Server Edition está no nosso comparativo da [RTX PRO 6000 Max-Q ou Server Edition](https://blog.tyar.com.br/rtx-pro-6000-workstation-max-q-ou-server-edition/).

Complete com:

- **RAM do sistema:** pelo menos o dobro do tamanho dos modelos que você carrega, porque o offload e o carregamento de checkpoints usam a RAM; 128 GB é um ponto de partida razoável para quem alterna modelos.
- **SSD NVMe de 2 a 4 TB:** checkpoints de 30 a 70 GB, LoRAs e cache do ComfyUI enchem disco rápido.
- **CPU com bom clock:** pré e pós-processamento (decodificação de vídeo, encode final) ainda passam pela CPU.

Se você quer uma configuração fechada para esse perfil, a Tyar monta [workstation para IA generativa sob medida](https://workstations.tyar.com.br/) com orçamento em um dia útil.

### Vários usuários ou fila de produção: servidor com várias GPUs

Quando o estúdio inteiro gera vídeos, o servidor com 4 ou 8 GPUs permite duas estratégias:

- **Uma GPU por job:** cada GPU atende uma fila (ComfyUI com um worker por GPU). Maximiza o número de vídeos por hora.
- **Várias GPUs por vídeo:** o Wan 2.2 já traz exemplos com `torchrun --nproc_per_node=8` usando FSDP e DeepSpeed Ulysses para dividir a inferência entre 8 GPUs. Reduz o tempo de cada clipe, útil em pré-visualização com cliente.

Nesse porte, entram também [storage dimensionado para IA](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/) (checkpoints, datasets de LoRA e os próprios vídeos gerados) e o cálculo de energia e refrigeração do rack.

### Exemplo prático

Uma agência quer que 4 motion designers gerem variações de 5 segundos em 720p. Com um modelo de 5 bilhões de parâmetros e geração na casa dos minutos por clipe, uma única GPU vira fila logo nas primeiras horas. Duas configurações possíveis:

| Opção | Configuração | Quando faz sentido |
|---|---|---|
| A | 4 workstations, cada uma com GPU de 32 GB ou mais | Cada designer tem autonomia; uso local junto com After Effects, DaVinci etc. |
| B | 1 servidor com 4 GPUs de 96 GB + estações leves | Fila centralizada, modelos maiores sem offload, gestão única |

A opção B costuma ganhar quando a equipe quer usar modelos maiores (A14B, LTX-2.5) e compartilhar LoRAs treinadas internamente.

## Comprar ou usar GPU na nuvem?

Para testes e picos ocasionais, alugar GPU por hora é prático. Para produção diária, o uso contínuo muda a conta: o mesmo raciocínio do nosso comparativo de [GPU na nuvem ou servidor próprio para IA](https://blog.tyar.com.br/gpu-na-nuvem-ou-servidor-proprio-para-ia-tco/) vale aqui, com o agravante de que vídeo gera arquivos grandes, que somam custo de transferência e armazenamento na nuvem.

## Erros comuns

- **Comprar pela VRAM mínima do README.** O "roda em 24 GB" vale com offload e configurações reduzidas; em produção, a sobra de memória é o que mantém o tempo previsível.
- **Ignorar a RAM do sistema.** Com offload, pouca RAM faz o sistema paginar para disco e a geração trava.
- **Esquecer o disco.** Um único checkpoint pode passar de 60 GB; com várias versões e LoRAs, 1 TB acaba rápido.
- **Comparar tempos de fontes diferentes.** Cada fabricante mede com GPU, passos e resolução próprios.
- **Usar GPU de consumo em servidor 24/7.** Placas de consumo não foram projetadas para fluxo de ar de rack nem para carga contínua; para servidor, prefira versões de data center ou Server Edition.

## Como a Tyar pode ajudar

A Tyar projeta, configura e entrega workstations e servidores com GPU para IA generativa, com consultoria desde o primeiro contato para dimensionar VRAM, RAM, storage e energia de acordo com os modelos e o volume de vídeos da sua equipe. Veja as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [Workstations](https://tyar.com.br/produtos/workstations).

---

**Fontes:**

- [Wan-AI — Wan2.2-TI2V-5B (Hugging Face)](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)
- [Tencent — HunyuanVideo-1.5 (Hugging Face)](https://huggingface.co/tencent/HunyuanVideo-1.5)
- [HunyuanVideo 1.5 Technical Report (arXiv)](https://arxiv.org/html/2511.18870v2)
- [Lightricks — LTX-2 (GitHub)](https://github.com/Lightricks/LTX-2)
- [NVIDIA — Como usar o LTX-2 no ComfyUI](https://www.nvidia.com/pt-br/geforce/news/rtx-ai-video-generation-guide/)
