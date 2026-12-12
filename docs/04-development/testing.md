# Estratégia de testes

## Objetivo

Garantir que mudanças possam ser reproduzidas e que falhas sejam atribuídas ao componente correto.

## Escopo

Testes de build, boot, hardware e regressão.

## Situação atual

Não existe primeiro boot DiscOS validado. Os testes são planejados.

## Informações confirmadas

- O cartão SD deve ser usado antes de qualquer alteração no armazenamento interno.
- Scripts destrutivos do firmware não podem ser executados.
- Logs e hashes devem acompanhar qualquer imagem testada.

## Hipóteses não verificadas

- Nenhuma hipótese substitui teste no dispositivo.

## Dependências

- Mídia SD e método de inicialização documentado.
- Console serial ou mecanismo de diagnóstico confirmado.
- Registro de resultados em `reverse-engineering/logs/`.

## Próximas atividades

- Criar testes estáticos para arquivos exigidos.
- Registrar o ambiente de build.
- Executar boot mínimo pelo SD.
- Validar cada periférico individualmente.

## Referências

- [ADR boot por SD](../05-decisions/ADR-0001-boot-from-sd.md)
- [Testing strategy existente](testing-strategy.md)
