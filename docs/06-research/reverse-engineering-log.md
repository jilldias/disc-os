# Diário de engenharia reversa

As entradas abaixo distinguem resultados observados do firmware alternativo de decisões e atividades futuras. Nenhuma entrada representa automaticamente compatibilidade com o kernel ou o userspace do DiscOS.

## Registro 001 — Identificação do Android

**Contexto:** tablet físico CCE T77 em funcionamento por meio de uma imagem Android alternativa da Positivo.

**Resultado:** a imagem Android reporta modelo `YPY_AB7D`, Android 4.0.4, ABI `armeabi-v7a`, plataforma `meson3` e placa `f03ref_NX`.

**Evidências:** propriedades Android consultadas via ADB. Esses identificadores descrevem o firmware/ambiente de software utilizado e não alteram a identificação do aparelho físico como CCE T77.

## Registro 002 — CPU, kernel e memória

**Resultado:** ARMv7, CPU part `0xc09` (Cortex-A9), kernel Linux 2.6.34, RAM reportada de 392396 kB.

**Evidências:** `/proc/cpuinfo`, `uname -a`, `/proc/meminfo`.

## Registro 003 — Armazenamento

**Resultado:** dispositivo `cardblkinand` com partições numeradas. Partições 7, 8, 9 e 10 observadas montadas como `/system`, `/cache`, `/data` e `/mnt/sdcard`, respectivamente.

**Limitação:** o nome do dispositivo não basta para determinar a tecnologia física exata. Partições 1 a 6 ainda não foram identificadas individualmente.

## Registro 004 — Framebuffer e tela

**Resultado:** `fb0` com resolução 1024×600, 32 bits por pixel, driver `mesonfb.0`, tamanho virtual 1024×1200.

## Registro 005 — Entrada

**Resultado:** `event2` identificado como `elan-touchscreen`, com eventos físicos observados. `event1` identificado como `IT7260`, ainda requer teste físico independente.

## Registro 006 — Configuração do kernel

**Resultado:** `/proc/config.gz` copiado para `/data/local/tmp/kernel-config.gz`, transferido via ADB e validado com `gzip -t`.

**Opções relevantes:** `CONFIG_ARCH_MESON3=y`, `CONFIG_MALI400=m`, `CONFIG_UMP=m`, `CONFIG_FB_AM=y`, `CONFIG_INPUT_EVDEV=y`, `CONFIG_SD_MMC=y`, suporte a ext2/ext3/ext4 e VFAT.

## Registro 007 — Análise do pacote DesbloqueioTabletInstitucional.rar

**Conteúdo identificado:** instalador shell, bootloader U-Boot Amlogic, ambiente de boot, kernel principal, kernels recovery, imagem de logo e arquivo `system.tar.gz`.

**Contexto:** pacote de firmware Android alternativo Positivo YPY_AB7D utilizado no CCE T77.

**Resultado importante:** `images/uImage` contém Linux 2.6.34, ARM, compilação `#2 PREEMPT Fri Jun 28 18:02:25 BRT 2013`, correspondente à identificação observada no tablet.

**Ambiente U-Boot:** `bootcmd` executa leituras MMC e `bootm`; `loadaddr=0x82000000`; `chipname=8726m3`; `bootdelay=1`.

**Instalador:** `bin/install.sh` grava ambiente de boot, bootloader e kernels em dispositivos de bloco, formata partições Android e extrai `system.tar.gz`. Não executar no dispositivo como teste.

**Integridade:** o pacote inclui `images/checksum` com MD5 dos artefatos principais. Isso permite verificar consistência interna do pacote, não autenticidade de origem.

## Registro 008 — Boot pelo SD

**Resultado:** o responsável pelo projeto confirmou por teste que o tablet inicia uma versão alternativa do Android a partir do cartão SD.

**Decisão:** SD é a mídia inicial de desenvolvimento do DiscOS. Não repetir a investigação da capacidade de boot; documentar a capacidade como confirmada. O formato específico necessário para uma imagem Linux DiscOS ainda deverá ser respeitado.

## Próximas atividades

- [ ] Calcular SHA-256 dos artefatos extraídos.
- [ ] Inspecionar metadados ELF dos módulos `.ko`.
- [ ] Inventariar áudio, bateria, gerenciamento de energia e demais periféricos.
- [ ] Localizar código-fonte do kernel do fornecedor.
- [ ] Comparar suporte da árvore original com kernels mais recentes.
- [ ] Construir primeiro root filesystem ARMv7.
