# Seleção da base do kernel

## Objetivo

Documentar a origem da base de kernel e suas três classificações.

## Escopo

Código original, configuração F03, configuração DiscOS e adaptações futuras.

## Situação atual

A árvore `j1nx/Openlinux.Amlogic.M3` foi selecionada; a configuração F03 foi usada como base experimental.

## Informações confirmadas

- Versão declarada: Linux 2.6.34.14.
- A configuração F03 existe como `meson_reff03_defconfig`.
- `discos_defconfig` existe na configuração própria.
- `.config` está preservado na raiz da árvore.
- Não existe confirmação de que a placa física seja F03.

## Hipóteses não verificadas

- Qual configuração representa corretamente os periféricos físicos.
- Quais drivers podem ser habilitados sem patches adicionais.

## Dependências

- Evidência da placa e dos periféricos.
- Toolchain compatível.
- Patches isolados para adaptações específicas.

## Próximas atividades

- Comparar configuração F03 e configuração própria.
- Investigar diferenças de armazenamento e framebuffer.
- Criar patches rastreáveis antes de alterar código herdado.

## Referências

- [Arquitetura do kernel](../02-architecture/kernel-architecture.md)
- [Build do kernel](../04-development/kernel-build.md)
