# Inventário de hardware

## Identificação geral

**Dispositivo físico-alvo:** tablet CCE T77. O Android Positivo YPY_AB7D foi utilizado como firmware alternativo para fazer o tablet funcionar e realizar a coleta inicial. Portanto, `YPY_AB7D` e o fabricante Positivo descrevem a imagem Android/ambiente de software utilizado, não a identidade comercial do hardware CCE T77.


| Item | Valor | Evidência | Confiança |
|---|---|---|---|
| Modelo físico do tablet | CCE T77 | Identificação do aparelho fornecida pelo responsável pelo projeto | Confirmado |
| Modelo reportado pelo Android alternativo | `YPY_AB7D` | `getprop ro.product.model` na imagem Positivo utilizada | Confirmado como metadado do firmware, não como modelo físico |
| Fabricante reportado pelo Android alternativo | Positivo | `getprop` / `build.prop` da imagem utilizada | Confirmado como metadado do firmware, não como fabricante do tablet |
| Plataforma reportada pelo firmware alternativo | Amlogic `meson3` | `getprop ro.board.platform` | Confirmado para o firmware |
| Identificação de hardware | `AMLOGIC MESON3 8726M SKT SH` | `/proc/cpuinfo` | Confirmado |
| CPU | ARM Cortex-A9 | CPU part `0xc09`, ARM implementer `0x41` | Confirmado por identificação |
| ABI Android | `armeabi-v7a` | `getprop ro.product.cpu.abi` | Confirmado |
| RAM reportada | 392396 kB | `/proc/meminfo` | Confirmado |
| Android da imagem alternativa | 4.0.4 | `getprop ro.build.version.release` durante a execução da imagem Positivo | Confirmado como versão do firmware utilizado |
| Kernel | Linux 2.6.34 | `uname -a` | Confirmado |
| Tela | 1024 × 600 | framebuffer e configuração do kernel | Confirmado |
| GPU | Mali-400 | módulo `mali`, `ump` e bibliotecas Android | Evidência indireta; compatibilidade do DiscOS não validada |

## Memória e armazenamento

O kernel reporta `MemTotal: 392396 kB`, aproximadamente 383 MiB.

Partições vistas em `/proc/partitions`:

| Dispositivo | Tamanho reportado (blocos de 1 KiB) | Observação |
|---|---:|---|
| `cardblkinand` | 15.269.888 | Dispositivo de armazenamento interno reportado pelo kernel |
| `cardblkinand1` | 384 | Papel ainda não identificado |
| `cardblkinand2` | 8 | Papel ainda não identificado |
| `cardblkinand3` | 5120 | Papel ainda não identificado |
| `cardblkinand4` | 5120 | Papel ainda não identificado |
| `cardblkinand5` | 5120 | Papel ainda não identificado |
| `cardblkinand6` | 5120 | Papel ainda não identificado |
| `cardblkinand7` | 614400 | Montado como `/system` |
| `cardblkinand8` | 327680 | Montado como `/cache` |
| `cardblkinand9` | 1048576 | Montado como `/data` |
| `cardblkinand10` | 13257728 | Montado como `/mnt/sdcard` |

Os nomes dos dispositivos e os pontos de montagem foram observados no sistema. Não inferir a tecnologia física exata (NAND ou eMMC) somente pelo nome `cardblkinand`.

## Tela e framebuffer

- `/proc/fb`: `OSD FB` para os dispositivos 0 e 1.
- `fb0`: `virtual_size=1024,1200`.
- Profundidade: 32 bits por pixel.
- Modo reportado: 1024 × 600.
- Driver identificado: `mesonfb.0`.
- `fb1` apresenta dimensões pequenas e não deve ser tratado como framebuffer principal.

## GPU

Módulos carregados no Android:
- `mali`
- `ump`

Bibliotecas Android encontradas:
- `libMali.so`
- `libUMP.so`
- `libEGL_mali.so`
- `libGLESv1_CM_mali.so`
- `libGLESv2_mali.so`

Esses artefatos demonstram a pilha gráfica utilizada pelo Android, mas não comprovam compatibilidade binária com outro kernel ou userspace Linux.

## Touchscreen e entrada

Dispositivos reportados por `getevent -p`:
- `elan-touchscreen` (`event2`): X 0–2560; Y 0–1400; multitouch.
- `IT7260` (`event1`): X 0–800; Y 0–480.
- `kxtf9_accel` (`event0`): acelerômetro.
- `al3010_light_sensor` (`event3`): sensor de luz.
- `adc_keypad` (`event4`).
- `key_input` (`event5`).
- `AML-M3 hp_switch` (`event6`).

Foi observado que `event2` recebe eventos físicos de toque. O funcionamento físico de `event1` ainda não foi estabelecido de forma independente. A presença de vários drivers na configuração do kernel não prova que todos os controladores estejam fisicamente instalados.

## Wi-Fi

- Interface observada no Android: `wlan0`.
- Driver: `rtl8192cu` / módulo `8192cu`.
- Identificação USB observada: `0bda:8176`.
- Módulo extraído da ROM: `/system/lib/8192cu.ko`.

A identificação comercial exata do componente deve ser confirmada por inspeção física ou documentação do módulo. A compatibilidade do driver com o kernel DiscOS permanece pendente.

## Itens ainda não inventariados

- Codec e saída de áudio.
- Microfone e alto-falantes.
- Bateria, carregamento e fuel gauge.
- Botões físicos e combinação de boot.
- Bluetooth (se presente).
- Câmeras (se presentes).
- Sensores adicionais.
- Controlador e topologia exata do armazenamento.
- Revisão da placa e identificação de todos os componentes.
