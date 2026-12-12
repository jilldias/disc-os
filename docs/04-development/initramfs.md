# Initramfs

## Objetivo

Descrever o estágio planejado de initramfs mínimo para o primeiro boot do DiscOS.

## Escopo

Conteúdo mínimo, inicialização e montagem posterior.

## Situação atual

Nenhum initramfs foi gerado.

## Informações confirmadas

- O primeiro estágio planejado deve executar `/init`.
- BusyBox é uma opção a avaliar, não uma implementação existente.
- O cartão SD é o meio inicial planejado.

## Hipóteses não verificadas

- Initramfs integrado ao kernel é o formato mais adequado.
- BusyBox estático cabe e opera dentro dos limites de memória.

## Dependências

- Kernel compilado.
- BusyBox ou substituto mínimo.
- Console funcional.
- Dispositivos de armazenamento visíveis no kernel.

## Próximas atividades

- Definir `/init` mínimo.
- Adicionar montagem de proc, sysfs e dev.
- Criar imagem de teste separada do firmware original.
- Registrar logs do boot.

## Referências

- [Layout do sistema de arquivos](../02-architecture/filesystem-layout.md)
- [Estratégia de testes](testing.md)
