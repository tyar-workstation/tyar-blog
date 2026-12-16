---
title: "Termo de referência para servidor de IA: como especificar"
slug: "termo-de-referencia-servidor-de-ia-como-especificar"
description: "Como escrever o termo de referência de um servidor de IA: VRAM, banda de memória, interconexão, energia, garantia e indicação de marca na Lei 14.133."
date: "2026-12-16"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["termo de referência", "licitação de servidor de IA", "Lei 14.133", "especificação técnica GPU", "H200 NVL", "RTX PRO 6000 Server Edition", "compras públicas de TI"]
focus_keyword: "termo de referência servidor de IA"
link_terms: ["termo de referência de servidor de IA", "especificação técnica de servidor com GPU", "licitação de servidor de IA"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Posso exigir uma GPU de marca e modelo específicos no termo de referência?"
    a: "Só com justificativa formal e dentro das hipóteses do art. 41, I, da Lei 14.133/2021, como padronização ou compatibilidade com plataformas já adotadas. Fora disso, descreva requisitos mensuráveis (VRAM, banda, precisão numérica, interconexão)."
  - q: "Quais números técnicos não podem faltar na especificação da GPU?"
    a: "Memória por GPU, banda de memória, desempenho na precisão que o modelo vai usar (FP8 ou FP4), tipo de interconexão entre GPUs, potência máxima (TDP) e suporte a particionamento como MIG, se houver vários usuários."
  - q: "Como comprovar que o servidor entregue atende ao termo de referência?"
    a: "Preveja no edital amostra ou prova de conceito quando justificável (art. 41, II) e um teste de aceitação com burn-in das GPUs, medição de desempenho de inferência e checagem de temperatura e consumo antes do recebimento definitivo."
  - q: "O termo de referência de um servidor de IA deve incluir energia e refrigeração?"
    a: "Sim. Um único H200 NVL ou RTX PRO 6000 Server Edition pode chegar a 600 W, então o documento precisa citar a potência máxima do sistema, a redundância das fontes e as condições do rack ou da sala onde ele será instalado."
---

# Termo de referência para servidor de IA: como especificar

Um bom termo de referência para servidor de IA descreve o que o equipamento precisa entregar (qual modelo roda, para quantos usuários, com que latência) e traduz isso em requisitos mensuráveis: memória e banda da GPU, precisão numérica, interconexão, CPU, RAM, armazenamento, rede, energia, garantia e testes de aceitação. Em compras públicas, a Lei 14.133/2021 permite indicar marca só em hipóteses justificadas e veda especificações excessivas, por isso a especificação precisa ser objetiva e rastreável até a necessidade.

Para a visão geral de GPU, rede, storage e energia, veja o [guia completo de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Comece pelo caso de uso (modelo, tamanho, usuários simultâneos, contexto) e só depois derive VRAM, banda e número de GPUs.
- Especifique GPU por métricas (memória, banda, TFLOPS na precisão usada, interconexão, TDP), não por nome comercial sem justificativa.
- Em licitação, indicar marca ou modelo exige justificativa formal e enquadramento no art. 41, I, da Lei 14.133/2021.
- Inclua energia, refrigeração, garantia, suporte e um teste de aceitação com critérios objetivos.
- Evite exigências que não se ligam à necessidade: elas restringem a competição e podem ser impugnadas.

## O que a Lei 14.133 exige de um termo de referência?

A lei define o termo de referência (art. 6º, XXIII) como o "documento necessário para a contratação de bens e serviços", que deve trazer, entre outros elementos, a definição do objeto (natureza, quantitativos, prazo) e os requisitos da contratação. Para compras, o art. 40, § 1º, I, acrescenta a "especificação do produto", observados "os requisitos de qualidade, rendimento, compatibilidade, durabilidade e segurança".

Três pontos pesam diretamente na compra de um servidor com GPU:

| Tema | O que a lei e o TCU dizem | Efeito prático no servidor de IA |
|---|---|---|
| Indicação de marca (art. 41, I) | Permitida "desde que formalmente justificado" em hipóteses como padronização, compatibilidade com plataformas já adotadas ou quando a marca facilita a compreensão do objeto | Citar "NVIDIA H200" só com justificativa; o mais seguro é descrever requisitos e aceitar equivalentes com critérios objetivos |
| Especificações excessivas | O TCU orienta que a definição "não deve contemplar especificações excessivas, desnecessárias ou irrelevantes" | Cada requisito (ex.: 141 GB de VRAM) deve ter origem no dimensionamento |
| Amostra e prova de conceito (art. 41, II) | O edital pode exigir amostra ou prova de conceito, se previsto e justificado | Útil para validar desempenho de inferência antes da homologação |

Este texto é técnico, não jurídico: valide a redação final com a assessoria jurídica e a área de contratações do órgão.

## Como transformar o caso de uso em especificação?

O erro mais comum é copiar a ficha técnica de um servidor de catálogo. O caminho correto é partir da carga:

1. **Modelo e tamanho**: qual LLM ou modelo de visão, quantos parâmetros, em que precisão (FP16, FP8, FP4).
2. **Uso**: inferência, ajuste fino (fine-tuning) ou treino.
3. **Concorrência e contexto**: quantos usuários simultâneos e qual tamanho de contexto.
4. **Meta de desempenho**: tempo até o primeiro token e tokens por segundo aceitáveis.

Com isso você chega à memória total de GPU necessária (pesos + KV cache + margem) e ao número de GPUs. Em instituições de ensino, onde vários grupos dividem a máquina, vale ler também [como montar um laboratório de IA em universidade ou empresa](https://blog.tyar.com.br/laboratorio-de-ia-como-montar-universidade-empresa/), que trata de compartilhamento e filas.

## Quais parâmetros da GPU especificar?

Use métricas que qualquer fabricante consegue comprovar com documentação oficial. A tabela mostra os números publicados pela NVIDIA para duas GPUs de servidor comuns em projetos de IA, como exemplo do nível de detalhe esperado:

| Parâmetro | H200 NVL | RTX PRO 6000 Blackwell Server Edition |
|---|---|---|
| Memória por GPU | 141 GB | 96 GB GDDR7 com ECC |
| Banda de memória | 4,8 TB/s | 1.597 GB/s |
| Desempenho FP8 | 3.341 TFLOPS (com esparsidade) | 2 PFLOPS |
| Desempenho FP4 | não listado na ficha | 4 PFLOPS |
| Interconexão | NVLink bridge 2 ou 4 vias, 900 GB/s por GPU; PCIe Gen5 128 GB/s | PCIe Gen5 (sem NVLink) |
| Potência máxima | até 600 W (configurável) | até 600 W (configurável) |
| Particionamento | até 7 instâncias MIG de 16,5 GB | até 4 instâncias MIG |
| Formato | PCIe dual-slot, refrigeração a ar | dual-slot a ar ou single-slot líquida |

Na redação, prefira frases como "mínimo de 96 GB de memória por GPU, com ECC" e "banda de memória mínima de X TB/s", com o valor vindo do dimensionamento. Se a carga exige comunicação intensa entre GPUs (modelos que não cabem em uma só, treino distribuído), especifique a interconexão: a diferença entre PCIe e SXM está explicada em [GPU PCIe ou SXM em servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

Cuidado com números de TFLOPS: alguns fabricantes publicam valores com esparsidade, outros sem. Indique no termo qual base será usada para comparar propostas.

## E o restante do servidor?

| Item | O que especificar | Por quê |
|---|---|---|
| CPU | Núcleos e linhas PCIe suficientes para todas as GPUs e NICs em Gen5 | Evita gargalo de dados para a GPU |
| RAM | Capacidade proporcional à VRAM total (comum: igual ou maior) e ECC | Carga de modelos, pré-processamento |
| Armazenamento | NVMe para modelos e datasets; capacidade útil, não bruta | Tempo de carga de modelos |
| Rede | Velocidade por porta e número de portas; RDMA se houver cluster | Escalabilidade futura |
| Fontes | Redundância (N+1 ou N+N) e potência total compatível com o pico | Disponibilidade |
| Gerenciamento | Controladora remota (BMC/IPMI/Redfish) | Operação sem acesso físico |
| Software | SO homologado, drivers, suporte a containers | Entrega pronta para uso |

## Energia, refrigeração e instalação

Com GPUs de até 600 W cada, um servidor com 4 a 8 delas passa facilmente de alguns quilowatts. O termo de referência precisa dizer onde o equipamento vai ficar e o que a sala suporta: potência por rack, tipo de tomada, capacidade de refrigeração e altura disponível. Sem isso, o fornecedor vencedor pode entregar algo que não liga no ambiente do órgão. Os cálculos estão em [energia e refrigeração para servidor com GPU](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/).

## Garantia, suporte e aceitação

Defina prazo de garantia, nível de atendimento (próximo dia útil ou janela em horas), cobertura das GPUs e se há troca de peças no local. As diferenças entre os níveis estão em [garantia de servidor NBD ou 4 horas](https://blog.tyar.com.br/garantia-de-servidor-nbd-ou-4-horas-qual-contratar/).

Para o recebimento, descreva um teste de aceitação objetivo: burn-in das GPUs por um período definido, verificação de temperatura e clock sob carga, e um teste de inferência com o modelo de referência medindo tokens por segundo. O roteiro completo está em [teste de aceitação de servidor de IA](https://blog.tyar.com.br/teste-de-aceitacao-servidor-de-ia-burn-in-gpu/). Isso dá base técnica para recusar um equipamento que atenda ao papel mas não ao uso.

## Exemplo de dimensionamento para o termo

Cenário: assistente interno com LLM de cerca de 70 bilhões de parâmetros em FP8, para dezenas de usuários simultâneos.

- Pesos em FP8: cerca de 70 GB (1 byte por parâmetro).
- KV cache e margem para concorrência: dezenas de GB adicionais, conforme contexto e usuários.
- Requisito resultante: memória de GPU total mínima na faixa de 190 a 280 GB, por exemplo 2× GPUs de 141 GB ou 3× GPUs de 96 GB, com suporte a FP8.
- Texto no termo: "servidor com GPUs que somem no mínimo X GB de memória, suporte nativo a FP8, banda mínima de Y por GPU, PCIe Gen5, fontes redundantes, potência total máxima de Z kW".

O número exato depende do contexto e da concorrência reais; meça antes de fixar. Para configurações menores, de pesquisa ou desenvolvimento, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) pode atender com menos exigência de infraestrutura.

## Erros comuns no termo de referência de servidor de IA

- **Copiar a ficha de um único fabricante**: direciona a licitação e convida impugnação.
- **Especificar só "GPU de última geração"**: subjetivo, impede julgamento objetivo.
- **Ignorar a precisão numérica**: uma GPU sem FP8 ou FP4 nativo pode rodar o mesmo modelo com o dobro de memória.
- **Esquecer energia e sala**: o servidor chega e não há circuito para ligar.
- **Não prever teste de aceitação**: sem critério, o recebimento vira formalidade.
- **Exigir certificações sem ligação com o uso**: aumenta custo e reduz concorrência.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a hardware de alta performance para empresas e instituições, com +25 anos de experiência e +3.600 projetos. Nossa consultoria ajuda a dimensionar a carga e a traduzi-la em requisitos técnicos objetivos para o seu processo de compra. Conheça os [servidores para inteligência artificial](https://tyar.com.br/produtos/inteligencia-artificial) e a linha de [servidores](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [TCU – Licitações e Contratos: 4.3.1 Definição do objeto](https://licitacoesecontratos.tcu.gov.br/4-3-1-definicao-do-objeto/)
- [TCU – Licitações e Contratos: 4.3.4 Requisitos da contratação](https://licitacoesecontratos.tcu.gov.br/4-3-4-requisitos-da-contratacao/)
- [NVIDIA H200 GPU – especificações](https://www.nvidia.com/en-us/data-center/h200/)
- [NVIDIA RTX PRO 6000 Blackwell Server Edition – especificações](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
