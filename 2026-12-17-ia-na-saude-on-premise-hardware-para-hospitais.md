---
title: "IA na saúde on-premise: hardware para hospitais e clínicas"
slug: "ia-na-saude-on-premise-hardware-para-hospitais"
description: "Que GPU, servidor e storage usar para rodar IA na saúde on-premise: segmentação de imagens, MedGemma e LLMs clínicos com dados de pacientes sob a LGPD."
date: "2026-12-17"
author: "Equipe Tyar"
category: "Inteligência Artificial"
tags: ["IA na saúde", "imagem médica", "MedGemma", "nnU-Net", "TotalSegmentator", "MONAI", "LGPD"]
focus_keyword: "IA na saúde on-premise"
link_terms: ["IA na saúde", "IA para hospitais", "segmentação de imagens médicas", "MedGemma"]
reading_time: 7
cta_product: "https://tyar.com.br/produtos/inteligencia-artificial"
faq:
  - q: "Hospital precisa de servidor próprio para usar IA?"
    a: "Não é obrigatório, mas dados de saúde são dados pessoais sensíveis pela LGPD. Rodar os modelos on-premise mantém exames e prontuários dentro da rede da instituição e simplifica o controle de acesso exigido pelo art. 46."
  - q: "Quanta VRAM precisa para rodar o MedGemma?"
    a: "Segundo o Google, o MedGemma 2 E4B foi pensado para uma GPU de 24 GB (como L4 ou RTX 4090) e o MedGemma 2 26B MoE para uma GPU de 80 GB ou mais, como RTX PRO 6000, H100 ou A100."
  - q: "Dá para segmentar tomografias sem GPU?"
    a: "Sim. O TotalSegmentator roda em CPU, mas o próprio projeto recomenda o modo --fast ou --roi_subset nesse caso. Em GPU a segmentação é bem mais rápida, e para treinar modelos com nnU-Net a GPU é fortemente recomendada."
  - q: "Modelos abertos de IA médica podem ser usados direto no diagnóstico?"
    a: "Não. O TotalSegmentator informa que não é dispositivo médico, e o Google diz que o MedGemma não é de grau clínico e exige adaptação e validação antes de ir para produção."
---

# IA na saúde on-premise: que hardware usar em hospitais e clínicas

Para rodar IA na saúde on-premise, um hospital ou clínica precisa, em geral, de três blocos: GPU para inferência de imagens médicas e LLMs clínicos (de 24 GB para modelos pequenos a 80 GB ou mais para os maiores), servidor com RAM e CPU para pré-processamento de exames, e storage que acompanhe o volume de DICOM e prontuários. Manter tudo dentro da rede simplifica o cumprimento da LGPD, que classifica dados de saúde como sensíveis.

## Resumo rápido

- Dados de saúde são **dados pessoais sensíveis** (LGPD, art. 5º, II), com hipóteses de tratamento restritas no art. 11.
- **Segmentação de imagens** (TotalSegmentator, nnU-Net) roda em GPU de workstation; treinar modelos próprios pede GPU dedicada, CPU para aumento de dados e bastante RAM.
- **MedGemma 2**: versão E4B para GPU de 24 GB; versão 26B MoE para GPU de 80 GB ou mais.
- Nenhum desses modelos abertos é dispositivo médico pronto: validação clínica é obrigatória antes da produção.
- Comece por um servidor com 1 a 2 GPUs e cresça por caso de uso, não pelo catálogo.

