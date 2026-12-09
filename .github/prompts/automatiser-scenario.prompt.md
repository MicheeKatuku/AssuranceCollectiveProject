---
agent: qa-script-writer
description: Automatiser une spécification et son datapool (schéma, Page Object, fixture, spec), puis exécuter.
---

Automatise la spécification `${input:specification:projects/assurance-collective/scenarios/web/documents.scenario.md}`
et son datapool associé.

Livrables attendus, dans cet ordre : schéma Zod typé du cas (à la place de `PendingCase`), Page Object, fixture,
spec, puis retrait du datapool de `tests/web/a-automatiser.spec.ts`.
Exécute uniquement les cas automatisés (`--grep TC-AC-…`), jamais un cas `@recette-uniquement` contre la production,
puis `npm run lint`, `npm run typecheck` et `npm run check:traceability`. Indique les fichiers créés ou modifiés.
