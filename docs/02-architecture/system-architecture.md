# Arquitetura do sistema

## 1. Visão em camadas

```mermaid
flowchart TD
  HW["Amlogic MESON3 / Cortex-A9"] --> K["Kernel Linux e drivers"]
  K --> FS["Root filesystem mínimo"]
  FS --> SYS["Bibliotecas e serviços essenciais"]
  SYS --> APP["Aplicações DiscOS"]
  K --> IN["evdev / framebuffer / rede"]
```

```text
Aplicações DiscOS
        |
Interface gráfica / compositor (a definir)
        |
Bibliotecas de sistema e serviços
        |
Root filesystem (Buildroot é o candidato inicial)
        |
Kernel Linux + drivers da placa
        |
Amlogic Meson3 / ARM Cortex-A9
        |
RAM, eMMC/NAND, SD, LCD, touchscreen, Wi-Fi, áudio
```

## 2. Camada de hardware

Plataforma observada no tablet físico CCE T77: Amlogic Meson3 / família 8726M, CPU ARM Cortex-A9, arquitetura ARMv7. A coleta foi realizada com a imagem Android alternativa Positivo YPY_AB7D em execução; os identificadores comerciais dessa imagem não devem ser confundidos com o modelo físico. O ambiente reporta aproximadamente 383 MiB de RAM utilizável. A tela observada é 1024 × 600.

## 3. Bootloader

O pacote de firmware contém `u-boot-aml-ucl.bin` e `bootenv.img`. O ambiente de boot contém comandos U-Boot, incluindo leituras MMC e `bootm`. Isso demonstra que U-Boot faz parte da cadeia de boot dessa distribuição de firmware.

O responsável pelo projeto confirmou por teste que o tablet consegue iniciar um Android alternativo a partir do cartão SD. A implementação do boot do DiscOS deve respeitar o mecanismo efetivamente utilizado por esse firmware; não se deve presumir que basta copiar um `uImage` para qualquer partição.

## 4. Kernel

O kernel da imagem Android alternativa de referência é Linux 2.6.34, compilado para ARMv7 e identificado em execução no CCE T77 e na imagem `images/uImage`. Ele contém adaptações para a plataforma Amlogic e drivers específicos.

Duas linhas de investigação permanecem abertas:
- reutilizar/adaptar o kernel de fornecedor e seus drivers;
- portar ou utilizar um kernel mais recente, se houver suporte suficiente para os periféricos.

A escolha depende de testes e análise de código-fonte, não apenas da versão numérica do kernel.

## 5. Root filesystem

Buildroot é o candidato inicial para produzir toolchain, bibliotecas, utilitários e root filesystem. A configuração deverá ser direcionada a ARMv7 e ao conjunto mínimo de serviços.

O primeiro sistema deve priorizar:
- `/init` ou mecanismo de init escolhido;
- montagem de pseudo-filesystems;
- console;
- ferramentas de diagnóstico;
- montagem do armazenamento;
- logs;
- rede apenas depois de validar driver e firmware.

## 6. Interface gráfica

A interface gráfica ainda não foi escolhida. O framebuffer 1024 × 600 é o primeiro alvo. A presença de módulos e bibliotecas Mali no Android não prova que a aceleração 3D estará disponível em uma distribuição Linux independente.

Possibilidades a avaliar em protótipos separados:
- framebuffer direto/SDL;
- Qt com backend apropriado, se houver suporte;
- compositor leve, somente após medir RAM e aceleração.

## 7. Princípios arquiteturais

1. Inicialização e recuperação devem ser independentes do sistema Android interno.
2. Componentes devem ser habilitados incrementalmente.
3. Aceleração gráfica não é requisito para o primeiro boot.
4. Cada driver deve ter evidência de correspondência com o hardware.
5. Configurações de compilação e patches devem ser versionados.
