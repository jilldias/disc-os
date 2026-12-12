# Análise do kernel de referência

## Identificação

O tablet reporta:

```text
Linux localhost 2.6.34 #2 PREEMPT Fri Jun 28 18:02:25 BRT 2013 armv7l GNU/Linux
```

A imagem `images/uImage` do pacote de firmware contém a mesma identificação de versão e compilação após descompressão. Isso estabelece correspondência entre o kernel em execução e o kernel principal fornecido no pacote.

## Configuração extraída

O arquivo `kernel-config` foi extraído de `/proc/config.gz` por cópia para `/data/local/tmp` e transferência via ADB. A integridade gzip foi validada.

Opções relevantes observadas:

| Configuração | Valor | Significado para a investigação |
|---|---|---|
| `CONFIG_ARCH_MESON3` | `y` | Suporte específico à plataforma Meson3 |
| `CONFIG_MALI400` | `m` | Driver Mali compilado como módulo |
| `CONFIG_UMP` | `m` | UMP compilado como módulo |
| `CONFIG_FB_AM` | `y` | Framebuffer Amlogic |
| `CONFIG_FB_OSD1_DEFAULT_WIDTH` | `1024` | Largura inicial do OSD1 |
| `CONFIG_FB_OSD1_DEFAULT_HEIGHT` | `600` | Altura inicial do OSD1 |
| `CONFIG_INPUT_EVDEV` | `y` | Interface de eventos de entrada |
| `CONFIG_TOUCHSCREEN_ZINITIX` | `y` | Driver habilitado |
| `CONFIG_TOUCHSCREEN_GOODIX` | `y` | Driver habilitado |
| `CONFIG_TOUCHSCREEN_IT7260` | `y` | Driver habilitado |
| `CONFIG_TOUCHSCREEN_EKTF2K` | `y` | Driver habilitado |
| `CONFIG_SD_MMC` | `y` | Suporte SD/MMC habilitado |
| `CONFIG_INAND` | `y` | Suporte específico reportado pela árvore do fornecedor |
| `CONFIG_BLK_DEV_INITRD` | `y` | Suporte a initrd |
| `CONFIG_EXT2_FS` | `y` | Ext2 habilitado |
| `CONFIG_EXT3_FS` | `y` | Ext3 habilitado |
| `CONFIG_EXT4_FS` | `y` | Ext4 habilitado |
| `CONFIG_VFAT_FS` | `y` | VFAT habilitado |
| `CONFIG_EMMC_CUSTOM_PARTITION` | `y` | Particionamento customizado do fornecedor |

`CONFIG_INITRAMFS_SOURCE` aponta para um caminho de build interno do fabricante, não disponível no tablet como árvore de código-fonte.

## Módulos referenciados

Os nomes `mali.ko`, `ump.ko` e `8192cu.ko` foram identificados em registros do projeto. Eles não foram encontrados como arquivos separados no repositório nesta reorganização. Possíveis cópias podem existir dentro de artefatos compactados ou do sistema Android, mas isso deve ser confirmado antes de declarar um módulo disponível.

A presença de um módulo não implica que possa ser carregado por outro kernel. Módulos Linux dependem da versão, configuração, símbolos exportados e ABI interna do kernel.

## Implicações

O kernel 2.6.34 contém suporte específico ao SoC e aos periféricos, mas é antigo. O projeto precisa comparar:
1. disponibilidade da árvore de código-fonte do fornecedor;
2. possibilidade de compilar o kernel original;
3. possibilidade de adaptar drivers para kernel mais recente;
4. disponibilidade de suporte mainline para os componentes essenciais.

## Arquivos de referência do projeto

Guardar sem modificar:
- `reverse-engineering/original/kernel-config.gz`
- `reverse-engineering/original/kernel-config`
- `reverse-engineering/original/images/uImage`
- `reverse-engineering/original/images/uImage_recovery`

Registrar SHA-256 de cada artefato em `reverse-engineering-log.md`.
