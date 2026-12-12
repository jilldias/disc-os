# DiscOS

**Um sistema operacional Linux experimental para o tablet CCE T77.**

DiscOS é um projeto de desenvolvimento de um sistema operacional baseado em Linux, direcionado ao hardware legado do tablet CCE T77, equipado com SoC Amlogic Meson3 e arquitetura ARMv7.

O projeto busca investigar, adaptar e integrar os componentes necessários para executar um ambiente Linux independente do Android original, aproveitando o hardware existente e desenvolvendo progressivamente uma plataforma própria.

> **Status:** Desenvolvimento inicial — engenharia reversa, adaptação do kernel e preparação do primeiro build.

---

## 1. Visão geral

O DiscOS não é apenas uma tentativa de instalar uma distribuição Linux convencional em um tablet antigo. É um projeto de portabilidade de plataforma, envolvendo investigação de hardware, adaptação de kernel, drivers específicos do fabricante, sistema de arquivos raiz e ambiente de usuário.

Os objetivos principais são:

- Desenvolver um kernel Linux adaptado ao hardware do CCE T77.
- Criar um sistema mínimo utilizando BusyBox.
- Implementar uma inicialização independente do Android.
- Recuperar o funcionamento dos periféricos do tablet.
- Desenvolver uma interface adequada à resolução e às limitações do equipamento.
- Manter uma arquitetura modular, documentada e reproduzível.

## 2. Hardware identificado

As informações abaixo foram obtidas por meio de ADB, arquivos de configuração do firmware, `/proc`, registros do kernel e análise dos drivers disponíveis.

| Componente | Identificação |
|---|---|
| Dispositivo físico | CCE T77 |
| SoC | Amlogic Meson3 / 8726M |
| CPU | ARM Cortex-A9 |
| Arquitetura | ARMv7 |
| Núcleos expostos pelo firmware | 1 |
| Frequência reportada | 600 MHz |
| RAM configurada | 512 MB |
| RAM detectada pelo kernel | Aproximadamente 396 MB |
| GPU | ARM Mali-400 MP |
| Tela | LCD de 7 polegadas |
| Resolução | 1024 × 600 |
| Interface do painel | TTL |
| Armazenamento interno | eMMC, 16 GB nominais |
| Touchscreen | Elan |
| Wi-Fi | Realtek RTL8188, família |
| Bluetooth | LTON BC401, conforme configuração da placa |
| Acelerômetro | KXTF9 |
| Sensor de luminosidade | AL3010 |
| Câmera frontal | OV7675 |
| Câmera traseira | GT2005 |
| Áudio | Codec Amlogic AML-M3 |

**Observação sobre a memória:** o firmware declara uma configuração de DRAM de 512 MB, mas o kernel reporta aproximadamente 396 MB de memória total após reservas. A memória disponível para o sistema é ainda menor.

### Identificação da placa

O firmware alternativo utilizado durante a investigação apresenta:

```text
ro.product.model=YPY_AB7D
ro.board.platform=meson3
ro.product.board=f03ref_NX
ro.hardware=amlogic
```

O identificador YPY_AB7D pertence ao firmware alternativo utilizado nos testes. Ele não altera a identificação física do dispositivo, que é um CCE T77.

O projeto utiliza a configuração F03 como base experimental do kernel, sem afirmar que a placa física seja comprovadamente uma F03.

## 3. Engenharia reversa

A investigação inicial utilizou um firmware alternativo baseado no Positivo YPY para obter acesso ao hardware e coletar informações sobre a plataforma.

Foram analisados:

- `/proc/cpuinfo`
- `/proc/meminfo`
- `/proc/cmdline`
- `/proc/partitions`
- `/proc/config.gz`
- `/proc/cfg_bid_dir`
- `dmesg`
- Dispositivos de entrada com `getevent`
- Configurações originais do kernel
- Estrutura de partições do armazenamento interno
- Drivers e registros de inicialização dos periféricos

O kernel original identificado é:

```text
Linux 2.6.34
Android 4.0.4
ARMv7
Amlogic Meson3
```

O firmware também permitiu identificar configurações de display, touchscreen, memória, Wi-Fi, áudio, armazenamento e outros componentes.

## 4. Kernel

A árvore de código-fonte utilizada como base é:

**Openlinux.Amlogic.M3**

