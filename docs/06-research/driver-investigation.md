# Investigação de drivers

## Objetivo

Rastrear subsistemas de kernel que ainda exigem investigação.

## Escopo

Armazenamento, UART, Elan, framebuffer e periféricos.

## Situação atual

Todas as investigações estão pendentes ou em andamento; nenhum periférico foi validado no DiscOS.

## Informações confirmadas

- Árvore contém `drivers/amlogic/cardreader/`.
- `CONFIG_SDIO` e `CONFIG_INAND` existem na configuração própria.
- `CONFIG_MMC` está desabilitado.
- O controlador Elan não possui implementação correspondente confirmada na árvore atual.
- A tela exige adaptação para 1024 × 600.

## Hipóteses não verificadas

- Padrões do driver Amlogic podem ser suficientes para o CCE T77.
- UART e porta AO estão disponíveis na placa.
- O framebuffer F03 pode ser adaptado por mudanças de configuração.

## Dependências

- Código original preservado.
- Evidência de hardware e logs.
- Patches rastreáveis.

## Próximas atividades

- Investigar cardreader e diferenças de configuração.
- Confirmar porta UART utilizada.
- Buscar ou portar implementação Elan.
- Adaptar framebuffer e validar temporização.
- Verificar toolchain antes de afirmar build válido.

## Referências

- [Armazenamento](../03-hardware/storage.md)
- [Touchscreen](../03-hardware/touchscreen.md)
- [Arquitetura do kernel](../02-architecture/kernel-architecture.md)
