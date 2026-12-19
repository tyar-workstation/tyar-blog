---
title: "GPU usada para IA: A100 ou H100 seminova vale a pena?"
slug: "gpu-usada-para-ia-a100-h100-vale-a-pena"
description: "GPU usada para IA: preços de A100 e H100 no mercado secundário, riscos de garantia, falta de FP8, SXM sem placa HGX e o que testar antes de comprar."
date: "2026-12-19"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["GPU usada para IA", "A100 usada", "H100 usada", "GPU recondicionada", "row remapping", "ECC", "SXM ou PCIe"]
focus_keyword: "gpu usada para ia"
link_terms: ["GPU usada para IA", "A100 usada", "H100 seminova", "GPU recondicionada"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Vale a pena comprar uma GPU A100 usada para IA em 2026?"
    a: "Pode valer para inferência de modelos que cabem em 80 GB, embeddings, laboratório e desenvolvimento, desde que o preço compense a falta de FP8, a banda menor e a ausência de garantia. Para produção crítica ou modelos que dependem de FP8 e FP4, uma GPU nova costuma sair mais barata por token ao longo dos anos."
  - q: "GPU de datacenter usada tem garantia?"
    a: "Normalmente não. Peças vendidas como usadas costumam ser vendidas no estado, e as recondicionadas podem ter garantia do revendedor, em geral curta e muitas vezes intransferível. Peça o número de série antes de pagar e consulte a situação da garantia no fabricante."
  - q: "Posso comprar uma H100 SXM usada e instalar num servidor comum?"
    a: "Não. Módulos SXM4 e SXM5 só funcionam em placas-base HGX ou em sistemas DGX. Por isso eles aparecem mais baratos que as versões PCIe no mercado secundário: só fazem sentido para quem já tem a plataforma HGX compatível."
  - q: "O que testar antes de aceitar uma GPU usada?"
    a: "Rode nvidia-smi -q -d ROW_REMAPPER e recuse se houver remapeamento pendente ou falha de remapeamento; rode nvidia-smi -q -d ECC e recuse se houver qualquer erro não corrigível; depois faça um teste de carga e confira se aparecem eventos de HW Slowdown ou HW Thermal Slowdown."
---

# GPU usada para IA: A100 ou H100 seminova vale a pena?

Uma GPU usada para IA, como A100 ou H100 seminova, vale a pena apenas em casos específicos: inferência de modelos que cabem na memória, laboratório, desenvolvimento e cargas não críticas, comprando PCIe, com teste de saúde documentado e preço bem abaixo do novo. Para produção crítica, modelos que dependem de FP8 ou FP4 e projetos que precisam de garantia e suporte, a GPU nova costuma ter custo por token menor no ciclo de vida. A diferença de preço é real, mas os riscos de garantia, de compatibilidade e de desgaste precisam entrar na conta.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- Em setembro de 2026, os anúncios de A100 80GB PCIe usada nos EUA tinham mediana de US$ 18.500, e os de H100 80GB PCIe, US$ 32.000 (preços pedidos, não preços de venda).
- A A100 não tem Tensor Cores FP8: perde o ganho de memória e velocidade que H100, H200 e Blackwell obtêm com FP8.
- Módulos SXM usados parecem baratos, mas só funcionam em placa-base HGX ou DGX.
- Peças "usadas" costumam ser vendidas sem garantia; "recondicionadas" podem ter garantia do revendedor, geralmente curta e intransferível.
- Antes de pagar, exija relatório de ECC, remapeamento de linhas de memória e teste de carga de cada placa.

## Quanto custa uma A100 ou H100 usada?

Não existe preço oficial no mercado secundário e os números variam muito por fonte, versão e estado. Um levantamento da Caladan com anúncios no eBay dos EUA em 9 de setembro de 2026 mostra a dispersão:

| GPU | Faixa de preço pedido (US$) | Mediana (US$) | Anúncios |
|---|---|---|---|
| A100 40GB PCIe | 3.800 – 13.196 | 7.750 | 22 |
| A100 80GB PCIe | 14.950 – 24.999 | 18.500 | 15 |
| A100 80GB SXM4 | 8.300 – 12.200 | 9.925 | 4 |
| H100 80GB PCIe | 28.000 – 32.399 | 32.000 | 3 |
| H100 80GB SXM5 | 14.000 – 22.550 | 19.550 | 3 |
| H100 NVL 94GB | 29.500 – 39.999 | 37.750 | 4 |

Outras referências apontam faixas diferentes. A IntuitionLabs cita, para o terceiro trimestre de 2026, A100 80GB usada entre US$ 7.000 e US$ 9.500 e H100 PCIe entre US$ 16.000 e US$ 20.000, com base em dados de uma plataforma de negociação que a própria publicação não verificou. A Hashrate Index lembrou que H100 usadas chegaram a ser negociadas a até US$ 50.000 por GPU no pico de escassez de meados de 2024 e projetou queda de mais 10% a 15% para a A100 ao longo de 2026.

Dois pontos práticos para o comprador brasileiro: esses valores são em dólar, nos EUA, antes de frete, tributos de importação e câmbio; e a InTechnologies lembra que os controles de exportação dos EUA valem para hardware Ampere e Hopper usado do mesmo jeito que para o novo.

## O que a A100 não faz em relação às GPUs novas?

A principal limitação técnica é a precisão numérica. A A100 não tem suporte a FP8 nos Tensor Cores; a H100 tem. Isso pesa porque FP8 reduz pela metade a memória dos pesos em relação a BF16 e é amplamente usado na inferência eficiente com vLLM, SGLang e TensorRT-LLM. As contas de memória estão em [quantização de LLM: FP8, INT4 e memória da GPU](https://blog.tyar.com.br/quantizacao-de-llm-fp8-int4-memoria-gpu/).

| GPU | Memória | Banda de memória | TDP máx. | FP8 |
|---|---|---|---|---|
| A100 80GB PCIe | 80 GB HBM2e | 1.935 GB/s | 300 W | Não |
| A100 80GB SXM4 | 80 GB HBM2e | 2.039 GB/s | 400 W | Não |
| H100 80GB PCIe | 80 GB HBM2e | 2 TB/s | 350 W | Sim |
| H100 80GB SXM5 | 80 GB HBM3 | 3 TB/s | 700 W | Sim |
| H100 NVL | 94 GB HBM3 | 3.938 GB/s | 400 W | Sim |

Na prática, a A100 continua útil para modelos que cabem em BF16 ou em quantização inteira (INT8/INT4), para embeddings, rerankers, visão computacional e ensino. O que ela não entrega é o salto de desempenho por watt das gerações com FP8 e FP4.

Vale olhar também o horizonte de software. A NVIDIA anunciou que a próxima versão principal do CUDA Toolkit removeria a compilação e as bibliotecas para Maxwell, Pascal e Volta (geração da V100). Ampere não estava na lista, mas o movimento mostra que comprar uma GPU muito antiga hoje significa ficar preso a versões antigas de software mais cedo.

## SXM ou PCIe: por que o SXM usado parece tão barato?

Na tabela de preços, a A100 SXM4 aparece 46% abaixo da PCIe e a H100 SXM5, 39% abaixo. Não é pechincha: módulos SXM só funcionam encaixados em placa-base HGX ou em sistemas DGX, que não vêm junto. A recomendação da Caladan é direta: compre SXM só se você já tiver a placa-base. Mesmo assim, a InTechnologies alerta que o firmware do módulo pode não ser compatível com o BIOS da placa de destino.

As versões PCIe também têm detalhes. São placas passivas, que dependem do fluxo de ar do chassi, e a H100 NVL precisa de cabo de 16 pinos para operar a 400 W; num adaptador de 8 pinos, fica limitada a 310 W. As diferenças entre os formatos estão em [GPU PCIe ou SXM para servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

## Quais são os riscos de uma GPU de datacenter usada?

**Garantia.** Hardware "usado" costuma ser vendido no estado. "Recondicionado" significa testado e certificado, às vezes com garantia do revendedor, e por isso custa de 15 a 25 pontos percentuais a mais, segundo a Hashrate Index. Mesmo quando há garantia, ela costuma ser curta e intransferível. Compare com o nível de atendimento que uma operação de IA em produção exige, explicado em [garantia de servidor NBD ou 4 horas](https://blog.tyar.com.br/garantia-de-servidor-nbd-ou-4-horas-qual-contratar/).

**Desgaste.** GPUs que passaram anos em treinamento contínuo acumulam estresse térmico e erros de memória. No treinamento do Llama 3, a Meta registrou 148 falhas de GPU entre 419 interrupções inesperadas em 54 dias, num cluster de 16.384 H100. Os dados de falha e de vida útil estão em [vida útil de GPU para IA](https://blog.tyar.com.br/vida-util-de-gpu-para-ia-quando-trocar-servidor/).

**Procedência.** Prefira vendedores que informem a origem das peças e apresentem certificado de descarte seguro de dados (ITAD). Confira o part number da etiqueta com o modelo anunciado.

**Custo escondido.** Servidor usado com GPU costuma precisar de troca de memória, discos e fontes, e esses gastos podem comer a economia.

## Como testar uma GPU usada antes de aceitar?

Coloque no pedido de compra a exigência de relatório por placa, com direito de devolução. Os testes mínimos:

1. `nvidia-smi -q -d ROW_REMAPPER`: recuse se "Pending" ou "Remapping Failure Occurred" estiverem como "Yes". Alguns remapeamentos corrigidos são normais.
2. `nvidia-smi -q -d ECC`: recuse se houver qualquer erro não corrigível acumulado. Centenas de erros corrigíveis numa placa com anos de uso são comuns.
3. Teste de carga (gpu-burn ou um passo de treinamento) por pelo menos 20 minutos e, em seguida, `nvidia-smi -q -d PERFORMANCE`: "HW Slowdown", "HW Thermal Slowdown" ou "HW Power Brake Slowdown" indicam defeito. "SW Power Cap" é normal.
4. Registre número de série, versão de firmware e resultados, para comparar no futuro.

O roteiro completo de aceitação, que vale para máquina nova ou usada, está em [teste de aceitação de servidor de IA com burn-in de GPU](https://blog.tyar.com.br/teste-de-aceitacao-servidor-de-ia-burn-in-gpu/).

## Quando a GPU usada faz sentido e quando não faz

| Cenário | GPU usada | GPU nova |
|---|---|---|
| Laboratório, ensino, provas de conceito | Boa opção | Pode ser excesso |
| Embeddings, reranker, visão computacional | Boa opção | Opcional |
| Chatbot interno com modelo de até ~30B | Viável se couber em BF16/INT4 | Melhor custo por token com FP8 |
| Produção crítica com SLA | Arriscado sem garantia | Recomendado |
| Modelos grandes, contexto longo, FP8/FP4 | Limitada | Recomendado |
| Licitação ou compra pública | Geralmente inviável | Recomendado |

Exemplo de decisão: uma equipe quer rodar um modelo de 8B parâmetros para embeddings e um assistente interno em BF16, com poucos usuários. Duas A100 80GB PCIe recondicionadas, testadas e com garantia do revendedor atendem. Se o plano é servir um modelo de 70B para centenas de usuários, a conta muda: sem FP8, o mesmo modelo ocupa o dobro de memória, exige mais GPUs, mais energia e mais espaço em rack.

## Erros comuns

- **Comparar só o preço da placa.** O custo por token inclui energia, número de GPUs necessárias, tempo parado e suporte.
- **Comprar SXM sem plataforma.** Sem placa-base HGX, o módulo não liga.
- **Aceitar sem relatório de saúde.** Erros ECC não corrigíveis e remapeamento pendente são motivo de devolução.
- **Ignorar alimentação e ventilação.** Placas passivas em chassi sem fluxo de ar adequado entram em throttling.
- **Usar GPU usada em carga crítica sem peça reserva.** Sem garantia, cada falha vira parada longa.

Se a conclusão for que uma máquina nova faz mais sentido, ou que a equipe de desenvolvimento só precisa de uma estação local com GPU profissional, vale dimensionar uma [workstation para IA sob medida](https://workstations.tyar.com.br/) a partir do tamanho dos modelos e do número de usuários.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a servidores e workstations com GPU para IA, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues. Antes de decidir entre usado e novo, a equipe ajuda a calcular quanta VRAM e quantas GPUs a carga realmente exige.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Caladan – Used NVIDIA H100 & A100 Buying Guide 2026](https://caladansemi.com/blog/used-nvidia-h100-a100-gpu-buying-guide-2026)
- [IntuitionLabs – Used AI GPU Prices 2026: Resale Value, Warranty, Lifespan](https://intuitionlabs.ai/articles/used-ai-gpu-prices-resale-trends)
- [Hashrate Index – Used GPU Market: A100 & H100 Pricing, Depreciation](https://hashrateindex.com/blog/used-gpu-market-pricing-deprecation-secondary-ai/)
- [InTechnologies – Buying refurbished data-centre GPUs: A100 and H100 pulls in 2026](https://www.intechnologies.co/insights/guide-refurbished-data-centre-gpus-servers-a100-h100-pulls)
- [Tom's Hardware – Nvidia to drop CUDA support for Maxwell, Pascal, and Volta GPUs](https://www.tomshardware.com/pc-components/gpus/nvidia-to-drop-cuda-support-for-maxwell-pascal-and-volta-gpus-with-the-next-major-toolkit-release)
