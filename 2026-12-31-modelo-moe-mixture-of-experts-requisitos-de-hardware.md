---
title: "Modelo MoE (Mixture of Experts): quanto de GPU e RAM precisa"
slug: "modelo-moe-mixture-of-experts-requisitos-de-hardware"
description: "Modelo MoE: por que a VRAM depende dos parâmetros totais e a velocidade dos ativos, quando usar offload de experts para a CPU e como dimensionar."
date: "2026-12-31"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["mixture of experts", "modelo MoE", "offload de experts", "n-cpu-moe", "gpt-oss-120b", "Qwen3-235B-A22B", "DeepSeek-V3"]
focus_keyword: "modelo MoE requisitos de hardware"
link_terms: ["mixture of experts", "modelo MoE", "offload de experts para CPU", "parâmetros ativos"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Um modelo MoE precisa de menos VRAM que um modelo denso do mesmo tamanho?"
    a: "Não. Todos os experts precisam estar carregados em algum lugar, então a memória total é calculada pelos parâmetros totais. O que cai é o cálculo e a leitura de memória por token, que dependem só dos parâmetros ativos."
  - q: "Dá para rodar o gpt-oss-120b em uma GPU de 24 ou 32 GB?"
    a: "Sim, com offload dos experts para a RAM do sistema no llama.cpp (--n-cpu-moe). Em testes publicados, uma RTX 5090 gerou cerca de 9,6 tokens/s assim, contra 3,4 tokens/s com a divisão tradicional por camadas. Serve para poucos usuários, não para produção com muita concorrência."
  - q: "O que mais importa no offload de experts para CPU?"
    a: "A largura de banda da memória RAM do sistema, porque os pesos dos experts são lidos da DDR4 ou DDR5 a cada token. Mais canais de memória e memória mais rápida aumentam diretamente a velocidade de geração."
  - q: "Quando um modelo MoE exige servidor com várias GPUs?"
    a: "Quando os pesos totais, somados ao KV cache, não cabem na VRAM de uma GPU e a aplicação precisa de vazão para muitos usuários. O DeepSeek-V3, com 671B parâmetros em FP8, ocupa cerca de 671 GB só de pesos, o que pede um servidor de 8 GPUs com bastante HBM."
---

# Modelo MoE (Mixture of Experts): quanto de GPU e RAM precisa

Um modelo MoE (Mixture of Experts) precisa de memória para **todos** os seus parâmetros, mas só calcula com uma pequena parte deles a cada token. Na prática, a VRAM (ou VRAM + RAM) é dimensionada pelos parâmetros totais, e a velocidade de geração depende dos parâmetros ativos. Por isso um MoE de 120B pode ser rápido como um modelo de 5B, desde que você tenha onde guardar os 120B.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- **Memória = parâmetros totais.** O gpt-oss-120b tem 117B parâmetros; o Qwen3-235B-A22B, 235B; o DeepSeek-V3, 671B. Todos precisam estar carregados.
- **Velocidade = parâmetros ativos.** São 5,1B, 22B e 37B por token, respectivamente, e isso define quanto cálculo e leitura de memória cada token exige.
- **Offload de experts para a CPU** (llama.cpp `--cpu-moe` / `--n-cpu-moe`) deixa atenção e KV cache na GPU e os experts na RAM. Em teste publicado, a RTX 5090 passou de 3,4 para 9,6 tokens/s no gpt-oss-120b.
- Para **produção com muitos usuários**, o caminho continua sendo colocar o modelo inteiro na VRAM, em uma ou várias GPUs.

## O que é um modelo MoE e por que ele muda o dimensionamento?

Num modelo denso, todos os pesos participam do cálculo de cada token. Num modelo MoE, as camadas feed-forward são divididas em vários "experts", e um roteador escolhe poucos deles para cada token. O Qwen3-235B-A22B, por exemplo, tem 128 experts e ativa 8 por token, o que dá 22B de 235B parâmetros (cerca de 9,4%) usados a cada passo.

Isso cria uma separação que não existe em modelos densos:

| O que você está dimensionando | Depende de | Exemplo: Qwen3-235B-A22B |
|---|---|---|
| Memória para os pesos | Parâmetros **totais** | 235B |
| Cálculo e leitura de memória por token | Parâmetros **ativos** | 22B |
| KV cache | Arquitetura da atenção, contexto e usuários simultâneos | Igual a um modelo denso com a mesma atenção |

A consequência prática: um MoE "grande" costuma gerar texto bem mais rápido que um modelo denso do mesmo tamanho, mas não economiza memória. Quem compra GPU olhando só para os parâmetros ativos fica sem VRAM.

## Quanto de memória ocupam os principais modelos MoE?

A conta base é parâmetros totais × bytes por parâmetro (1 byte em FP8, cerca de 0,5 byte em 4 bits), mais uma folga para KV cache e buffers. Os números de parâmetros abaixo vêm das fichas oficiais dos modelos; a memória dos pesos é cálculo direto.

| Modelo | Parâmetros totais | Ativos por token | Precisão de referência | Memória aproximada só dos pesos |
|---|---|---|---|---|
| gpt-oss-20b | 21B | 3,6B | MXFP4 nos experts | Roda em 16 GB (segundo a OpenAI) |
| gpt-oss-120b | 117B | 5,1B | MXFP4 nos experts | Cabe em uma GPU de 80 GB (segundo a OpenAI) |
| Qwen3-235B-A22B | 235B | 22B | FP8 / 4 bits | ~235 GB em FP8; ~118 GB em 4 bits |
| DeepSeek-V3 | 671B | 37B | FP8 nativo | ~671 GB em FP8 |

Para os detalhes de cada família, veja os [requisitos de hardware do gpt-oss, Qwen3 e DeepSeek](https://blog.tyar.com.br/gpt-oss-qwen3-deepseek-requisitos-de-hardware/). Para entender como a precisão reduz a memória, vale o artigo sobre [quantização FP8 e INT4](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

O caso do DeepSeek-V3 mostra o limite: os próprios desenvolvedores treinaram o modelo em FP8 e distribuem só pesos FP8. São cerca de 671 GB de pesos, acima dos 640 GB de um servidor com 8 GPUs de 80 GB, antes mesmo de reservar espaço para o KV cache. É território de servidor de 8 GPUs com HBM maior ou de mais de um nó.

## O que é offload de experts para a CPU?

É a técnica que tornou os MoE populares fora do data center. Como só alguns experts são lidos por token, dá para deixar os experts na RAM do sistema e manter na GPU apenas o que é usado o tempo todo.

No llama.cpp, isso é feito com:

- `--cpu-moe` (ou `-ot "exps=CPU"`): todos os experts roteados vão para a CPU; o resto fica na GPU com `-ngl 999`.
- `--n-cpu-moe N`: manda para a CPU os experts das N camadas, contando a partir das camadas de numeração mais alta. As demais ficam na GPU.

Segundo o guia publicado no blog da Hugging Face, ficam na GPU a atenção, as camadas densas, o expert compartilhado (quando o modelo tem um), o KV cache e o buffer de cálculo. Os experts roteados ficam na CPU. Se você já usa o llama.cpp, o artigo [llama.cpp na empresa: GGUF e hardware](https://blog.tyar.com.br/llama-cpp-na-empresa-gguf-e-hardware/) explica o restante da configuração.

### Quanto isso acelera na prática?

O site Hardware Corner testou o gpt-oss-120b comparando a divisão tradicional por camadas com o offload de experts:

| Configuração | Método | Geração (tokens/s) | Processamento do prompt (tokens/s) |
|---|---|---|---|
| RTX 3090 24 GB + EPYC 7343 + 64 GB DDR4-3200 | Divisão por camadas (13 de 32 na GPU) | 0,90 | 42,5 |
| Mesmo sistema | `--n-cpu-moe` (27 camadas de experts na RAM) | 1,4 a 1,8 | 48,5 a 246 |
| RTX 5090 | Divisão por camadas | 3,4 | 82 a 446 |
| RTX 5090 | `--n-cpu-moe 21` | 8,1 a 9,6 | 85 a 448 |

O ganho na geração é de duas a quase três vezes com o mesmo hardware. Mas os números absolutos mostram o limite: 9 tokens/s atende um analista ou um teste de conceito, não um chatbot com dezenas de usuários.

### Qual é o gargalo do offload?

A memória do sistema. Os pesos dos experts são lidos da DDR4 ou DDR5 a cada token, então a largura de banda da RAM determina a velocidade de geração. Em servidores, isso significa preencher todos os canais de memória do processador e evitar que a leitura cruze sockets (o guia da Hugging Face alerta que o acesso entre sockets degrada o desempenho). O artigo sobre [CPU e memória RAM para servidor de IA](https://blog.tyar.com.br/cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar/) mostra como calcular canais e capacidade.

## Como dimensionar hardware para um modelo MoE?

Três perfis cobrem a maioria dos casos.

**1. Avaliação, P&D ou poucos usuários.** Uma GPU de 24 a 32 GB mais 128 GB ou mais de RAM rápida, com offload de experts. Roda modelos de 100B+ a velocidades de leitura humana, com baixo investimento. Uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com processador de muitos canais de memória é o formato mais comum.

**2. Produção departamental.** O modelo inteiro na VRAM de uma ou duas GPUs. O gpt-oss-120b em uma GPU de 80 GB ou mais, ou um MoE médio em duas GPUs de 96 GB, atende dezenas de usuários com motores como vLLM ou SGLang, sem a RAM do sistema no caminho crítico.

**3. Modelos de fronteira (200B a 700B).** Qwen3-235B, DeepSeek-V3 e similares pedem servidor de 4 a 8 GPUs de data center. Aqui entra o paralelismo de experts, que distribui os experts entre as GPUs; ele é explicado no artigo sobre [LLM em várias GPUs: tensor, pipeline e expert parallelism](https://blog.tyar.com.br/llm-em-varias-gpus-tensor-pipeline-expert-parallelism/). A interconexão entre GPUs (NVLink) passa a importar, porque os tokens trocam de GPU a cada camada.

| Perfil | Exemplo de modelo | Hardware típico | Usuários simultâneos |
|---|---|---|---|
| Avaliação / P&D | gpt-oss-120b com offload | 1 GPU 24–32 GB + RAM DDR5 em todos os canais | 1 a poucos |
| Departamental | gpt-oss-120b inteiro na VRAM | 1–2 GPUs de 80–96 GB | Dezenas |
| Fronteira | Qwen3-235B, DeepSeek-V3 | 4–8 GPUs com HBM e NVLink | Centenas |

## Erros comuns

- **Dimensionar a VRAM pelos parâmetros ativos.** "A22B" não significa 22 GB. Os 235B inteiros precisam estar em memória.
- **Esquecer o KV cache.** O offload libera VRAM dos experts, mas o KV cache continua na GPU e cresce com contexto e concorrência.
- **Comprar RAM lenta ou com canais vazios** para um servidor que vai depender de offload. Metade dos canais preenchidos significa, grosso modo, metade da banda disponível.
- **Levar uma prova de conceito com offload direto para produção.** O que funciona para uma pessoa a 9 tokens/s não escala para um departamento inteiro.
- **Ignorar a precisão nativa.** Modelos distribuídos em FP8 ou MXFP4 já vêm otimizados; reconverter para BF16 dobra ou quadruplica a memória sem ganho prático.

## Como a Tyar pode ajudar

A Tyar dimensiona e entrega desde workstations para testar modelos MoE com offload até servidores de 8 GPUs para rodar modelos de fronteira em produção. Com mais de 25 anos de experiência e mais de 3.600 projetos, a equipe ajuda a definir GPU, quantidade de RAM, canais de memória e rede de acordo com o modelo e o número de usuários. Conheça as soluções de [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e de [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [OpenAI gpt-oss-120b — ficha do modelo (Hugging Face)](https://huggingface.co/openai/gpt-oss-120b)
- [Performant local mixture-of-experts CPU inference with GPU acceleration in llama.cpp (Hugging Face)](https://huggingface.co/blog/Doctor-Shotgun/llamacpp-moe-offload-guide)
- [GPT-OSS 120B: Offloading MoE Layers to CPU Boosts RTX 3090 and 5090 Performance (Hardware Corner)](https://www.hardware-corner.net/guides/gpt-oss-offloading-moe-layers/)
- [Qwen3-235B-A22B — NVIDIA NIM](https://docs.api.nvidia.com/nim/reference/qwen-qwen3-235b-a22b)
- [Qwen3 235B-A22B Architecture (Sebastian Raschka)](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-235b-a22b.md)
- [DeepSeek-V3 — ficha do modelo (Hugging Face)](https://huggingface.co/deepseek-ai/DeepSeek-V3)
