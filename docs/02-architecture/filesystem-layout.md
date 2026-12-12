# Layout do sistema de arquivos

## Objetivo

Definir o layout planejado do protótipo e separar origem do sistema, configuração de desenvolvimento e dados persistentes.

## Escopo

Estrutura de boot, initramfs e sistema de arquivos raiz.

## Situação atual

Nenhum root filesystem DiscOS foi gerado.

## Informações confirmadas

- A primeira inicialização prevista usa kernel e initramfs.
- O cartão SD é a mídia inicial de teste.
- O armazenamento interno deve permanecer intacto.

## Hipóteses não verificadas

- Um único initramfs integrado ao kernel será suficiente no primeiro estágio.
- BusyBox poderá fornecer o ambiente mínimo.
- Uma partição separada em SD será necessária para persistência posterior.

## Dependências

- U-Boot capaz de localizar e carregar a imagem.
- Driver de cartão SD compatível.
- Driver de console para diagnóstico.

## Próximas atividades

- Definir o conteúdo mínimo do initramfs.
- Documentar os pontos de montagem planejados.
- Testar montagem de root filesystem pelo SD.

## Referências

- [Processo de inicialização](boot-process.md)
- [Initramfs](../04-development/initramfs.md)
