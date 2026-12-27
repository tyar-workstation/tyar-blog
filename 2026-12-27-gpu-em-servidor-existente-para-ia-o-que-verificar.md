---
title: "GPU em servidor existente para IA: o que verificar antes"
slug: "gpu-em-servidor-existente-para-ia-o-que-verificar"
description: "Dá para colocar GPU no servidor que a empresa já tem? Veja o que verificar: slot PCIe, cabo de 16 pinos, fonte, fluxo de ar, RAM e CPU para rodar IA."
date: "2026-12-27"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["GPU em servidor existente", "upgrade de servidor para IA", "GPU passiva", "PCIe Gen5", "RTX PRO 6000 Server Edition", "L40S", "NVIDIA-Certified Systems"]
focus_keyword: "GPU em servidor existente"
link_terms: ["colocar GPU no servidor", "GPU passiva", "upgrade de servidor para IA"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/servidores"
faq:
  - q: "Posso colocar uma GPU de data center em qualquer servidor?"
    a: "Não. GPUs como L40S e RTX PRO 6000 Blackwell Server Edition são passivas e dependem do fluxo de ar do servidor. Também exigem slot PCIe x16 de largura dupla, cabo de energia de 16 pinos e fonte com folga. O ideal é que o modelo do servidor esteja qualificado pelo fabricante para aquela GPU."
  - q: "Quanto de fluxo de ar a RTX PRO 6000 Server Edition precisa?"
    a: "Segundo o product brief da placa, o mínimo vai de 43 CFM com ar de entrada a 25 °C até 125 CFM a 45 °C, e o mínimo de 43 CFM vale sempre que a placa estiver energizada."
  - q: "Quanta memória RAM o servidor precisa ter para a GPU?"
    a: "O guia de configuração dos NVIDIA-Certified Systems recomenda no mínimo 2 vezes a memória total das GPUs, distribuída por todos os soquetes e canais. Com duas GPUs de 96 GB, isso dá pelo menos 384 GB de RAM."
  - q: "Uma RTX PRO 6000 Workstation Edition serve para colocar em servidor rack?"
    a: "Não é o recomendado. A versão Workstation tem ventoinhas próprias e TGP de 600 W pensada para gabinete de mesa; a Server Edition é passiva, foi projetada para o fluxo de ar do servidor e tem potência configurável."
---

# GPU em servidor existente para IA: o que verificar antes

Dá para instalar GPU em um servidor existente para rodar IA, mas só quando o equipamento atende a cinco requisitos ao mesmo tempo: slot PCIe x16 de geração compatível e com espaço para placa de largura dupla, cabo de energia de 16 pinos, fonte com folga para 350 a 600 W por GPU, fluxo de ar suficiente para resfriar uma placa passiva e memória RAM de pelo menos o dobro da memória das GPUs. Se um desses itens falhar, a GPU vai superaquecer, reduzir o desempenho ou nem ligar.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- GPUs de data center como L40S e RTX PRO 6000 Blackwell Server Edition são **passivas**: quem as resfria são as ventoinhas do servidor.
- A RTX PRO 6000 Server Edition precisa de **43 a 125 CFM** de ar, conforme a temperatura de entrada, e consome até **600 W** por um conector de 16 pinos.
- A NVIDIA recomenda RAM de **no mínimo 2 vezes a memória total das GPUs** e **pelo menos 6 núcleos físicos de CPU por GPU**.
- L40S pede slot **PCIe Gen4 x16**; RTX PRO 6000, **PCIe Gen5 x16**.
- O caminho mais seguro é usar um modelo de servidor qualificado pelo fabricante para a GPU escolhida.

## Por que não basta "encaixar a placa"?

A pergunta é comum em empresas que têm um servidor de virtualização ou de banco de dados com sobra de capacidade e querem testar um LLM interno. O problema é que servidores comuns foram projetados para CPUs, memória e discos, não para uma placa que dissipa sozinha até 600 W.

O guia de configuração dos NVIDIA-Certified Systems lembra que os sistemas certificados são testados dentro das especificações de temperatura e fluxo de ar do fabricante do servidor. Ou seja, a mesma GPU que funciona bem em um servidor qualificado pode entrar em limitação térmica em outro, mesmo com slot e energia corretos. Para entender a diferença entre montar e comprar um sistema pronto, veja também [servidor GPU: configurações de 1 a 8 GPUs](https://blog.tyar.com.br/servidor-gpu-configuracoes-de-1-a-8-gpus/).

## Quais GPUs costumam ir para servidor existente?

| GPU | Memória | Potência máxima | Formato | Refrigeração | Interface |
|---|---|---|---|---|---|
| NVIDIA L4 | 24 GB | 72 W | 1 slot, low profile | (não informado na página) | PCIe Gen4 x16 |
| NVIDIA L40S | 48 GB GDDR6 ECC | 350 W | 2 slots, 10,5" | Passiva | PCIe Gen4 x16 |
| RTX PRO 6000 Blackwell Server Edition | 96 GB GDDR7 ECC | Até 600 W (configurável) | 2 slots, FHFL | Passiva (há versão líquida) | PCIe Gen5 x16 |

Fontes: páginas de produto da NVIDIA e product brief da RTX PRO 6000 Server Edition.

A L4 é a exceção: com 72 W e formato low profile de um slot, cabe em muito mais servidores, mas os 24 GB limitam o tamanho do modelo. L40S e RTX PRO 6000 entregam memória para LLMs maiores, e por isso exigem mais do chassi.

## Checklist: o que verificar no servidor

### 1. Slot PCIe e espaço físico

- **Geração e largura:** o guia da NVIDIA indica que a L40S deve usar PCIe Gen4 x16 ou superior e a RTX PRO 6000, PCIe Gen5 x16 ou superior. Servidores de gerações anteriores com PCIe Gen3 limitam a banda entre CPU e GPU.
- **Largura dupla e comprimento total:** L40S e RTX PRO 6000 ocupam dois slots e têm 10,5 polegadas. A RTX PRO 6000 Server Edition chega a 312 mm com o suporte de fixação. Muitos chassis 1U e alguns 2U não comportam essa medida, ou exigem um riser específico do fabricante.
- **Distribuição entre CPUs:** com mais de uma GPU, o guia recomenda distribuí-las de forma equilibrada entre os soquetes e as raízes PCIe, e manter placas de rede e NVMe no mesmo complexo PCIe das GPUs.

### 2. Energia: conector de 16 pinos e fonte

A L40S usa um conector de 16 pinos, e a RTX PRO 6000 Server Edition usa um conector auxiliar de 16 pinos (12VHPWR) segundo a especificação PCIe CEM 5.1. Se o servidor não tem esse cabo, será preciso o kit do próprio fabricante; adaptadores improvisados não são uma opção segura.

A potência da RTX PRO 6000 Server Edition depende de como o cabo está configurado (pinos de sinalização): no modo de 600 W, o padrão é 600 W e o mínimo é 300 W; no modo de 450 W, o máximo passa a 450 W. Abaixo disso, a placa considera a energia insuficiente. O limite também pode ser reduzido com `nvidia-smi -pl`, o que ajuda quando a fonte ou a refrigeração estão no limite, ao custo de desempenho.

Na conta da fonte, some as GPUs ao consumo atual do servidor e confirme que a configuração redundante (1+1, por exemplo) aguenta a carga total com uma fonte só. Duas RTX PRO 6000 somam 1,2 kW apenas nas placas. O impacto no rack e no nobreak está em [nobreak para servidor de IA](https://blog.tyar.com.br/nobreak-para-servidor-de-ia-como-dimensionar/) e em [energia e refrigeração: kW por rack](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/).

### 3. Fluxo de ar: o ponto que mais reprova

Uma GPU passiva não tem ventoinha. O product brief da RTX PRO 6000 Server Edition traz o fluxo mínimo de ar conforme a temperatura de entrada:

| Temperatura do ar de entrada | Fluxo mínimo por placa |
|---|---|
| 25 °C | 43 CFM |
| 30 °C | 51 CFM |
| 35 °C | 65 CFM |
| 40 °C | 84 CFM |
| 45 °C | 125 CFM |

Dois detalhes importam. Primeiro, o mínimo de 43 CFM vale sempre que a placa está energizada, mesmo ociosa. Segundo, o fluxo precisa passar pelo dissipador da placa, não pelo chassi como um todo. Servidores que não foram qualificados para GPU muitas vezes não aceleram as ventoinhas com base na temperatura da GPU, e a placa pode atingir o limite térmico sem que o sistema reaja. A faixa de operação ambiente indicada é de 10 °C a 45 °C.

### 4. Memória RAM e CPU

O guia de configuração dos NVIDIA-Certified Systems recomenda, para inferência e treino:

- **RAM:** no mínimo 2 vezes a memória total das GPUs, distribuída igualmente entre soquetes e canais.
- **CPU:** no mínimo 6 núcleos físicos por GPU, com suporte a PCIe Gen5.
- **Armazenamento:** um NVMe por soquete, com pelo menos 1 TB.

Um servidor de virtualização com 256 GB de RAM pode parecer folgado, mas não atende duas GPUs de 96 GB pela recomendação (exigiria 384 GB). O detalhamento está em [CPU e memória RAM para servidor de IA](https://blog.tyar.com.br/cpu-e-memoria-ram-para-servidor-de-ia-como-dimensionar/).

### 5. Suporte, firmware e garantia

Confirme na lista de compatibilidade do fabricante se o modelo do servidor e a versão de BIOS suportam a GPU. A NVIDIA mantém uma lista pública de NVIDIA-Certified Systems por fabricante e GPU. Fora dessa lista, o risco de problemas de enumeração PCIe, controle de ventoinhas e perda de suporte do fabricante do servidor aumenta.

## Exemplos práticos de dimensionamento

| Cenário | GPU | O que o servidor precisa ter |
|---|---|---|
| PoC de LLM pequeno ou transcrição em servidor 1U/2U existente | 1× L4 (24 GB) | Slot Gen4 x16 low profile; 72 W cabem na maioria das fontes |
| Chatbot interno com modelo de até ~30B em FP8 | 1× L40S (48 GB) | Slot duplo Gen4 x16, cabo 16 pinos, ≥ 96 GB de RAM, ≥ 6 núcleos, fluxo de ar qualificado |
| Assistente com RAG e modelo de ~70B em FP8 | 2× RTX PRO 6000 Server (192 GB) | 2 slots duplos Gen5 x16 em CPUs distintas, 2 cabos 16 pinos, fonte para +1,2 kW, ≥ 384 GB de RAM, ≥ 12 núcleos |

Se o servidor atual falha em mais de um item da última linha, quase sempre é mais barato e previsível comprar um servidor projetado para GPU do que adaptar o antigo. Para testar o modelo antes de decidir, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 48 ou 96 GB permite medir o consumo real de memória e a vazão sem mexer na produção.

## Erros comuns

- **Usar a versão Workstation em rack.** A RTX PRO 6000 Workstation Edition tem ventoinhas próprias e foi feita para gabinete de mesa; a Max-Q usa blower e TGP de 300 W; a Server Edition é passiva e depende do ar do servidor. As diferenças estão em [RTX PRO 6000: Workstation, Max-Q ou Server Edition](https://blog.tyar.com.br/rtx-pro-6000-workstation-max-q-ou-server-edition/).
- **Conferir só o slot.** Slot x16 livre não garante espaço para placa de 10,5 polegadas e dois slots, nem cabo de 16 pinos.
- **Ignorar a temperatura da sala.** Com ar de entrada a 35 °C, a placa precisa de 65 CFM; a 25 °C, 43 CFM.
- **Manter a RAM do servidor original.** Pouca RAM vira gargalo no carregamento de modelos e em pipelines de RAG.
- **Não testar sob carga.** Depois da instalação, rode um teste prolongado para observar temperatura e frequência; o roteiro está em [teste de aceitação e burn-in de GPU](https://blog.tyar.com.br/teste-de-aceitacao-servidor-de-ia-burn-in-gpu/).

## Como a Tyar pode ajudar

A Tyar avalia se o servidor que a empresa já tem comporta uma GPU (slot, energia, fluxo de ar, RAM e compatibilidade) e, quando não comporta, projeta um servidor com GPU dimensionado para o modelo, o número de usuários e o espaço disponível no rack. São mais de 25 anos de experiência, mais de 3.600 projetos e mais de 18.700 máquinas entregues, com marcas homologadas, consultoria desde o primeiro contato e suporte pós-venda.

Conheça os [servidores da Tyar](https://tyar.com.br/produtos/servidores) e as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial).

---

**Fontes:**

- [NVIDIA – L40S](https://www.nvidia.com/en-us/data-center/l40s/)
- [NVIDIA – L4](https://www.nvidia.com/en-us/data-center/l4/)
- [NVIDIA – RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
- [PNY/NVIDIA – RTX PRO 6000 Blackwell Server Edition Product Brief](https://www.pny.com/en-eu/file%20library/professional/rtx-pro-6000-server-product-brief.pdf)
- [PNY/NVIDIA – L40S Datasheet](https://www.pny.com/File%20Library/Company/Support/Product%20Brochures/NVIDIA%20Data%20Center%20GPUs/l40s-datasheet.pdf)
- [NVIDIA – NVIDIA-Certified Systems Configuration Guide](https://docs.nvidia.com/certification-technology/certified-systems/configuration-guide)
- [NVIDIA – List of NVIDIA-Certified Systems](https://docs.nvidia.com/certification-technology/certified-systems/nvidia-certified-systems)
- [Tom's Hardware – Nvidia RTX Pro 6000 up close](https://www.tomshardware.com/pc-components/gpus/nvidia-rtx-pro-6000-up-close-blackwell-rtx-workstation-max-q-workstation-and-server-variants-shown)
