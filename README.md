# DiscOS

Sistema operacional Linux experimental desenvolvido para o tablet físico CCE T77. A imagem Android Positivo YPY (`YPY_AB7D`) foi utilizada como firmware alternativo para colocar o tablet em funcionamento e investigar o hardware; ela não identifica o fabricante nem o modelo físico do aparelho.

## Objetivo

Investigar, documentar e desenvolver uma distribuição Linux adaptada ao hardware do tablet físico CCE T77, cuja plataforma observada no firmware alternativo é Amlogic Meson3. As informações do ambiente Android YPY_AB7D são metadados desse firmware e não constituem identificação comercial do tablet. O desenvolvimento começa pela mídia SD, preservando o armazenamento interno e a instalação Android existente.

## Estado do projeto

**Fase atual:** especificação e engenharia reversa.

- [x] Identificação inicial da plataforma e do kernel Android.
- [x] Confirmação prática de inicialização pelo cartão SD (relato e teste do responsável pelo projeto).
- [x] Análise estática do pacote `DesbloqueioTabletInstitucional.rar`.
- [x] Inventário preliminar de CPU, memória, tela, GPU, touchscreen e Wi-Fi.
- [ ] Identificação completa dos controladores de áudio, bateria, energia e demais periféricos.
- [ ] Definição da estratégia de kernel e boot para o protótipo Linux.
- [ ] Primeiro root filesystem Linux inicializável em SD.
- [ ] Testes de console, framebuffer, touchscreen e rede.

## Evidências visuais da investigação

As imagens abaixo registram o ambiente Android alternativo Positivo YPY (`YPY_AB7D`) que foi utilizado para colocar o CCE T77 em funcionamento e coletar informações. Elas são evidências da investigação realizada no firmware alternativo, não do sistema DiscOS, e não identificam o fabricante ou o modelo comercial do hardware físico.

### Tela inicial

![Tela inicial do Android alternativo no CCE T77](assets/tela-inicial.jpeg)

### Menu de aplicativos

![Menu de aplicativos do Android alternativo no CCE T77](assets/menu.jpeg)

### Informações de sistema

![Tela Sobre o tablet com Android 4.0.4, YPY_AB7D e kernel 2.6.34](assets/about.jpeg)

A tela **Sobre o tablet** confirma visualmente parte das propriedades já registradas na documentação: Android 4.0.4, número de modelo `YPY_AB7D`, kernel `2.6.34` e tamanho de memória reportado como 383 MB. Essa tela não estabelece compatibilidade automática com uma futura distribuição DiscOS.

## Estrutura

- [`docs/00-project-overview.md`](docs/00-project-overview.md): visão geral.
- [`docs/01-requirements/`](docs/01-requirements/): requisitos e casos de uso.
- [`docs/02-architecture/`](docs/02-architecture/): arquitetura, pilha de software e inicialização.
- [`docs/03-hardware/`](docs/03-hardware/): inventário e compatibilidade.
- [`docs/04-development/`](docs/04-development/): ambiente, roadmap e testes.
- [`docs/05-decisions/`](docs/05-decisions/): decisões arquiteturais (ADRs).
- [`docs/06-research/`](docs/06-research/): fontes e diário de engenharia reversa.

## Princípios de segurança e rastreabilidade

Não gravar bootloader, tabela de partições, kernel ou sistema de arquivos no armazenamento interno durante a fase inicial. O cartão SD será o meio de desenvolvimento e teste. Qualquer procedimento que possa alterar o armazenamento interno exige backup verificável, plano de recuperação e aprovação explícita.

- Documentos técnicos devem distinguir:
- **Confirmado:** observado diretamente ou validado experimentalmente.
- **Evidência indireta:** indicado por arquivos, configurações ou comportamento, ainda sem teste direto.
- **Hipótese:** explicação plausível ainda não confirmada.
- **Pendente:** investigação ou teste necessário.
- **Decisão:** escolha formalmente adotada.

Esta terminologia não é intercambiável: compatibilidade de periféricos não é presumida pela presença de um driver no kernel Android.
