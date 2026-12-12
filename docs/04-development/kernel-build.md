# Build do kernel

## Objetivo

Registrar o procedimento previsto para build e a situação real da compilação.

## Escopo

Configuração, compilação, imagem U-Boot e artefatos gerados.

## Situação atual

A configuração inicial foi gerada, mas o primeiro build completo ainda não foi realizado.

## Informações confirmadas

- Base: `j1nx/Openlinux.Amlogic.M3`, Linux 2.6.34.14.
- Configuração base experimental: `meson_reff03_defconfig`.
- Configuração própria: `arch/arm/configs/discos_defconfig`.
- `.config` está preservado.

## Hipóteses não verificadas

- As ferramentas atuais compilam integralmente o kernel legado.
- A configuração contém todos os dispositivos necessários.
- Um mecanismo de imagem U-Boot é compatível com o boot atual.

## Dependências

- Toolchain ARM Linux EABI definida.
- Configuração revisada.
- Espaço em disco e logs de build.

## Próximas atividades

1. Registrar toolchain e ambiente.
2. Restaurar ou gerar `discos_defconfig` explicitamente.
3. Executar `make ARCH=arm`.
4. Registrar erros e artefatos sem declarar sucesso no hardware.
5. Separar patches das fontes originais.

## Referências

- [Kernel architecture](../02-architecture/kernel-architecture.md)
- [Toolchain](toolchain.md)
