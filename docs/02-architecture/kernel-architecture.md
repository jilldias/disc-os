# Arquitetura do kernel

## Objetivo

Descrever a relação entre a árvore de kernel original, as configurações disponíveis e as adaptações DiscOS.

## Escopo

Estrutura do kernel vendorizado, configuração base F03 e pontos de adaptação.

## Situação atual

Linux 2.6.34.14 foi selecionado da árvore `j1nx/Openlinux.Amlogic.M3`. Uma configuração inicial foi criada, mas não foi validada por build ou boot.

## Informações confirmadas

- Código original preservado em [kernel/amlogic-meson3-vendor](../../kernel/amlogic-meson3-vendor/).
- Configuração F03 preservada como `meson_reff03_defconfig`.
- Configuração própria preservada como `arch/arm/configs/discos_defconfig`.
- `.config` permanece disponível na raiz da árvore.
- `CONFIG_SDIO` e `CONFIG_INAND` estão definidos; `CONFIG_MMC` está desabilitado na configuração própria.

## Hipóteses não verificadas

- A configuração F03 corresponde à placa CCE T77.
- Os drivers Amlogic existentes podem reconhecer o armazenamento físico.
- A porta UART disponível é a porta AO.
- A opção de framebuffer atende 1024 × 600.

## Dependências

- Toolchain ARM EABI.
- Implementação dos drivers Amlogic.
- Patches específicos isolados e rastreáveis.

## Próximas atividades

1. Revisar configuração F03 e configuração DiscOS.
2. Investigar `drivers/amlogic/cardreader/`.
3. Investigar console UART.
4. Portar ou recuperar o driver Elan.
5. Adaptar o framebuffer.
6. Executar o primeiro build sem modificações arbitrárias.

## Referências

- [Seleção da base do kernel](../05-decisions/kernel-base-selection.md)
- [Build do kernel](../04-development/kernel-build.md)
- [Investigação de drivers](../06-research/driver-investigation.md)
