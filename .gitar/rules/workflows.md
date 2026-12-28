---
title: "Workflows fixados"
description: "Confere Actions fixadas e permissões mínimas."
when: "PRs que mudam .github/"
actions: "Comentar na linha que descumpre; não alterar código, rótulos, revisores, aprovação nem merge"
type: check
---

## O que conferir

- Todo `uses:` está no SHA completo do commit, com a versão em comentário, salvo exceção já anotada no próprio arquivo com o motivo.
- Permissões mínimas, `persist-credentials: false` nos checkouts, sem entrada não confiável em `run:` e sem marcador de pular o CI.

Fonte: `.coderabbit.yaml`.
