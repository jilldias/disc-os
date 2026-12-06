# Referências e fontes

## Evidências primárias do projeto

1. Tablet físico CCE T77 em execução com a imagem Android alternativa Positivo YPY_AB7D: propriedades Android, `/proc/cpuinfo`, `/proc/meminfo`, `uname -a`, `/proc/partitions`, `/proc/fb`, eventos de entrada e configuração do kernel. As propriedades `YPY_AB7D` e `Positivo` são metadados do firmware alternativo, não a identificação comercial do tablet.
2. Pacote de firmware Android alternativo Positivo YPY (`DesbloqueioTabletInstitucional.rar`), utilizado como referência para colocar o CCE T77 em funcionamento e analisado localmente:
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

- Buildroot Manual: https://buildroot.org/downloads/manual/manual.html
- Linux Kernel Documentation: https://docs.kernel.org/
- U-Boot Documentation: https://docs.u-boot.org/
- Linux framebuffer: https://docs.kernel.org/fb/
- Linux input subsystem: https://docs.kernel.org/input/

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
