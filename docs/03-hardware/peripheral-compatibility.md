# Matriz de compatibilidade de periféricos

O estado abaixo descreve o hardware ou os componentes vistos no firmware alternativo e a validação ainda necessária no DiscOS.

| Componente | Evidência no Android/ROM | Primeiro teste no DiscOS | Estado |
|---|---|---|---|
| CPU ARMv7 Cortex-A9 | `/proc/cpuinfo`, ABI | Boot de kernel ARMv7 e identificação de CPU | Confirmado no firmware alternativo |
| RAM | `/proc/meminfo` | Conferir memória detectada pelo kernel DiscOS | Confirmado no firmware alternativo; memória física total não determinada |
| Armazenamento interno | `cardblkinand` e partições | Enumerar sem escrever | Evidência indireta; topologia física pendente |
| Cartão SD | Boot Android alternativo confirmado pelo responsável; config `CONFIG_SD_MMC` | Validar leitura pelo kernel DiscOS | Boot externo confirmado no firmware alternativo; DiscOS pendente |
| LCD/framebuffer | `mesonfb.0`, 1024×600 | Console framebuffer e padrão de teste | Evidência indireta no Android |
| GPU Mali-400 | módulos e bibliotecas Android | Verificar driver e userspace compatíveis | Evidência indireta; não validada no DiscOS |
| Touch ELAN | `event2`, eventos físicos | `evtest`/leitura evdev | Evidência indireta; teste no DiscOS pendente |
| Touch IT7260 | `event1`, ranges reportados | Teste físico isolado | Pendente |
| Acelerômetro | `kxtf9_accel` | Enumerar e ler eventos | Pendente |
| Sensor de luz | `al3010_light_sensor` | Enumerar e ler valores | Pendente |
| Wi-Fi | `8192cu.ko`, `wlan0`, USB ID | Driver, firmware, associação | Evidência forte no Android |
| Áudio | ainda não documentado | Enumerar ALSA/codec | Pendente |
| Bateria/energia | ainda não documentado | Enumerar power_supply e drivers | Pendente |
| Bluetooth | ainda não confirmado | Verificar hardware e interfaces | Pendente |
| Câmera | ainda não confirmado | Verificar sensores e barramentos | Pendente |

## Critério para marcar como compatível

Um periférico só deve ser considerado funcional no DiscOS depois de:
1. o kernel detectar o dispositivo;
2. o driver correto inicializar sem erro;
3. a interface do subsistema Linux correspondente aparecer;
4. um teste funcional produzir resultado coerente;
5. o comportamento permanecer estável em uso repetido.

A simples presença de uma opção `CONFIG_...` na configuração do kernel Android não comprova que o hardware correspondente esteja instalado.
