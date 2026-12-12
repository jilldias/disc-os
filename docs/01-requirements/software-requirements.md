# Requisitos de software

## Objetivo

Registrar os requisitos técnicos para construir e inicializar o primeiro protótipo DiscOS.

## Escopo

Compilação cruzada, kernel, initramfs, bootloader compatível e ferramentas de diagnóstico.

## Situação atual

O protótipo ainda não foi compilado ou inicializado.

## Informações confirmadas

- Base de kernel declarada: Linux 2.6.34.14.
- Arquitetura do alvo: ARMv7.
- Configuração própria existe em `arch/arm/configs/discos_defconfig`.
- O cartão SD é a mídia inicial planejada para testes.

## Hipóteses não verificadas

- Uma toolchain ARM Linux EABI específica pode compilar integralmente o kernel legado.
- Buildroot pode ser integrado sem patches adicionais ao kernel/bootloader.
- BusyBox é adequado ao primeiro initramfs.

## Dependências

- Toolchain ARM EABI compatível.
- Make e utilitários GNU necessários ao kernel 2.6.34.
- U-Boot existente ou uma imagem U-Boot própria posteriormente validada.
- Initramfs mínimo.

## Próximas atividades

- Definir versões exatas da toolchain.
- Realizar o primeiro build em ambiente controlado.
- Criar initramfs mínimo.
- Comparar arquivos ELF, flags de compilação e ABI.

## Referências

- [Toolchain](../04-development/toolchain.md)
- [Build do kernel](../04-development/kernel-build.md)
- [Roadmap](../04-development/roadmap.md)
