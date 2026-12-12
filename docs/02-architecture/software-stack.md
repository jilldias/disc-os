# Pilha de software

| Camada | Opção inicial | Situação |
|---|---|---|
| Arquitetura | ARMv7 / Cortex-A9 | Confirmada |
| Bootloader | U-Boot Amlogic | Presente no pacote de firmware; detalhes do boot SD a documentar |
| Kernel | Linux 2.6.34.14 | Árvore vendorizada selecionada em `kernel/amlogic-meson3-vendor/`; build ainda não realizado |
| Build system | Buildroot | Candidato recomendado para protótipo |
| C library | A definir conforme Buildroot e compatibilidade | Pendente |
| Init | A definir | Decisão pendente; BusyBox init é uma opção a avaliar por consumo e adequação |
| Console | getty/console Linux | Primeiro objetivo funcional |
| Vídeo | framebuffer | Primeiro objetivo de vídeo |
| GPU | Mali-400 | Aceleração não validada fora do Android |
| Entrada | evdev | Controladores e mapeamentos a validar |
| Rede | wpa_supplicant + ferramentas mínimas | Depende de driver/firmware |
| Interface gráfica | A definir após validação de vídeo e toque | Pendente |

## Buildroot

Buildroot é uma ferramenta para gerar toolchain, kernel (quando integrado), bootloader (quando suportado/configurado), pacotes e root filesystem para sistemas embarcados. No DiscOS, a primeira utilização será construir um root filesystem mínimo ARMv7 e registrar a configuração.

Manual oficial: https://buildroot.org/downloads/manual/manual.html

Buildroot permanece como candidato, não como decisão aceita. Qualquer aceite formal deve ser registrado em ADR após validação do ambiente de compilação e integração do kernel.

## Política de seleção

Não adicionar componentes por conveniência antes de comprovar que são necessários. A RAM limitada torna o consumo de memória uma restrição de arquitetura. Cada serviço adicional deve justificar seu custo.
