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
| FR-012 | O desenvolvimento inicial não deve exigir alterações no armazenamento interno. | Crítica | Regra de projeto |

## Observações

- FR-002 registra a estratégia de boot escolhida. A inicialização por SD do Android alternativo já foi demonstrada pelo responsável pelo projeto; a inicialização do DiscOS ainda precisa ser implementada.
- FR-006 não implica aceleração por GPU. Um framebuffer funcional é o primeiro objetivo.
- FR-008 depende da identificação completa do módulo, firmware, driver e subsistema de rede no kernel Linux escolhido.
