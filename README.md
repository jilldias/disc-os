# DiscOS

Sistema operacional Linux experimental para o tablet CCE T77 / Positivo YPY_AB7D.

## Objetivo

Investigar, documentar e desenvolver uma distribuição Linux adaptada ao hardware Amlogic Meson3 do tablet. O desenvolvimento começa pela mídia SD, preservando o armazenamento interno e a instalação Android existente.

## Estado do projeto

**Fase atual:** especificação e engenharia reversa.

- [x] Identificação inicial da plataforma e do kernel Android.
- [x] Confirmação prática de inicialização pelo cartão SD (relato e teste do responsável pelo projeto).
- [x] Análise estática do pacote `DesbloqueioTabletInstitucional.rar`.
- [x] Inventário preliminar de CPU, RAM, tela, GPU, touchscreen e Wi-Fi.
- [ ] Identificação completa dos controladores de áudio, bateria, energia e demais periféricos.
- [ ] Definição da estratégia de kernel e boot para o protótipo Linux.
- [ ] Primeiro root filesystem Linux inicializável em SD.
- [ ] Testes de console, framebuffer, touchscreen e rede.

## Estrutura

- `docs/00-project-overview.md`: visão geral.
- `docs/01-requirements/`: requisitos e casos de uso.
- `docs/02-architecture/`: arquitetura, pilha de software e inicialização.
- `docs/03-hardware/`: inventário e compatibilidade.
- `docs/04-development/`: ambiente, roadmap e testes.
- `docs/05-decisions/`: decisões arquiteturais (ADRs).
- `docs/06-research/`: fontes e diário de engenharia reversa.

## Princípio de segurança

Não gravar bootloader, tabela de partições, kernel ou sistema de arquivos no armazenamento interno durante a fase inicial. O cartão SD será o meio de desenvolvimento e teste. Qualquer procedimento que possa alterar o armazenamento interno exige backup verificável, plano de recuperação e aprovação explícita.

## Terminologia

- **Confirmado:** observado diretamente no dispositivo ou identificado de forma inequívoca em artefato analisado.
- **Indício:** evidência técnica que sugere uma conclusão, mas ainda não a prova.
- **Pendente:** informação que precisa de teste ou documentação adicional.
