# Casos de uso

## UC-001 — Inicializar DiscOS pelo cartão SD

**Ator:** usuário/desenvolvedor.

**Pré-condições:** cartão SD preparado com uma imagem DiscOS compatível; armazenamento interno preservado.

**Fluxo principal:**
1. Inserir o cartão SD.
2. Ligar o tablet utilizando o mecanismo de inicialização por SD já demonstrado no dispositivo.
3. O bootloader deve carregar o kernel previsto.
4. O kernel inicializa os dispositivos essenciais.
5. O sistema monta o root filesystem do DiscOS.
6. O usuário obtém console ou interface disponível.

**Pós-condição:** DiscOS em execução a partir da mídia externa, sem alteração intencional do armazenamento interno.

**Falhas possíveis:** kernel incompatível, parâmetros de boot incorretos, root filesystem não encontrado, driver de armazenamento ausente ou memória insuficiente.

## UC-002 — Diagnosticar a inicialização

1. Capturar mensagens do kernel.
2. Identificar o último estágio concluído.
3. Verificar montagem do root filesystem.
4. Registrar erro, configuração e hash da imagem testada.

## UC-003 — Validar touchscreen

1. Inicializar o sistema com subsistema de entrada habilitado.
2. Identificar o dispositivo de entrada.
3. Capturar eventos ABS e multitouch.
4. Comparar coordenadas reportadas com a resolução física.
5. Validar orientação, calibração e mapeamento.

## UC-004 — Validar rede sem fio

1. Confirmar enumeração do dispositivo Wi-Fi.
2. Confirmar carregamento do driver.
3. Verificar firmware solicitado pelo driver.
4. Habilitar interface de rede.
5. Associar a uma rede de teste e validar conectividade.

## UC-005 — Validar saída de vídeo

1. Inicializar framebuffer.
2. Confirmar resolução e profundidade de cor.
3. Apresentar padrão de teste.
4. Verificar estabilidade, orientação e atualização da tela.
5. Só depois avaliar aceleração gráfica.
