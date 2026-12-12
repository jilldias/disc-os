# Ambiente de desenvolvimento

## Objetivo

Definir o ambiente necessário para compilar e registrar o desenvolvimento do kernel e dos componentes DiscOS.

## Escopo

Sistema hospedeiro, ferramentas, repositório e procedimentos de registro.

## Situação atual

Há um host Linux em uso, mas versões exatas ainda não foram consolidadas neste documento.

## Informações confirmadas

- O repositório contém a árvore Linux vendorizada em `kernel/amlogic-meson3-vendor/`.
- A configuração própria está em `arch/arm/configs/discos_defconfig`.
- Mídia SD deve ser usada para testes iniciais.

## Hipóteses não verificadas

- Distribuição e versões do host são reproduzíveis em outros computadores.
- O GNU Make disponível é compatível com o kernel legado.

## Dependências

- Git.
- Toolchain ARM Linux EABI.
- Make, bison, flex e headers do host necessários.
- Procedimento de limpeza e build documentado.

## Próximas atividades

- Registrar versões efetivamente instaladas.
- Testar o ambiente em build incremental.
- Adicionar scripts somente após estabilizar os comandos manuais.

## Referências

- [Toolchain](toolchain.md)
- [Build do kernel](kernel-build.md)
- [Ambiente existente](build-environment.md)
