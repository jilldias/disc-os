# Processo de inicialização

## 1. Evidências disponíveis

```mermaid
sequenceDiagram
  participant SD as Cartão SD
  participant BL as U-Boot do firmware existente
  participant K as Kernel ARM
  participant R as Root filesystem
  SD->>BL: Seleção pelo mecanismo já confirmado
  BL->>K: Carrega uImage ou imagem compatível
  K->>R: Monta o root filesystem previsto
  R-->>K: Init e dispositivos essenciais
```

O pacote `DesbloqueioTabletInstitucional.rar` contém:
- `images/u-boot-aml-ucl.bin`: binário de U-Boot Amlogic.
- `images/bootenv.img`: imagem de ambiente de boot, 8192 bytes.
- `images/uImage`: kernel principal no formato U-Boot legacy uImage.
- `images/uImage_recovery`: kernel de recuperação.
- `images/logo.1024x600.bmp`: logotipo de boot.

O ambiente extraído de `bootenv.img` contém, entre outras, as variáveis:

```text
bootcmd=mmc read 1 84100000 ${logo_start} ${logo_size};
        mmc read 1 ${loadaddr} ${normal_start} ${normal_size};
        bootm
bootdelay=1
baudrate=115200
hostname=arm_m3
bootfile=uImage
loadaddr=0x82000000
console=ttyS2,115200n8
chipname=8726m3
```

Também aparecem parâmetros como `init=/init`, `console=ttyS0,115200n8`, `a9_clk=600M` e `vmalloc=192m`.

## 2. Formato do kernel

A imagem `images/uImage` foi identificada como U-Boot legacy uImage, arquitetura ARM, compressão LZMA. O cabeçalho informa endereço de carga `0x80008000`. O conteúdo descomprimido identifica Linux 2.6.34 e a compilação `#2 PREEMPT Fri Jun 28 18:02:25 BRT 2013`, coincidente com `uname -a` observado no tablet.

## 3. Boot pelo cartão SD

**Classificação: Confirmado pelo responsável pelo projeto por teste realizado no dispositivo.**

O tablet físico CCE T77 já iniciou, a partir do cartão SD, uma imagem Android alternativa da Positivo (YPY_AB7D). O DiscOS adotará o SD como mídia inicial de desenvolvimento e teste.

Essa confirmação é uma evidência de capacidade do dispositivo, mas não define por si só:
- o layout exato de partições usado pelo cartão;
- se o bootloader é carregado do SD ou do armazenamento interno;
- o nome e formato exigidos para cada imagem;
- os endereços de carga e parâmetros corretos para um kernel Linux diferente.

Esses detalhes devem ser tratados como propriedades do mecanismo de boot existente, não como motivo para repetir a investigação solicitada pelo usuário. Antes de produzir uma imagem DiscOS, será necessário traduzir o mecanismo conhecido para o formato de imagem que ele aceita.

## 4. Risco do instalador incluído no pacote

`bin/install.sh` contém operações `dd` que gravam `bootenv.img`, `u-boot-aml-ucl.bin`, `uImage` e `uImage_recovery` em dispositivos de bloco/partições. Também formata `/system`, `/cache`, `/data` e a partição de mídia.

**O script não deve ser executado no tablet como método de teste do DiscOS.** Ele é um instalador de firmware Android e pode alterar o armazenamento interno.

## 5. Estratégia DiscOS

1. Manter o armazenamento interno sem alterações.
2. Preparar imagens de teste em arquivos e mídia SD.
3. Construir um root filesystem mínimo.
4. Definir a imagem de kernel e o formato exigido pelo bootloader.
5. Testar primeiro console e montagem do root filesystem.
6. Registrar logs e hashes de cada imagem.
7. Só considerar qualquer gravação interna após backup e plano de recuperação comprovados.
