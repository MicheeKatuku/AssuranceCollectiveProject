# Matrice de traçabilité : exigences → fichiers → preuves

Ce document relie chaque demande à l'origine du dépôt aux fichiers qui la réalisent et au contrôle qui la
prouve. Une particularité domine tout le reste : la consigne était de **ne lancer aucun test**. Les preuves
disponibles sont donc toutes statiques. Ce sont le lint, les types, la traçabilité, la collecte (`--list`)
et l'audit des dépendances. Ce qu'elles ne prouvent pas est dit au §4, sans détour.

```mermaid
flowchart LR
  E["Exigence"] --> F["Fichiers<br/>qui la réalisent"]
  F --> C{"Contrôle"}
  C -- statique --> A["commande npm<br/>rejouée en CI à chaque push"]
  C -- revue --> R["lecture de la PR<br/>+ documentation"]
  C -. exécution .-> X["campagne réelle<br/>pas encore faite"]
```

## 1. Exigences

| #   | Exigence                                                               | Réalisation                                                                                                                                                                  | Preuve                                                                                                                                                     |
| --- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Un projet « assurance collective » ciblant l'Espace Client             | `projects/assurance-collective/` ; `src/config/env.ts` (`AC_LOGIN_URL`, `AC_PORTAL_URL`) ; `src/pages/{connexion,espace-membre}.page.ts`                                     | `npm run typecheck`                                                                                                                                        |
| 2   | Les identifiants fournis sur capture d'écran ne sont jamais versionnés | `.env.example` (valeurs vides), `.gitignore` (`.env`), `src/support/accounts.ts`, fixture `credentialsOf` (compte nommé, résolu à l'exécution), secrets des quatre pipelines | recherche textuelle du nom d'utilisateur, du mot de passe et du numéro de contrat sur tous les fichiers suivis : aucun résultat                            |
| 3   | Tous les scénarios possibles                                           | 10 spécifications `scenarios/web/*.scenario.md`, 10 datapools ; schéma `PendingCase` pour les 76 cas pas encore automatisables ; `tests/web/a-automatiser.spec.ts`           | `npm run check:traceability` : 10 scénarios et 86 cas reliés à leur spécification ; `npm run test:list` : 86 tests collectés                               |
| 4   | Ne lancer aucun test                                                   | campagne au lancement manuel sur les quatre CI (`trigger: none`, `workflow_dispatch`, `web`, `UserIdCause`) ; aucun hook de démarrage                                        | les seuls résultats Allure produits pendant la construction sont 602 résultats `skipped`, sans étape, de durée nulle, laissés par `--list`, puis supprimés |
| 5   | Un dépôt séparé de PracticeQA, avec sa propre branche `main`           | dépôt GitHub `AssuranceCollectiveProject`, historique indépendant ; `package.json` (_workspaces_ `packages/*`, `projects/*`) ; `package-lock.json` sans entrée PracticeQA    | `npm ci` accepte le verrou ; deux espaces de travail seulement : `@qa/core` et `@qa/assurance-collective`                                                  |
| 6   | La même architecture que PracticeQA                                    | `packages/core/` ; `.github/{agents,prompts,instructions,workflows}/` ; `AGENTS.md` ; `.vscode/mcp.json` ; `.gitlab-ci.yml`, `Jenkinsfile`, `azure-pipelines.yml` ; `docs/`  | `diff -r` du harnais avec celui de PracticeQA : sources et `package.json` identiques ; `npm run ci:verify`                                                 |
| 7   | Edge en premier, Safari, navigation privée                             | `BROWSERS=edge` par défaut ; projets `web-<navigateur>` ; `SC-AC-PRIVATE` (5 cas, page synthétique, aucun accès au portail)                                                  | `test:list` : projet `web-edge` ; avec `BROWSERS=edge,chromium,firefox,safari`, 344 tests collectés (86 × 4)                                               |
| 8   | Azure DevOps entièrement depuis le navigateur                          | `azure-pipelines.yml` (paramètres, groupe de variables, seuil de qualité) ; `docs/ci-cd.md` §3 pas à pas                                                                     | revue ; le pipeline n'a pas tourné                                                                                                                         |
| 9   | Les agents IA peuvent compléter le projet                              | agents et prompts adaptés au portail ; graines `tests/agents/seed.spec.ts` et `seed-connecte.spec.ts` ; `PendingCase` à compléter en place ; `copilot-setup-steps.yml`       | revue ; outils et relais `send: false` lisibles dans chaque agent                                                                                          |

