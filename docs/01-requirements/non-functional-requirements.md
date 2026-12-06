# Requisitos não funcionais

Identificadores: `NFR` (Non-Functional Requirement).

| ID | Categoria | Requisito | Critério/observação |
|---|---|---|---|
| NFR-001 | Recursos | O sistema deve operar com aproximadamente 383 MiB de RAM detectável. | Medir consumo real por etapa. |
| NFR-002 | Arquitetura | Binários devem ser compatíveis com ARMv7. | Validar ELF e ABI. |
| NFR-003 | Desempenho | Serviços em segundo plano devem ser mínimos. | Medir RAM, CPU e tempo de boot. |
| NFR-004 | Segurança | Não modificar armazenamento interno na fase inicial. | Testes e scripts devem operar no SD ou em imagens de arquivo. |
| NFR-005 | Recuperabilidade | Toda alteração de boot deve ter procedimento de recuperação documentado. | Backup verificado antes de qualquer gravação. |
| NFR-006 | Manutenibilidade | Configurações, patches e scripts devem ficar versionados. | Git e histórico de decisões. |
| NFR-007 | Reprodutibilidade | O ambiente de compilação deve ser documentado. | Registrar versões, hashes e configurações. |
| NFR-008 | Compatibilidade | Drivers devem corresponder ao SoC e aos periféricos reais. | Não presumir compatibilidade apenas pelo nome do dispositivo. |
| NFR-009 | Usabilidade | Interface deve ser adequada a tela pequena e toque. | Avaliar após vídeo e touchscreen. |
| NFR-010 | Confiabilidade | O sistema deve suportar ciclos repetidos de inicialização e desligamento. | Plano de testes de estabilidade. |

## Rastreabilidade

Os testes de aceitação correspondentes devem ser definidos antes da implementação de cada marco. Como referência:

- NFR-001: T-003 e T-012.
- NFR-002: T-001.
- NFR-003: T-012 e medições de memória documentadas.
- NFR-004 e NFR-005: revisão do procedimento de imagem SD e registros de ADR-0001.
- NFR-006 a NFR-008: registros de build, decisões arquiteturais e matriz de periféricos.
- NFR-009: T-007 e T-008.
- NFR-010: T-012.

## Restrições conhecidas

- CPU ARM Cortex-A9 / ARMv7.
- RAM reportada pelo Android: 392.396 KiB.
- Tela 1024 × 600.
- Kernel de referência muito antigo: Linux 2.6.34.
- GPU indicada como Mali-400, com pilha proprietária Android disponível na ROM.
- A disponibilidade de drivers mainline para todos os componentes ainda não foi estabelecida.
