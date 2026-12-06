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

## Restrições conhecidas

- CPU ARM Cortex-A9 / ARMv7.
- RAM reportada pelo Android: 392.396 KiB.
- Tela 1024 × 600.
- Kernel de referência muito antigo: Linux 2.6.34.
- GPU indicada como Mali-400, com pilha proprietária Android disponível na ROM.
- A disponibilidade de drivers mainline para todos os componentes ainda não foi estabelecida.