## 2. Contraintes propres à un portail réel

| Contrainte                                | Réalisation                                                                                                                              | Preuve                                                    |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Rien d'irréversible en production         | 20 cas `@recette-uniquement` ; fixture automatique `environmentGuard` (exige `AC_ENVIRONMENT=recette`)                                   | `npm run typecheck` ; lecture de `src/fixtures/index.ts`  |
| Une seule session à la fois, pas de rejeu | `AC_WORKERS=1`, `AC_RETRIES=0` par défaut ; préfixe `AC_` pour qu'un réglage générique ne s'applique pas                                 | `src/config/env.ts` ; collecte réussie avec ces valeurs   |
| Données personnelles hors des preuves     | `AC_VIDEO=off`, `AC_TRACE=off` ; `STEP_SCREENSHOTS=failure` en CI ; aucune publication Pages ; aucun identifiant dans les titres d'étape | revue des quatre pipelines ; `docs/rapports-allure.md` §5 |
| Dépendances saines                        | versions alignées sur PracticeQA (Playwright 1.65.2), image Docker de même version                                                       | `npm audit --audit-level=high` : 0 vulnérabilité          |

## 3. Critères d'acceptation

| Critère                                   | Commande                                       | Résultat constaté                                     |
| ----------------------------------------- | ---------------------------------------------- | ----------------------------------------------------- |
| Lint, format, types et traçabilité verts  | `npm run ci:verify`                            | code de sortie 0                                      |
| Chaque cas cité dans sa spécification     | `npm run check:traceability`                   | 10 scénarios et 86 cas                                |
| Toute la campagne se collecte sans erreur | `npm run test:list`                            | 86 tests dans 3 fichiers ; 344 sur quatre navigateurs |
| Verrou de dépendances cohérent            | `npm ci`                                       | 267 paquets installés, aucun écart                    |
| Aucun test exécuté                        | inspection de `allure-results` avant nettoyage | 602 résultats, tous `skipped`, 0 étape, début = fin   |

## 4. Limites de la preuve

- **Rien n'a été exécuté.** Aucun sélecteur n'a été confronté au portail. Les libellés de la page de
  connexion viennent d'une capture d'écran, pas du code de la page. Le premier passage de `TC-AC-CNX-001` à
  `004` est donc la première vraie preuve, et il peut échouer pour une raison aussi simple qu'un libellé.
- **Vérification en deux étapes inconnue.** Si le compte en exige une, `TC-AC-CNX-005` et tout le parcours
  connecté sont bloqués jusqu'à l'obtention d'un compte de test adapté.
- **Pipelines non exécutés.** Les quatre fichiers sont syntaxiquement cohérents avec ceux de PracticeQA,
  dont le pipeline GitHub a tourné. Celui-ci ne tournera qu'une fois le dépôt poussé, et la campagne
  qu'une fois les secrets posés.
- **Agents non rejoués.** Leur comportement dépend du modèle de Copilot. L'exploration de l'espace membre
  attend un compte de test.
- **Harnais dupliqué.** `packages/core` est aujourd'hui identique à celui de PracticeQA, mais rien ne le
  garantit dans la durée. Un correctif apporté d'un côté doit être reporté de l'autre, tant que `@qa/core`
  n'est pas publié comme paquet versionné (`docs/recommandations.md`, feuille de route).
