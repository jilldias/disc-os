# Estratégia de testes

## Princípios

- Testar uma variável por vez.
- Salvar logs completos.
- Registrar hash da imagem testada.
- Repetir testes após cada alteração relevante.
- Diferenciar falha de bootloader, kernel, driver e userspace.
- Priorizar mídia SD e imagens em arquivo.
- Não testar scripts destrutivos do firmware original.

## Testes por etapa

| ID | Teste | Resultado esperado |
|---|---|---|
| T-001 | Validar arquitetura do kernel | Kernel ARM compatível com ARMv7 |
| T-002 | Inicializar kernel | Mensagens iniciais e identificação do SoC |
| T-003 | Detectar RAM | Memória reconhecida sem reserva inesperada |
| T-004 | Detectar SD | Dispositivo e partições enumerados |
| T-005 | Montar rootfs | Processo init iniciado |
| T-006 | Console | Shell acessível para diagnóstico |
| T-007 | Framebuffer | Imagem 1024×600 estável |
| T-008 | Touchscreen | Eventos coerentes e coordenadas calibráveis |
| T-009 | Wi-Fi | Interface operacional e associação bem-sucedida |
| T-010 | Áudio | Reprodução/captura, se hardware presente e suportado |
| T-011 | Energia | Estado de bateria e carregamento reportados |
| T-012 | Estabilidade | Ciclos repetidos sem travamento ou corrupção |

## Cobertura de requisitos

| Testes | Requisitos principais |
|---|---|
| T-001 a T-006 | FR-001 a FR-005 |
| T-007 | FR-006 e FR-009 |
| T-008 | FR-007 |
| T-009 | FR-008 |
| T-010, T-011 | requisitos pendentes de hardware e software |
| T-012 | FR-010 a FR-011 e NFR-003, NFR-010 |

## Registro de falhas

Cada falha deve conter:
- data;
- commit;
- hash SHA-256 da imagem;
- cartão SD utilizado;
- versão do bootloader conhecida;
- configuração de kernel;
- log serial/kernel;
- comportamento observado;
- hipótese;
- próximo teste isolado.

## Critério de aprovação

Um teste só é aprovado quando o resultado pode ser repetido e há evidência registrada. Uma inicialização bem-sucedida isolada não comprova estabilidade.
