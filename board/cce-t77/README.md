# Board CCE T77

## Objetivo

Manter adaptações, configuração e evidências específicas do tablet físico CCE T77 separadas da árvore original do kernel.

## Escopo

Configurações de placa, patches rastreáveis e inventário físico.

## Situação atual

Não foi confirmado que o CCE T77 usa exatamente a placa F03. Configuração F03 é usada apenas como base experimental.

## Conteúdo

- `configuration/`: arquivos de configuração específicos do board, quando forem validados.
- `patches/`: patches versionados para adaptações do kernel.
- `hardware/`: registros e dados físicos que não podem ser inferidos do firmware.

## Restrições

- Não alterar código herdado sem justificativa técnica.
- Não afirmar compatibilidade sem boot/teste no dispositivo.
- Não gravar firmware ou modificar armazenamento interno.

## Referências

- [Inventário de hardware](../../docs/03-hardware/hardware-inventory.md)
- [Seleção da base do kernel](../../docs/05-decisions/kernel-base-selection.md)
