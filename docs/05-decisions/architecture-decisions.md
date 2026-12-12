# Decisões de arquitetura

## Objetivo

Consolidar decisões de arquitetura já registradas e separar propostas de decisões aceitas.

## Escopo

Estratégia de boot, build, preservação e organização.

## Situação atual

- ADR-0001: boot inicial por cartão SD, aceita.
- ADR-0002: Buildroot como candidato para o protótipo, proposta não aceita.

## Informações confirmadas

- O desenvolvimento inicial preserva o armazenamento interno.
- O firmware alternativo confirmou um caminho de boot por SD.
- Buildroot não foi definido como implementação adotada.

## Hipóteses não verificadas

- Nenhuma decisão pode antecipar compatibilidade do hardware antes do build e boot.

## Dependências

- Evidências documentadas de boot e diagnóstico.
- Testes reproduzíveis.

## Próximas atividades

- Aprovar ou rejeitar decisões somente com evidência.
- Criar novos ADRs para toolchain, initramfs e bootloader próprio.

## Referências

- [ADR boot por SD](ADR-0001-boot-from-sd.md)
- [ADR Buildroot](ADR-0002-build-system.md)
