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
