# Conectividade

## Objetivo

Registrar o estado conhecido de Wi-Fi, Bluetooth e interfaces de comunicação.

## Escopo

Dispositivos USB e periféricos de rede observados no firmware alternativo.

## Situação atual

A identificação foi realizada apenas no firmware alternativo. Nenhuma rede foi validada no DiscOS.

## Informações confirmadas

- Interface Wi-Fi `wlan0` observada.
- Driver Android `rtl8192cu`; identificador USB `0bda:8176`.
- Bluetooth foi mencionado em configurações anteriores, mas não possui evidência suficiente neste repositório.

## Hipóteses não verificadas

- Variante exata do chipset Wi-Fi.
- Compatibilidade do módulo `8192cu.ko` com Linux 2.6.34.14.
- Presença física e controlador Bluetooth.

## Dependências

- Firmware proprietário ou binário compatível.
- Driver adequado à versão do kernel.
- Infraestrutura USB/SDIO da plataforma.

## Próximas atividades

- Confirmar hardware físico.
- Verificar origem e compatibilidade dos módulos.
- Testar enumeração USB no kernel DiscOS.

## Referências

- [Matriz de periféricos](peripheral-compatibility.md)
- [Análise de firmware](../06-research/firmware-analysis.md)