Este artigo faz parte do [guia de infraestrutura para IA na empresa](https://blog.tyar.com.br/guia-infraestrutura-para-ia-na-empresa/).

## Por que hospitais estão levando a IA para dentro de casa?

A LGPD define como dado pessoal sensível o "dado referente à saúde", e o art. 11 limita o tratamento desses dados a hipóteses específicas, como a tutela da saúde em procedimento feito por profissionais e serviços de saúde. O §4º do mesmo artigo veda o compartilhamento de dados de saúde entre controladores para obter vantagem econômica, salvo exceções. O art. 46 exige medidas técnicas para proteger os dados contra acesso não autorizado, observadas "desde a fase de concepção do produto ou do serviço".

Na prática, enviar exames, laudos e prontuários a uma API externa exige contrato, avaliação de transferência e controle sobre o fornecedor. Rodar os modelos em servidores próprios elimina boa parte dessa cadeia. A análise jurídica geral está em [LLM on-premise e LGPD com dados sensíveis](https://blog.tyar.com.br/llm-on-premise-e-lgpd-dados-sensiveis/); aqui o foco é o hardware.

## Quais cargas de IA um hospital roda?

| Carga | Exemplos de ferramentas | Recurso que mais pesa |
|---|---|---|
| Segmentação de imagens (TC, RM) | TotalSegmentator, nnU-Net, MONAI | GPU e RAM; CPU no treino |
| Modelos multimodais (imagem + texto) | MedGemma | VRAM da GPU |
| LLM para laudos, resumos e prontuário | LLMs abertos servidos com vLLM | VRAM e banda de memória |
| Transcrição de consultas | Modelos de fala para texto | GPU de porte médio |
| Busca em protocolos e documentos (RAG) | Banco vetorial + LLM | VRAM, RAM e storage |

### Segmentação de imagens médicas

O TotalSegmentator segmenta mais de 100 estruturas anatômicas em tomografia e ressonância (117 classes na tarefa principal de TC e 50 na de RM). Ele funciona em CPU e GPU, em Linux, Windows e Mac. Para CPU, o projeto recomenda a opção `--fast`, que usa um modelo de menor resolução (3 mm em vez de 1,5 mm) e consome menos memória, ou `--roi_subset`, que limita as estruturas segmentadas. Os números de tempo e memória publicados pelo projeto foram medidos em uma RTX 3090, uma GPU de 24 GB.

O nnU-Net, framework por trás do TotalSegmentator e de muitos modelos acadêmicos, adapta o pipeline automaticamente a cada conjunto de dados. A documentação diz que a GPU é "fortemente recomendada para treino" e sugere ajustar o número de processos de aumento de dados (`nnUNet_n_proc_DA`) quando a GPU é rápida: em outras palavras, a CPU precisa alimentar a GPU. Como referência, o exemplo de sessão interativa do cluster do NIH para o nnU-Net reserva 1 GPU, 8 núcleos de CPU, 40 GB de RAM e 40 GB de disco local de rascunho.

Para levar esses modelos ao fluxo clínico, o MONAI Deploy empacota aplicações de IA (MONAI Application Package) para rodar on-premise ou na nuvem, com integração ao padrão DICOM. O MONAI, segundo a NVIDIA, passou de 650 mil downloads, e o NHS usou uma plataforma baseada nele em quatro hospitais que atendem 5 milhões de pacientes por ano.

### Modelos multimodais e LLMs clínicos

O MedGemma, do Google, é uma família de modelos abertos treinada com radiografias de tórax, dermatologia, oftalmologia e histopatologia. A primeira geração tem versões de 4B (multimodal) e 27B (texto e multimodal), com contexto de pelo menos 128 mil tokens. Para rodar as versões 27B sem quantização, o próprio Google indica que é preciso uma GPU de grande porte.

A geração atual, MedGemma 2, deixa o dimensionamento explícito:

| Modelo | GPU indicada pelo Google |
|---|---|
| MedGemma 2 E4B | 1 GPU de 24 GB (ex.: NVIDIA L4, RTX 4090) |
| MedGemma 2 26B MoE | 1 GPU de 80 GB ou mais (ex.: RTX PRO 6000, H100, A100) |

Esses números são para carregar o modelo. Com vários médicos usando ao mesmo tempo, o cache de contexto (KV cache) consome VRAM adicional, e laudos longos ou históricos de prontuário aumentam esse consumo. Para LLMs de texto em geral, os critérios de escolha estão em [como escolher GPU para IA pela VRAM](https://blog.tyar.com.br/melhor-gpu-para-treinar-ia-como-escolher-pela-vram/).

Um alerta importante: o Google afirma que o MedGemma "não é de grau clínico" e precisa ser adaptado e validado antes de ir para produção. O TotalSegmentator também declara que não é dispositivo médico. O hardware viabiliza testes e uso de apoio; o uso diagnóstico depende de validação e, conforme o caso, de regulação sanitária.

## Como dimensionar por porte da instituição

Os cenários abaixo combinam os requisitos publicados pelos projetos com a prática de separar cargas por GPU. São pontos de partida, não receitas fechadas.

| Cenário | Cargas | Configuração sugerida |
|---|---|---|
| Clínica de imagem ou grupo de pesquisa pequeno | TotalSegmentator, testes com MedGemma 2 E4B | Workstation com 1 GPU de 24 a 32 GB, 64 a 128 GB de RAM, NVMe local |
| Hospital de médio porte | Segmentação em lote, LLM para resumos de prontuário, transcrição | Servidor com 2 GPUs de 48 a 96 GB, 256 GB+ de RAM, storage central |
| Hospital-escola ou centro de pesquisa | Treino com nnU-Net, MedGemma 2 26B, RAG em protocolos | Servidor com 4 a 8 GPUs de 80 GB+, CPU com muitos núcleos, storage de alto desempenho |

Na mesa do radiologista pesquisador ou do cientista de dados clínico, uma [workstation para IA sob medida](https://workstations.tyar.com.br/) com GPU de 24 a 96 GB costuma bastar para segmentação e testes de modelos. Quando o serviço passa a atender vários setores, vale consolidar em servidor, e a decisão entre os dois está em [quando sair da workstation para um servidor GPU](https://blog.tyar.com.br/servidor-gpu-para-data-science-quando-sair-da-workstation/).

### Storage e rede: o volume que surpreende

Exames de imagem se acumulam rápido, e cada modelo treinado gera checkpoints e conjuntos de dados pré-processados. Separe três camadas: NVMe local para os dados de treino em uso, storage central para o acervo de estudos anonimizados e modelos, e integração com o PACS para a inferência em produção. Os critérios de capacidade e desempenho estão em [como dimensionar storage para IA](https://blog.tyar.com.br/storage-para-ia-como-dimensionar/).

### Segurança desde o projeto

O art. 46 da LGPD pede segurança desde a concepção. No hardware, isso se traduz em servidor em rede segregada, criptografia de disco, controle de acesso por perfil e registro de quem consultou o quê. Para cenários em que nem o administrador do servidor deve ver os dados em uso, há recursos de [confidential computing em GPU](https://blog.tyar.com.br/confidential-computing-gpu-para-ia-on-premise/).

## Erros comuns

1. **Usar modelo aberto direto no laudo.** Nenhum dos modelos citados é dispositivo médico pronto; a validação com dados da própria instituição é parte do projeto.
2. **Dimensionar só pela GPU.** Treinar segmentação com nnU-Net depende de CPU para aumento de dados e de RAM; GPU ociosa esperando a CPU é dinheiro parado.
3. **Ignorar a licença.** O TotalSegmentator tem tarefas com licença separada e algumas sem licença comercial; o MedGemma segue termos de uso próprios do Google.
4. **Misturar pesquisa e produção na mesma máquina.** Treino longo e inferência clínica disputam GPU. Separe por servidor, por GPU ou por fila.
5. **Esquecer o ciclo do dado.** Anonimização, retenção e descarte de exames usados em treino precisam estar definidos antes de comprar storage.

## Como a Tyar pode ajudar

A Tyar projeta, configura, entrega e dá suporte a workstations e servidores com GPU para IA, com mais de 25 anos de experiência e mais de 3.600 projetos. Ajudamos a dimensionar desde a workstation de um grupo de pesquisa em imagem médica até o servidor com várias GPUs que atende o hospital inteiro, com dados mantidos na sua infraestrutura. Veja as soluções de [Inteligência Artificial](https://tyar.com.br/produtos/inteligencia-artificial) e os [servidores de alta performance](https://tyar.com.br/produtos/servidores).

---

**Fontes:**

- [Lei 13.709/2018 (LGPD) – texto compilado, Planalto](https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm)
- [TotalSegmentator – repositório oficial](https://www.github.com/wasserth/TotalSegmentator)
- [nnU-Net – repositório oficial (MIC-DKFZ)](https://github.com/MIC-DKFZ/nnUNet)
- [nnU-Net – instalação e configuração](https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/getting-started/installation-and-setup.md)
- [NIH HPC: nnUNet on Biowulf](https://hpc.nih.gov/apps/nnUNet.html)
- [NVIDIA: MONAI introduces framework for deploying medical imaging AI apps](https://blogs.nvidia.com/blog/monai-deploy-framework-medical-imaging-ai-apps)
- [Google: MedGemma – Health AI Developer Foundations](https://developers.google.com/health-ai-developer-foundations/medgemma)
- [Google: MedGemma 1 model card](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card-v1)
- [Hugging Face: google/medgemma-27b-it](https://huggingface.co/google/medgemma-27b-it)
