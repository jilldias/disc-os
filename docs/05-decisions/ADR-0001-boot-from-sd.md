# ADR-0001 — Utilizar cartão SD como mídia inicial de desenvolvimento

- **Estado:** Aceita
- **Data:** 2026-12-05
- **Contexto:** o tablet físico CCE T77 já iniciou, a partir do cartão SD, uma imagem Android alternativa da Positivo identificada como YPY_AB7D, conforme teste realizado pelo responsável pelo projeto. O desenvolvimento do DiscOS exige ciclos frequentes de gravação e teste.
- **Decisão:** utilizar o cartão SD como mídia de desenvolvimento e inicialização do DiscOS. Preservar o armazenamento interno durante a fase inicial.
- **Consequências positivas:**
  - reduz o risco de inutilizar a instalação Android existente;
  - permite testar imagens iterativamente;
  - separa o ambiente de desenvolvimento do armazenamento interno.
- **Limitações:**
  - a capacidade de iniciar Android pelo SD não garante que qualquer imagem Linux seja aceita;
  - o formato, o layout e os parâmetros de boot precisam corresponder ao mecanismo existente;
  - desempenho e confiabilidade dependerão do cartão utilizado.
- **Regras de segurança:**
  - não executar o `bin/install.sh` da ROM de referência;
  - não sobrescrever bootloader nem partições internas;
  - manter cópias e hashes dos artefatos originais;
  - exigir backup e plano de recuperação antes de qualquer alteração interna.
