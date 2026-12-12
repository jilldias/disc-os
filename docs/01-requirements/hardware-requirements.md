# Requisitos de hardware

## Objetivo

Documentar os requisitos mínimos e conhecidos da plataforma CCE T77.

## Escopo

Este documento cobre CPU, memória, vídeo, entrada, armazenamento, rede e periféricos relevantes ao desenvolvimento do DiscOS.

## Situação atual

Os requisitos estão parcialmente definidos por observação do firmware alternativo. Alguns componentes ainda não foram validados no kernel DiscOS.

## Informações confirmadas

- Tablet físico-alvo: CCE T77.
- Amlogic Meson3/8726M.
- Cortex-A9 ARMv7.
- Linux do firmware alternativo: 2.6.34.
- RAM detectada pelo kernel: aproximadamente 392396 kB.
- Painel TTL: 1024 × 600.
- Touchscreen Elan observado em `event2`.
- Wi-Fi USB da família RTL8188 observado como 0bda:8176.

## Hipóteses não verificadas

- A configuração F03 representa exatamente a placa do CCE T77.
- O armazenamento interno é eMMC físico.
- O framebuffer exige temporizações idênticas às obtidas no firmware.
- Os módulos Mali, Wi-Fi e Elan são compatíveis com o kernel DiscOS.

## Dependências

- Evidências de `/proc/cpuinfo`, `/proc/meminfo`, `/proc/partitions` e `getevent`.
- Configuração recuperada do firmware original.
- Disponibilidade de cartões SD para testes iniciais.

## Próximas atividades

- Confirmar a placa física e o controlador de armazenamento.
- Medir temporização e formato do framebuffer.
- Identificar o controlador UART.
- Testar os periféricos sem modificar o armazenamento interno.

## Referências

- [Inventário de hardware](../03-hardware/hardware-inventory.md)
- [Análise de firmware](../06-research/firmware-analysis.md)
- [Discos em configuração](../../kernel/amlogic-meson3-vendor/arch/arm/configs/discos_defconfig)