Repositório: https://github.com/j1nx/Openlinux.Amlogic.M3

Versão declarada no Makefile:

```text
Linux 2.6.34.14
```

Diretório local:

```text
kernel/amlogic-meson3-vendor/
```

### Escolha da configuração F03

A configuração F03 foi selecionada como base experimental por apresentar correspondências relevantes com o hardware identificado.

Entre os recursos encontrados estão:

- Suporte à plataforma Meson3.
- Controlador de armazenamento INAND.
- Drivers Realtek USB.
- Configuração de framebuffer Amlogic.
- Suporte a áudio Amlogic.
- Configuração de touchscreen Elan no defconfig original.

A configuração inicial do kernel foi gerada com:

```bash
make ARCH=arm meson_reff03_defconfig
```

Uma configuração própria foi criada em:

```text
arch/arm/configs/discos_defconfig
```

O perfil ainda precisa de ajustes para representar corretamente o hardware do CCE T77.

## 5. Estado dos subsistemas

| Subsistema | Situação |
|---|---|
| CPU e arquitetura ARM | Identificados |
| Plataforma Meson3 | Identificada |
| Kernel-base F03 | Selecionado |
| Configuração inicial | Gerada |
| Display TTL 1024×600 | Adaptação pendente |
| Touchscreen Elan | Driver precisa ser recuperado ou portado |
| Armazenamento SD | Investigação dos drivers Amlogic |
| eMMC / INAND | Investigação da integração |
| UART / console | Investigação da configuração |
| GPU Mali-400 | Driver disponível, integração posterior |
| Wi-Fi Realtek | Família identificada, integração pendente |
| Bluetooth | Ainda não validado |
| Áudio | Integração pendente |
| Câmeras | Integração pendente |
| Sensores | Integração pendente |

### Problemas técnicos conhecidos

**Display:** o firmware original utiliza 1024×600, enquanto a configuração F03 utiliza 800×480. É necessário adaptar o framebuffer e identificar a temporização correta do painel TTL.

**Touchscreen:** a configuração original declara `CONFIG_TOUCHSCREEN_EKTF2K`, mas a árvore de código atualmente utilizada não contém a implementação correspondente do driver Elan.

**Armazenamento:** a implementação Amlogic utiliza opções próprias, como `CONFIG_SDIO` e `CONFIG_INAND`. O kernel original não habilita `CONFIG_MMC`, portanto a integração deve respeitar a implementação específica da plataforma.

**Toolchain:** o kernel é antigo e exige uma cadeia de compilação cruzada ARM Linux EABI compatível. Um compilador bare-metal `arm-none-eabi` não deve ser utilizado como substituto direto.

## 6. Arquitetura de inicialização

A primeira versão do DiscOS deverá utilizar um initramfs integrado ao kernel.

```mermaid
flowchart TD
    A["U-Boot"] --> B["Kernel Linux 2.6.34"]
    B --> C["Initramfs"]
    C --> D["BusyBox"]
    D --> E["/init"]
    E --> F["Inicialização do DiscOS"]
    F --> G["Montagem do armazenamento"]
    G --> H["Ambiente de usuário"]
```

Essa abordagem permite validar a inicialização do kernel sem depender inicialmente de um sistema de arquivos raiz complexo no cartão SD.

O primeiro objetivo é executar o kernel e o `/init` de um initramfs mínimo.

### Estratégia de armazenamento

Durante o desenvolvimento, o cartão SD será utilizado para os testes de inicialização.

O armazenamento interno eMMC será preservado durante essa fase. A gravação de imagens no eMMC não faz parte dos procedimentos iniciais.

## 7. Estrutura do projeto

Estrutura organizacional planejada:

```text
disc-os/
├── README.md
│
├── docs/
│   ├── 00-project-overview.md
│   ├── 01-requirements/
│   ├── 02-architecture/
│   ├── 03-hardware/
│   ├── 04-development/
│   ├── 05-decisions/
│   └── 06-research/
│
├── board/
│   └── cce-t77/
│
├── kernel/
│   └── amlogic-meson3-vendor/
│
├── buildroot/
├── applications/
├── desktop/
├── scripts/
├── tests/
│
├── assets/
│
└── reverse-engineering/
    ├── original/
    ├── analysis/
    └── logs/
```

A estrutura acima representa a organização desejada. A árvore original do kernel deve ser preservada, evitando alterações desnecessárias nos arquivos herdados do repositório upstream.

