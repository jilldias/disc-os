# Requisitos funcionais

Os requisitos são identificados por `FR` (Functional Requirement).

| ID | Requisito | Prioridade | Estado |
|---|---|---:|---|
| FR-001 | O DiscOS deve inicializar no tablet físico CCE T77. | Crítica | Pendente |
| FR-002 | O primeiro método de inicialização deve utilizar cartão SD. | Crítica | Estratégia definida; DiscOS ainda não testado |
| FR-003 | O sistema deve montar um root filesystem próprio. | Crítica | Pendente |
| FR-004 | O sistema deve disponibilizar console para diagnóstico. | Alta | Pendente |
| FR-005 | O sistema deve reconhecer a memória e o armazenamento disponíveis. | Alta | Pendente |
| FR-006 | O sistema deve apresentar imagem na tela de 1024 × 600. | Alta | Pendente |
| FR-007 | O sistema deve receber eventos do touchscreen. | Alta | Pendente |
| FR-008 | O sistema deve oferecer conectividade Wi-Fi, se o driver e firmware forem compatíveis. | Média | Pendente |
| FR-009 | O sistema deve permitir iniciar uma interface gráfica leve. | Média | Pendente |
| FR-010 | O sistema deve oferecer um mecanismo de desligamento seguro. | Média | Pendente |
| FR-011 | O sistema deve permitir registrar logs de inicialização e falhas. | Alta | Pendente |
| FR-012 | O desenvolvimento inicial não deve exigir alterações no armazenamento interno. | Crítica | Decisão adotada |

## Rastreabilidade mínima

| Requisito | Arquitetura relacionada | Teste relacionado |
|---|---|---|
| FR-001, FR-002 | ADR-0001; processo de inicialização | T-001, T-002 |
| FR-003 | Root filesystem e initramfs/rootfs | T-005 |
| FR-004 | Console e mecanismo de init | T-006 |
| FR-005 | Drivers de armazenamento e memória | T-003, T-004 |
| FR-006 | Framebuffer Amlogic | T-007 |
| FR-007 | Subsistema de entrada evdev | T-008 |
| FR-008 | Pilha Wi-Fi e firmware | T-009 |
| FR-009 | Pilha gráfica a validar | T-007 |
| FR-010 | Política de init e desligamento | T-012 |
| FR-011 | Registro de logs | T-002, T-012 |
| FR-012 | ADR-0001 | revisão do procedimento e teste do cartão SD |

## Observações

- FR-002 registra a estratégia de boot escolhida. A inicialização por SD do Android alternativo já foi demonstrada pelo responsável pelo projeto; a inicialização do DiscOS ainda precisa ser implementada.
- FR-006 não implica aceleração por GPU. Um framebuffer funcional é o primeiro objetivo.
- FR-008 depende da identificação completa do módulo, firmware, driver e subsistema de rede no kernel Linux escolhido.
