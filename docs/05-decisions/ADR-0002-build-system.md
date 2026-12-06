# ADR-0002 — Build system para o protótipo

- **Estado:** Proposta
- **Contexto:** o DiscOS precisa de toolchain ARM, root filesystem pequeno e configuração reproduzível. O dispositivo dispõe de aproximadamente 383 MiB de RAM e utiliza ARMv7.
- **Decisão proposta:** avaliar Buildroot como ferramenta principal para o primeiro protótipo.
- **Justificativa:** Buildroot é voltado a sistemas Linux embarcados e permite configurar toolchain, pacotes e root filesystem de forma integrada.
- **Consequências:** será necessário manter configuração versionada e investigar separadamente a origem/compatibilidade do kernel e do bootloader.
- **Pendências:** fixar versão do Buildroot, arquitetura/ABI, libc e estratégia de integração do kernel.