## 8. Artefatos do firmware original

Os arquivos recuperados do pacote de firmware devem ser preservados em:

```text
reverse-engineering/original/
```

Entre os artefatos identificados:

| Arquivo | Finalidade |
|---|---|
| `images/uImage` | Kernel original em formato U-Boot |
| `images/uImage_recovery` | Kernel de recuperação |
| `uImage_recovery` | Outra imagem de recuperação |
| `u-boot-aml-ucl.bin` | Binário de bootloader |
| `bootenv.img` | Ambiente de inicialização |
| `logo.1024x600.bmp` | Logo de inicialização |
| `system.tar.gz` | Arquivos do sistema Android |
| `userdata.tar.gz` | Dados do firmware |
| `mali.ko` | Módulo GPU |
| `ump.ko` | Módulo de gerenciamento de memória GPU |
| `8192cu.ko` | Módulo Wi-Fi Realtek |

### Logo original

Quando o arquivo estiver presente no repositório, ele poderá ser visualizado diretamente nesta documentação:

![Logo original do firmware, resolução 1024x600](reverse-engineering/original/logo.1024x600.bmp)

Esses arquivos são referências de engenharia reversa. Não devem ser tratados como componentes automaticamente compatíveis com o DiscOS.

**Atenção:** o script de instalação encontrado no pacote original realiza operações destrutivas sobre dispositivos de armazenamento. Ele não deve ser executado como parte do desenvolvimento.

## 9. Roadmap

### Fase 1 — Preparação da plataforma

- [x] Identificar o hardware principal.
- [x] Investigar o firmware original.
- [x] Recuperar a configuração original do kernel.
- [x] Selecionar uma árvore de kernel.
- [x] Selecionar F03 como base experimental.
- [x] Gerar uma configuração inicial DiscOS.
- [ ] Confirmar os drivers de armazenamento.
- [ ] Confirmar a configuração UART.
- [ ] Definir a toolchain ARM Linux EABI.

### Fase 2 — Primeiro boot

- [ ] Consolidar `discos_defconfig`.
- [ ] Compilar o kernel.
- [ ] Criar initramfs com BusyBox.
- [ ] Gerar imagem compatível com U-Boot.
- [ ] Inicializar pelo cartão SD.
- [ ] Validar a execução de `/init`.

### Fase 3 — Suporte ao hardware

- [ ] Display 1024×600.
- [ ] Touchscreen Elan.
- [ ] Armazenamento SD e eMMC.
- [ ] Wi-Fi Realtek.
- [ ] Bluetooth.
- [ ] Áudio.
- [ ] Sensores.
- [ ] Câmeras.
- [ ] Gerenciamento de energia.

### Fase 4 — Sistema operacional

- [ ] Estruturar o sistema de arquivos raiz.
- [ ] Implementar serviços de inicialização.
- [ ] Desenvolver a interface gráfica.
- [ ] Implementar gerenciamento de aplicações.
- [ ] Otimizar consumo de memória.
- [ ] Realizar testes de estabilidade.

## 10. Princípios de desenvolvimento

O desenvolvimento do DiscOS segue alguns princípios:

1. **Evidência antes de implementação:** decisões de hardware devem ser sustentadas por informações coletadas no dispositivo ou documentação técnica confiável.
2. **Separação entre plataforma e sistema:** o código específico do hardware deve ser organizado separadamente dos componentes gerais do sistema.
3. **Preservação das fontes originais:** alterações em código herdado devem ser rastreáveis e documentadas.
4. **Desenvolvimento incremental:** validar um subsistema por vez.
5. **Inicialização segura:** testar pelo cartão SD antes de qualquer alteração no eMMC.
6. **Documentação técnica:** registrar decisões, dependências, limitações e procedimentos de compilação.

## 11. Licenciamento e créditos

O kernel Linux e os drivers herdados estão sujeitos às respectivas licenças originais, incluindo GPL e outras licenças declaradas nos arquivos de origem.

O DiscOS deve preservar os avisos de copyright e as licenças dos componentes reutilizados.

A licença do código original do projeto DiscOS deverá ser definida separadamente, respeitando as obrigações dos componentes incorporados.

---

**DiscOS — Reaproveitando hardware legado por meio de engenharia, software livre e desenvolvimento de sistemas.**