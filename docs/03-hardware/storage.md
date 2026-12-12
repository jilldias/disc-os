# Armazenamento

## Objetivo

Organizar a investigação do armazenamento sem promover operações destrutivas.

## Escopo

Cartão SD, eMMC/INAND e drivers Amlogic.

## Situação atual

Os drivers estão em investigação. Não existe integração validada no DiscOS.

## Informações confirmadas

- `/proc/partitions` mostrou `cardblkinand` e partições numeradas.
- O firmware informou uma configuração Amlogic própria.
- `CONFIG_SDIO` e `CONFIG_INAND` aparecem na configuração própria.
- `CONFIG_MMC` está desabilitado na configuração própria.
- O cartão SD é o meio inicial planejado para testes.

## Hipóteses não verificadas

- Se o dispositivo interno é eMMC ou uma implementação híbrida.
- Se os drivers Amlogic existentes reconhecem o hardware físico.
- Layout de partições necessário ao DiscOS.

## Dependências

- Driver `drivers/amlogic/cardreader/`.
- Revisão das diferenças entre `CONFIG_SDIO`, `CONFIG_INAND` e `CONFIG_MMC`.
- Procedimento seguro de inicialização pelo SD.

## Próximas atividades

- Mapear o controlador sem escrever.
- Validar leitura do cartão SD.
- Investigar o armazenamento interno apenas por leitura.
- Documentar topologia antes de qualquer gravação.

## Referências

- [Investigação de drivers](../06-research/driver-investigation.md)
- [Inventário de hardware](hardware-inventory.md)
