# Restrições

## Objetivo

Registrar restrições técnicas e operacionais que não devem ser violadas durante o desenvolvimento.

## Escopo

Preservação do código-fonte, segurança do armazenamento e validade das afirmações técnicas.

## Situação atual

As restrições são definidas e estão sendo respeitadas.

## Informações confirmadas

- A árvore original do kernel deve ser preservada.
- `.config` e `discos_defconfig` são arquivos preservados.
- O armazenamento interno não deve ser modificado na fase inicial.
- O firmware alternativo não identifica comercialmente o CCE T77.

## Hipóteses não verificadas

- Nenhuma; estas são regras operacionais do projeto.

## Dependências

- Hardware de teste com recuperação documentada.
- Mídia SD separada para ciclos de boot.
- Registro de logs e hashes das imagens testadas.

## Próximas atividades

- Revisar scripts antes de executar qualquer operação de mídia.
- Confirmar procedimentos seguros de recuperação.
- Evitar atribuição de compatibilidade sem teste no dispositivo.

## Referências

- [Estratégia de testes](../04-development/testing.md)
- [ADR boot por SD](../05-decisions/ADR-0001-boot-from-sd.md)
