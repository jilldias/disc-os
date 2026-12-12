# Display

## Objetivo

Registrar o estado conhecido do painel TTL e do framebuffer.

## Escopo

Dimensões, modo de vídeo e adaptação do kernel.

## Situação atual

O painel é conhecido como 1024 × 600, mas a adaptação do framebuffer ainda não foi validada no DiscOS.

## Informações confirmadas

- Firmware alternativo usa resolução 1024 × 600.
- O kernel Android identificou `mesonfb.0`.
- `fb0` reportou tamanho virtual 1024 × 1200 e modo 1024 × 600.
- A configuração F03 possui perfil experimental distinto.

## Hipóteses não verificadas

- Temporização correta do painel CCE T77.
- Compatibilidade integral do buffer OSD e framebuffer Meson.

## Dependências

- Configuração de clock e temporização.
- Suporte do framebuffer no kernel.
- Ferramenta de padrão de vídeo para teste.

## Próximas atividades

- Comparar configuração F03, configuração Android recuperada e dados físicos.
- Adaptar o framebuffer sem alterações herdadas desnecessárias.
- Testar console textual e padrões visuais.

## Referências

- [Inventário de hardware](hardware-inventory.md)
- [Arquitetura do kernel](../02-architecture/kernel-architecture.md)
