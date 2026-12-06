# Ambiente de desenvolvimento

## Host

Sistema de desenvolvimento principal: Arch Linux.

O ambiente exato deve ser registrado antes da primeira compilação:
- versão do Arch Linux;
- versão do kernel do host;
- arquitetura do host;
- versão do Git;
- versão do compilador;
- versão do Buildroot;
- espaço livre disponível;
- dependências instaladas.

## Ferramenta de build

Buildroot é o candidato inicial para gerar toolchain e root filesystem. A versão deve ser fixada no repositório ou registrada em arquivo de lock/documentação, evitando builds não reproduzíveis com `master`.

Manual: https://buildroot.org/downloads/manual/manual.html

## Organização sugerida do repositório

```text
DiscOS/
├── README.md
├── docs/
├── board/
│   └── cce-t77/
│       ├── linux.config
│       ├── rootfs-overlay/
│       └── post-build.sh
├── buildroot/
│   └── external.desc
├── kernel/
│   ├── config/
│   └── patches/
├── applications/
├── scripts/
├── tests/
└── reverse-engineering/
    └── original/
```

## Reprodutibilidade

Para cada build, registrar:
1. commit do DiscOS;
2. versão/tag do Buildroot;
3. configuração do Buildroot;
4. origem e commit do kernel;
5. patches aplicados;
6. versão da toolchain;
7. hash SHA-256 dos artefatos gerados;
8. comandos exatos utilizados.

## Segurança

Não executar scripts de instalação de firmware Android encontrados no pacote de referência. Não utilizar `dd` para gravar dispositivos físicos sem identificação inequívoca, backup e revisão independente do comando.
