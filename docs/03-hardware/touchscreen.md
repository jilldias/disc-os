# Touchscreen

## Objetivo

Documentar a identificação e a situação do touchscreen Elan.

## Escopo

Entrada multitouch e portabilidade do driver.

## Situação atual

O dispositivo Elan aparece em `event2` no firmware alternativo, mas o driver não foi implementado ou validado no kernel DiscOS.

## Informações confirmadas

- Nome observado: `elan-touchscreen`.
- Eventos físicos de toque recebidos no firmware.
- Faixa observada: X 0–2560 e Y 0–1400.
- A árvore atual não contém o driver Elan correspondente confirmado.

## Hipóteses não verificadas

- Modelo ou variante Elan exato.
- Compatibilidade de barramento e endereçamento.
- Mapeamento necessário para a resolução física do painel.

## Dependências

- Registro de engenharia reversa.
- Implementação ou portabilidade de driver.
- Kernel habilitado com infraestrutura de entrada apropriada.

## Próximas atividades

- Identificar o barramento e as mensagens do controlador.
- Recuperar ou portar o driver.
- Validar coordenadas e multitouch no DiscOS.

## Referências

- [Matriz de periféricos](peripheral-compatibility.md)
- [Investigação de drivers](../06-research/driver-investigation.md)
