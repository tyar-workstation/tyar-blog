---
title: "RTX PRO 6000 Workstation, Max-Q ou Server Edition: qual escolher"
slug: "rtx-pro-6000-workstation-max-q-ou-server-edition"
description: "RTX PRO 6000 Blackwell em três versões: Workstation (600 W), Max-Q (300 W) e Server Edition. Veja as diferenças, o desempenho e qual usar em IA."
date: "2026-12-06"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["RTX PRO 6000 Blackwell", "RTX PRO 6000 Max-Q", "RTX PRO 6000 Server Edition", "RTX PRO Server", "GPU para IA", "multi-GPU", "refrigeração passiva"]
focus_keyword: "rtx pro 6000 server edition"
link_terms: ["RTX PRO 6000 Max-Q", "RTX PRO 6000 Server Edition", "RTX PRO Server", "versões da RTX PRO 6000"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Qual a diferença entre a RTX PRO 6000 Workstation, Max-Q e Server Edition?"
    a: "As três têm 96 GB de GDDR7 com ECC, PCIe Gen 5 e suporte a MIG com até quatro instâncias. Mudam consumo e refrigeração: a Workstation Edition consome até 600 W com cooler de fluxo passante duplo, a Max-Q até 300 W com ventoinha ativa tipo blower e a Server Edition de 400 a 600 W configuráveis, com refrigeração passiva para servidores."
  - q: "Quanto desempenho a RTX PRO 6000 Max-Q perde em relação à Workstation Edition?"
    a: "Nos testes da Puget Systems com aplicações de criação de conteúdo, a Max-Q ficou de 5% a 14% abaixo da Workstation Edition na maioria dos casos. Nos números de pico da NVIDIA, são 3.511 TOPS de IA contra 4.000 TOPS e 110 contra 125 TFLOPS em FP32."
  - q: "Posso colocar quatro RTX PRO 6000 Workstation Edition em uma mesma máquina?"
    a: "A NVIDIA posiciona a Workstation Edition para workstations com uma GPU. Para até quatro GPUs em workstation, a recomendação é a Max-Q, cujo cooler joga o ar quente para fora pela traseira do gabinete. Em servidores com várias GPUs, o modelo indicado é a Server Edition, de refrigeração passiva."
  - q: "A RTX PRO 6000 Server Edition funciona em qualquer servidor?"
    a: "Não. Por ser passiva, ela depende do fluxo de ar do chassi e só deve ser usada em servidores qualificados para essa GPU, como os RTX PRO Servers de parceiros da NVIDIA, que comportam até oito placas por sistema."
---

# RTX PRO 6000 Workstation, Max-Q ou Server Edition: qual escolher

A RTX PRO 6000 Blackwell existe em três versões com os mesmos 96 GB de memória GDDR7: a Workstation Edition (até 600 W, para workstation com uma GPU), a Max-Q Workstation Edition (300 W, para workstations com até quatro GPUs) e a Server Edition (400 a 600 W configuráveis, refrigeração passiva, para servidores com várias GPUs). A escolha não depende do modelo de IA que você vai rodar, e sim de onde a placa será instalada e de quantas delas vão dividir o mesmo gabinete.

Este artigo faz parte do nosso [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Resumo rápido

- As três versões têm 96 GB de GDDR7 com ECC, PCIe Gen 5 x16, Tensor Cores de 5ª geração e MIG com até quatro instâncias isoladas.
- Workstation Edition: 600 W, cooler de fluxo passante duplo, 4.000 TOPS de IA (FP4 com esparsidade), pensada para uma GPU por máquina.
- Max-Q: 300 W, ventoinha tipo blower, 3.511 TOPS; ficou de 5% a 14% abaixo da Workstation Edition nos testes da Puget Systems e é a opção para até quatro GPUs em uma workstation.
- Server Edition: 400 a 600 W configuráveis, passiva, para servidores como os RTX PRO Servers de até oito GPUs.
- Errar a versão causa superaquecimento, perda de desempenho por estrangulamento térmico ou um servidor que simplesmente não suporta a placa.

## Por que existem três versões da mesma GPU?

Porque a mesma GPU precisa funcionar em ambientes térmicos muito diferentes. Uma workstation de mesa com uma única placa tem espaço e fluxo de ar de sobra para dissipar 600 W. Uma workstation com quatro placas lado a lado não tem. E um servidor de rack trabalha com ventiladores do próprio chassi empurrando ar da frente para trás, sem ventoinha nas placas.

A NVIDIA resolveu isso mudando três coisas entre as versões: limite de potência, tipo de cooler e formato físico. A memória, a arquitetura e os recursos de software (MIG, codificadores de vídeo, PCIe Gen 5) são essencialmente os mesmos. Quem já comparou a RTX PRO 6000 com GPUs de data center em [RTX PRO 6000 Blackwell ou H200: qual GPU para IA](https://blog.tyar.com.br/rtx-pro-6000-blackwell-ou-h200-qual-gpu-para-ia/) sabe que os 96 GB são o principal argumento da placa; esse número não muda entre as versões.

## Quais são as diferenças técnicas entre as versões?

| Especificação | Workstation Edition | Max-Q Workstation Edition | Server Edition |
|---|---|---|---|
| Memória | 96 GB GDDR7 com ECC | 96 GB GDDR7 com ECC | 96 GB GDDR7 com ECC |
| Banda de memória (NVIDIA) | 1.792 GB/s | 1.792 GB/s | 1.597 GB/s |
| Potência máxima | 600 W | 300 W | 400 a 600 W (configurável) |
| Refrigeração | Ativa, fluxo passante duplo | Ativa (blower) | Passiva (há também opção com refrigeração líquida) |
| Dimensões | 5,4" × 12", dois slots | 4,4" × 10,5", dois slots | 4,4" × 10,5", dois slots |
| IA (pico) | 4.000 TOPS (FP4 com esparsidade) | 3.511 TOPS (FP4 com esparsidade) | 4 PFLOPS em FP4 |
| FP32 (pico) | 125 TFLOPS | 110 TFLOPS | 120 TFLOPS |
| MIG | Até 4 instâncias | Até 4 instâncias | Até 4 instâncias |
| Saídas de vídeo | 4× DisplayPort 2.1 | 4× DisplayPort 2.1 | 4× DisplayPort 2.1 |
| GPUs por sistema (indicação NVIDIA) | Uma, em workstation | Uma a quatro, em workstation | Várias, em servidor (até 8 no RTX PRO Server) |

Duas observações sobre a tabela. Primeiro, os números de TOPS e TFLOPS são de pico, calculados no clock de boost; servem para comparar versões, não para prever tokens por segundo. Segundo, a banda de memória da Server Edition aparece como 1.597 GB/s na página da NVIDIA, enquanto a Puget Systems descreve as três versões com cerca de 1,8 TB/s. Como a geração de tokens em LLM costuma ser limitada pela banda de memória, vale confirmar esse valor com o fabricante do servidor escolhido.

## Quanto desempenho a Max-Q perde?

A Puget Systems comparou Max-Q e Workstation Edition em aplicações profissionais. Os principais resultados:

- **Média geral:** a Max-Q ficou de 5% a 14% abaixo na maioria dos casos.
- **DaVinci Resolve (todos os testes):** 8% abaixo com uma placa.
- **Topaz Video AI:** 13% mais lenta que a Workstation Edition, mas 23% mais rápida que a RTX 6000 Ada.
- **Renderizadores offline (V-Ray, Octane, Redshift, Blender):** de 5% a 13% abaixo.
- **Escala com várias placas:** no Redshift, uma Workstation Edition renderizou o quadro em 60 segundos; três Max-Q fizeram o mesmo em 24 segundos.

Ou seja, cortar a potência pela metade custa bem menos que metade do desempenho. Para IA, a lógica é parecida: em inferência de LLM, que depende muito da banda de memória (igual nas duas versões de workstation), a diferença tende a ficar no lado menor dessa faixa; em treino e em cargas pesadas de computação, no lado maior. Não há, nos testes publicados que consultamos, uma medição direta de tokens por segundo entre as duas versões, por isso o ideal é testar com o seu modelo. O método para medir está em [benchmark de LLM: como medir TTFT e tokens por segundo](https://blog.tyar.com.br/benchmark-de-llm-como-medir-ttft-tokens-por-segundo/).

## Por que não colocar quatro Workstation Edition em uma máquina?

Por causa do caminho do ar quente. O cooler de fluxo passante da Workstation Edition puxa ar por baixo e solta por cima, o que, segundo a Puget, pode aquecer a placa instalada logo acima. A Max-Q usa ventoinha tipo blower, que pega o ar de dentro do gabinete e o expulsa pela traseira. Mesmo assim, a própria Puget recomenda deixar um slot livre entre as placas, porque parte dos chips de memória fica no verso da placa e precisa de fluxo de ar sobre a backplate.

Também há a conta elétrica: quatro placas de 600 W somam 2.400 W só de GPU, acima do que uma fonte de workstation entrega com folga em uma tomada comum. Com quatro Max-Q, são 1.200 W de GPU. A NVIDIA informa até 384 GB de memória de GPU combinada com quatro Max-Q, o suficiente para servir modelos grandes em uma única workstation de mesa.

## Quando a Server Edition é a escolha certa?

Quando a GPU vai para um rack. A Server Edition não tem ventoinha: depende do fluxo de ar do servidor, que é projetado para ela. Por isso só deve ir em chassis qualificados para essa placa. A NVIDIA chama esses sistemas de RTX PRO Servers, oferecidos por parceiros em configurações como:

- **2U com 2 GPUs**, com ConnectX-7 ou BlueField-3;
- **4U com 8 GPUs**, com SuperNICs ConnectX-8 (até 800 Gb/s e switch PCIe Gen 6 embutido) e DPU BlueField-3;
- **6U com 8 GPUs refrigeradas a líquido.**

A potência configurável de 400 a 600 W é útil para encaixar o servidor no orçamento elétrico do rack. A ServeTheHome estima que sistemas com oito placas a 600 W chegam perto de 10 kW, valor que exige planejamento de energia e refrigeração; os cálculos estão em [servidor com GPU: energia e refrigeração em kW por rack](https://blog.tyar.com.br/servidor-com-gpu-energia-e-refrigeracao-kw-por-rack/). Como a placa é PCIe e não tem NVLink nas especificações da NVIDIA, a comunicação entre GPUs passa pelo PCIe, ponto discutido em [GPU PCIe ou SXM para servidor de IA](https://blog.tyar.com.br/gpu-pcie-ou-sxm-servidor-de-ia-hgx-nvlink/).

## Exemplos de escolha por cenário

| Cenário | Versão indicada | Por quê |
|---|---|---|
| Cientista de dados prototipando RAG e fine-tuning LoRA na mesa | 1× Workstation Edition | Máximo desempenho por placa, sem disputa de ar com outras GPUs |
| Equipe pequena servindo um modelo de 70B em FP8 sem data center | 2 a 4× Max-Q em workstation | 192 a 384 GB de memória em 600 a 1.200 W de GPU |
| Chatbot interno para a empresa toda, alta disponibilidade | Server Edition em servidor 2U ou 4U | Rack, redundância de fonte, gerenciamento remoto, até 8 GPUs |
| GPU compartilhada entre vários usuários ou VMs | Server Edition | Fica no data center, com MIG e vGPU |

Para a primeira e a segunda linha, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) precisa casar fonte, gabinete, espaçamento entre slots e plataforma com linhas PCIe suficientes para cada placa. Para dividir uma placa entre usuários, veja [MIG NVIDIA: como dividir uma GPU entre usuários](https://blog.tyar.com.br/mig-nvidia-como-dividir-gpu-entre-usuarios/). E se a dúvida for entre a RTX PRO 6000 e uma placa de 48 GB, a comparação está em [NVIDIA L40S ou RTX PRO 6000 Blackwell para inferência](https://blog.tyar.com.br/nvidia-l40s-ou-rtx-pro-6000-blackwell-inferencia/).

## Erros comuns

- **Comprar a Server Edition para uma workstation.** Sem ventoinha, ela depende de um fluxo de ar forçado que gabinetes de mesa não oferecem.
- **Empilhar Workstation Editions.** O ar quente de uma placa entra na de cima; a NVIDIA posiciona essa versão para uma GPU por máquina.
- **Encostar uma Max-Q na outra.** Mesmo com blower, a recomendação da Puget é um slot livre entre placas.
- **Dimensionar a fonte pela GPU e esquecer o resto.** CPU, memória e discos somam centenas de watts ao consumo das placas.
- **Comparar versões pelo TOPS de pico.** Para LLM, banda de memória e capacidade de VRAM pesam mais; teste com o modelo real.
- **Ignorar o limite de potência configurável da Server Edition.** Rodar a 400 W pode ser a diferença entre caber ou não no rack existente.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a workstations e servidores com GPU para IA, escolhendo a versão certa da RTX PRO 6000 para o ambiente, o número de placas e o orçamento de energia de cada projeto. São mais de 25 anos de experiência, mais de 18.700 máquinas entregues, marcas homologadas e consultoria desde o primeiro contato.

Conheça as soluções de [Inteligência Artificial da Tyar](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores com GPU](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [NVIDIA – RTX PRO 6000 Blackwell Series](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000-family/)
- [NVIDIA – RTX PRO 6000 Blackwell Workstation Edition](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/)
- [NVIDIA – RTX PRO 6000 Blackwell Max-Q Workstation Edition](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000-max-q/)
- [NVIDIA – RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
- [NVIDIA – RTX PRO Server](https://www.nvidia.com/en-us/data-center/products/rtx-pro-server/)
- [Puget Systems – NVIDIA RTX PRO 6000 Blackwell Max-Q vs Workstation for Content Creation](https://www.pugetsystems.com/labs/articles/nvidia-rtx-pro-6000-blackwell-max-q-vs-workstation-for-content-creation/)
- [ServeTheHome – NVIDIA RTX Pro 6000 Blackwell Family for Workstations and Servers](https://www.servethehome.com/nvidia-rtx-pro-6000-blackwell-family-for-workstations-and-servers/)
