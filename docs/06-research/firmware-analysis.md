# Análise de firmware

## Objetivo

Descrever os artefatos do firmware alternativo e como devem ser usados.

## Escopo

Imagens U-Boot, kernels, configuração, sistema Android e módulos.

## Situação atual

Os artefatos principais foram extraídos para `reverse-engineering/original/` e o arquivo RAR original foi preservado.

## Informações confirmadas

O diretório original contém:

- `images/uImage`
- `images/uImage_recovery`
- `uImage_recovery`
- `u-boot-aml-ucl.bin`
- `bootenv.img`
- `logo.1024x600.bmp`
- `system.tar.gz`
- `userdata.tar.gz`
- `kernel-config`
- `kernel-config.gz`

Os módulos `mali.ko`, `ump.ko` e `8192cu.ko` não foram encontrados como arquivos separados neste repositório ou no arquivo RAR.

## Hipóteses não verificadas

- Compatibilidade dos bins U-Boot e kernels com uma build própria.
- Correspondência dos binários com a placa CCE T77.

## Dependências

- Preservação dos arquivos originais.
- Documentação das hashes e procedimentos de análise.
- Nenhuma execução do script instalador.

## Próximas atividades

- Registrar hashes dos artefatos.
- Extrair informações relevantes sem espalhar referências.
- Localizar os módulos citados na documentação, caso estejam disponíveis em outras cópias autorizadas.

## Referências

- [Artefatos originais](../../reverse-engineering/original/)
- [Engenharia reversa](reverse-engineering.md)
