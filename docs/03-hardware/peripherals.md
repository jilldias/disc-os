# Periféricos

## Objetivo

Consolidar periféricos conhecidos e pendentes sem confundir evidência do firmware com validação no DiscOS.

## Escopo

Sensores, câmeras, áudio, Bluetooth, teclas e outros dispositivos de entrada/saída.

## Situação atual

A maior parte dos periféricos possui apenas evidência indireta ou não foi inventariada.

## Informações confirmadas

- Touchscreen Elan observado.
- Acelerômetro `kxtf9_accel`.
- Sensor de luz `al3010_light_sensor`.
- Teclado físico em `adc_keypad` e `key_input`.
- Codec declarado: AML-M3.

## Hipóteses não verificadas

- Câmeras OV7675 e GT2005 estão fisicamente presentes.
- Bluetooth LTON BC401 está presente e funcional.
- Microfone, alto-falantes e bateria possuem os controladores observados no firmware.

## Dependências

- Validação individual no dispositivo.
- Drivers compatíveis com Linux 2.6.34.
- Documentação da placa ou inspeção segura.

## Próximas atividades

- Manter uma matriz por periférico.
- Registrar evidência física e evidência de software separadamente.
- Testar cada periférico apenas após validar o boot mínimo.

## Referências

- [Matriz de compatibilidade](peripheral-compatibility.md)
- [Inventário de hardware](hardware-inventory.md)
