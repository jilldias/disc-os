# Referências e fontes

## Evidências primárias do projeto

1. Tablet CCE T77 / YPY\_AB7D em execução: propriedades Android, `/proc/cpuinfo`, `/proc/meminfo`, `uname -a`, `/proc/partitions`, `/proc/fb`, eventos de entrada e configuração do kernel.

2. Pacote android-positivo-ypy`.rar`, analisado localmente:

   - `images/uImage`

   - `images/uImage_recovery`

   - `images/u-boot-aml-ucl.bin`

   - `images/bootenv.img`

   - `images/system.tar.gz`

   - `images/checksum`

   - `bin/install.sh`

   - `images/fixup_system.sh`

3. Arquivo `kernel-config.gz` extraído de `/proc/config.gz` do dispositivo e descompactado para `kernel-config`.

## Documentação técnica

- Buildroot Manual: [https://buildroot.org/downloads/manual/manual.html](https://buildroot.org/downloads/manual/manual.html)

- Linux Kernel Documentation: [https://docs.kernel.org/](https://docs.kernel.org/)

- U-Boot Documentation: [https://docs.u-boot.org/](https://docs.u-boot.org/)

- Linux framebuffer: [https://docs.kernel.org/fb/](https://docs.kernel.org/fb/)

- Linux input subsystem: [https://docs.kernel.org/input/](https://docs.kernel.org/input/)

## Política de referência

Para cada nova fonte, registrar:

- título;

- autor/organização;

- URL;

- data de acesso;

- versão/commit;

- afirmação que a fonte sustenta;

- limitações ou divergências.

Não registrar uma hipótese como fato apenas porque aparece em fórum ou em uma configuração genérica de kernel.

