# Visão geral do projeto DiscOS

## 1. Resumo

DiscOS é um projeto experimental de sistema operacional baseado em Linux para o tablet físico CCE T77. Para colocar o aparelho em funcionamento e obter uma base de investigação, foi utilizada uma imagem Android alternativa da Positivo, identificada pelo próprio sistema como `YPY_AB7D`. Essa identificação pertence à imagem/firmware utilizado e não significa que o tablet CCE T77 seja um produto Positivo ou que os dois modelos sejam o mesmo aparelho. O objetivo é estudar o hardware do CCE T77, construir uma base Linux mínima e, progressivamente, habilitar os componentes necessários para uma experiência utilizável em tela sensível ao toque.

O projeto tem caráter educacional e de engenharia reversa. Não se pressupõe compatibilidade automática com distribuições Linux modernas.

## 2. Dispositivo-alvo

| Campo | Informação |
|---|---|
| Modelo físico do dispositivo-alvo | CCE T77 |
| Firmware Android alternativo utilizado | Positivo YPY (`YPY_AB7D`) |
| Origem de `YPY_AB7D` | Propriedade reportada pela imagem Android alternativa; não é identificação do modelo físico CCE T77 |
| Plataforma SoC | Amlogic Meson3 |
| Identificação do chip/placa no kernel | `8726M` em `/proc/cpuinfo`; `8726m3` no ambiente U-Boot |
| CPU | ARM Cortex-A9, ARMv7 |
| ABI Android | `armeabi-v7a` |
| Android observado na imagem alternativa | 4.0.4 |
| Kernel observado | Linux 2.6.34 |
| RAM reportada | 392.396 KiB (`/proc/meminfo`, aproximadamente 383 MiB) |
| Tela | 1024 × 600 |
| GPU indicada | Mali-400 |
| Inicialização por SD | Confirmada por teste do responsável pelo projeto |

## 2.1 Classificação das afirmações

| Classificação | Significado neste projeto |
|---|---|
| Confirmado | Observado diretamente no CCE T77 ou validado no firmware alternativo |
| Evidência indireta | Indicada por configuração, artefato ou comportamento; ainda sem validação direta no DiscOS |
| Hipótese | Explicação tecnicamente plausível, ainda não confirmada |
| Pendente | Informação ou teste necessário |
| Decisão | Escolha formalmente adotada para orientar o projeto |

## 3. Objetivos

1. Produzir documentação técnica reproduzível do hardware e do firmware.
2. Entender a cadeia de inicialização utilizada pelo dispositivo.
3. Construir um ambiente Linux mínimo para ARMv7.
4. Inicializar o protótipo a partir do cartão SD.
5. Habilitar progressivamente console, vídeo, touchscreen, armazenamento e rede.
6. Avaliar a viabilidade de interface gráfica leve.
7. Preservar a instalação interna original durante o desenvolvimento inicial.

## 4. Fora do escopo inicial

- Substituir imediatamente o Android interno.
- Atualizar ou regravar o bootloader sem plano de recuperação.
- Prometer aceleração gráfica 3D antes de comprovar a compatibilidade da GPU.
- Escolher navegador moderno antes de medir memória e desempenho.
- Suportar outros modelos de tablet antes de estabilizar o alvo físico CCE T77.

## 5. Estratégia de desenvolvimento

O primeiro alvo é um protótipo inicializável por SD. A confirmação de que o tablet já inicializa um Android alternativo pelo cartão é uma evidência prática de que o caminho de boot por SD é utilizável neste dispositivo. Isso não significa que qualquer imagem Linux, kernel ou layout de partições será automaticamente compatível.

A instalação interna deve permanecer intacta enquanto forem desenvolvidos e testados o kernel, o root filesystem e a interface.

## 6. Critérios de sucesso do projeto

- O dispositivo inicia o protótipo DiscOS pelo SD.
- O kernel identifica CPU, memória e armazenamento sem erros críticos.
- O sistema monta seu próprio root filesystem.
- Existe acesso a console serial ou outro mecanismo de diagnóstico.
- A tela apresenta saída gráfica estável.
- O touchscreen produz eventos coerentes.
- O Wi-Fi pode ser habilitado com firmware e driver compatíveis.
- O sistema permanece estável em testes prolongados dentro dos limites térmicos e de memória do hardware.

## 7. Estado atual

Fase de especificação e engenharia reversa. Há uma ROM Android de referência e seus artefatos de boot, kernel e sistema foram analisados. Ainda não existe um kernel Linux do DiscOS validado no dispositivo.
