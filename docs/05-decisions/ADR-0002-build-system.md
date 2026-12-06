# ADR-0002 — Build system para o protótipo

- **Identificador:** ADR-0002
- **Título:** Build system para o protótipo
- **Status:** proposta
- **Contexto:** o DiscOS precisa de toolchain ARM, root filesystem pequeno e configuração reproduzível. O dispositivo dispõe de aproximadamente 383 MiB de RAM e utiliza ARMv7.
- **Problema:** produzir uma toolchain, um kernel integrado e um root filesystem mínimo de forma reproduzível.
- **Alternativas consideradas:** Buildroot; compilação manual de toolchain e sistema de arquivos; outra distribuição embarcada.
- **Decisão proposta:** avaliar Buildroot como ferramenta principal para o primeiro protótipo.
- **Status da decisão:** não aceita. A menção a Buildroot em outros documentos deve ser interpretada como candidato.
- **Consequências positivas:** configuração integrada de toolchain, kernel quando aplicável e pacotes; adequação a sistemas embarcados.
- **Consequências negativas:** integração pode depender de configuração/patches específicos do SoC; exige investigação separada da origem e compatibilidade do kernel e bootloader.
- **Evidências e referências:** documentação oficial do Buildroot; decisões são registradas neste projeto apenas após validação.
- **Pendências:** fixar versão do Buildroot, arquitetura/ABI, libc, fonte do kernel e estratégia de integração do bootloader.
