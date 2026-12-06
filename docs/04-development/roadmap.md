# Roadmap do DiscOS

## Marco 0 — Especificação e engenharia reversa
**Estado:** em andamento.
**Objetivo:** estabelecer evidências verificáveis antes da implementação.

- [x] Definir o dispositivo-alvo físico: tablet CCE T77.
- [x] Confirmar boot Android alternativo pelo SD.
- [x] Extrair propriedades do Android alternativo Positivo YPY_AB7D, mantendo-as separadas da identificação do hardware CCE T77.
- [x] Identificar kernel 2.6.34.
- [x] Extrair configuração do kernel.
- [x] Analisar pacote de firmware e script instalador.
- [ ] Inventariar áudio, bateria, energia e periféricos ainda desconhecidos.
- [ ] Calcular hashes SHA-256 de todos os artefatos de referência.
- [ ] Versionar documentação e evidências.

## Marco 1 — Ambiente de compilação
**Dependência:** Marco 0, com as evidências mínimas de arquitetura e artefatos registradas.
- [ ] Instalar dependências no host Arch Linux.
- [ ] Baixar uma versão fixada do Buildroot.
- [ ] Criar configuração ARMv7 de referência.
- [ ] Construir toolchain e root filesystem mínimo.
- [ ] Documentar versões e hashes.
- [ ] Criar processo reproduzível de build.

## Marco 2 — Kernel e boot
**Dependência:** toolchain reproduzível definida no Marco 1.
- [ ] Localizar código-fonte do kernel Amlogic/fornecedor.
- [ ] Avaliar árvore original e patches.
- [ ] Definir formato de kernel exigido pelo bootloader.
- [ ] Preparar mídia SD de teste com backup dos dados existentes.
- [ ] Inicializar kernel e obter log completo.
- [ ] Montar root filesystem próprio.

## Marco 3 — Hardware essencial
**Dependência:** boot e console reproduzíveis no Marco 2.
- [ ] Console e armazenamento.
- [ ] Framebuffer 1024×600.
- [ ] Touchscreen.
- [ ] Wi-Fi.
- [ ] Áudio.
- [ ] Bateria e gerenciamento de energia.

## Marco 4 — Interface
**Dependência:** framebuffer e entrada validados no Marco 3.
- [ ] Medir memória em repouso.
- [ ] Comparar opções de toolkit/compositor.
- [ ] Implementar shell/interface inicial.
- [ ] Validar teclado virtual e rotação/orientação, se suportada.

## Marco 5 — Estabilização
**Dependência:** componentes essenciais validados e regressão disponível.
- [ ] Teste de inicialização repetida.
- [ ] Teste de suspensão/retomada, se suportado.
- [ ] Teste de bateria e temperatura.
- [ ] Teste prolongado de estabilidade.
- [ ] Documentar limitações conhecidas.

## Regra de avanço

Não avançar para uma camada superior enquanto a camada anterior não possuir um teste mínimo reproduzível. Não gravar o armazenamento interno como atalho para contornar falhas de boot pelo SD.
