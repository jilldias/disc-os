# Toolchain

## Objetivo

Definir os requisitos da cadeia de compilação cruzada para Linux 2.6.34 ARMv7.

## Escopo

Compilador, binutils, libc de usuário e flags de build.

## Situação atual

Nenhuma toolchain foi definida ou validada por build completo.

## Informações confirmadas

- O alvo é ARMv7/Cortex-A9.
- A toolchain deve produzir Linux EABI.
- `arm-none-eabi` não é substituto direto para aplicações Linux.

## Hipóteses não verificadas

- Versões modernas mantêm compatibilidade com kernel 2.6.34.
- GCC de uma distribuição específica compila a árvore sem patch.

## Dependências

- GCC cruzado ARM com suporte a `linux-eabi`.
- Binutils cruzados.
- Headers ou libc compatíveis para userspace posterior.

## Próximas atividades

- Avaliar toolchains candidatas.
- Registrar prefixo, versão e flags utilizadas.
- Executar testes mínimos de compilação do kernel.
- Não habilitar opções até verificar implementações e dependências.

## Referências

- [Ambiente de desenvolvimento](development-environment.md)
- [Build do kernel](kernel-build.md)
