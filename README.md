# Assurance collective — tests automatisés de l'Espace Client

Ce dépôt automatise les tests du portail des membres d'un régime d'assurance collective. Le membre se connecte
sur la page « Espace Client » de <https://clients.ia.ca>, puis consulte ses contrats, garanties, documents,
réclamations et son profil dans l'espace membre. La pile est Playwright + TypeScript. Le harnais de test est
séparé du projet et les cas sont pilotés par des datapools. Les rapports Allure détaillent chaque étape,
quatre pipelines de CI sont fournis et des agents IA sont branchés sur le serveur MCP de Playwright.

Le dépôt reprend l'architecture de la plateforme PracticeQA : même harnais `@qa/core`, mêmes conventions,
mêmes agents. Il vit pourtant seul, avec sa propre branche `main` et son propre historique, sans dépendance
vers l'autre dépôt. La différence de fond tient à la cible. PracticeQA teste un site d'entraînement ; ici,
le portail est réel, le compte aussi, et les écrans montrent des données de santé et de paie. Presque toutes
les règles particulières de ce dépôt découlent de ce fait.

> **État.** 10 scénarios et 86 cas sont spécifiés en Gherkin. Deux scénarios sont automatisés (10 cas). Les
> 76 autres sont chargés comme cas « à automatiser » et apparaissent ignorés dans le rapport, avec ce qu'il reste
> à relever. **Aucun test n'a encore été exécuté** : le lint, les types, la traçabilité et la collecte
> (`--list`) ont été vérifiés, rien de plus.

## En une image

```mermaid
flowchart LR
  subgraph IA["Conception assistée (VS Code + Copilot)"]
    A1["agent<br/>qa-scenario-writer"] --> A2["agent<br/>qa-script-writer"] --> A3["agent<br/>qa-test-healer"]
  end
  subgraph Projet["projects/assurance-collective"]
    D["scenarios/web/*.md<br/>datapool/web/*.json"]
    G["gardes<br/>credentialsOf · environmentGuard"]
    T["specs Web<br/>+ cas à automatiser"]
    PO["Page Objects<br/>connexion · espace membre"]
  end
  subgraph Core["packages/core (@qa/core)"]
    H["étapes Gherkin · preuves<br/>datapools · masquage · config"]
  end
  S[".env local<br/>ou coffre de la CI"] -- AC_USERNAME<br/>AC_PASSWORD --> G
  A1 -. écrit .-> D
  A2 -. écrit .-> PO & T
  D --> T --> PO --> H
  G --> T
  H --> AL["Rapport Allure<br/>étapes en français<br/>capture de l'échec"]
  T --> CI["CI : GitHub · GitLab · Jenkins · Azure<br/>campagne au lancement manuel"]
```

Les identifiants ne traversent jamais le datapool. Un cas nomme un compte (`"account": "titulaire"`), et
la fixture `credentialsOf` le résout depuis l'environnement au moment du test. Si le compte est absent, le
cas est ignoré avec sa raison au lieu d'échouer.

## Démarrage rapide

Prérequis : Node.js ≥ 22.18 (version 22 recommandée, voir `.nvmrc`), VS Code et Microsoft Edge (déjà
présent sous Windows).

```bash
npm ci
```

```bash
npm run browsers:install
```

```bash
cp .env.example .env
```

```bash
npm run test:list
```

`test:list` affiche les 86 cas et les deux graines des agents sans ouvrir de navigateur. C'est le seul point
de départ sûr. Avant la première vraie campagne, il faut lire les règles ci-dessous puis renseigner le `.env`
avec un **compte de test**, pas un compte personnel.

Le premier passage se fait en trois paliers, et chacun valide une hypothèse avant d'engager la suivante.
`npm run test:private` ne touche pas au portail : il prouve que les navigateurs s'ouvrent en navigation
privée. `npm test -- --grep "TC-AC-CNX-00[1-4]"` ouvre la page de connexion sans compte. `TC-AC-CNX-005` se
connecte, et ne vient qu'en dernier.

### Commandes utiles

| Besoin                               | Commande                                                                                                                  |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Voir les tests sans les lancer       | `npm run test:list`                                                                                                       |
| Navigation privée seule (sans site)  | `npm run test:private`                                                                                                    |
| Fumée (connexion)                    | `npm run test:smoke`                                                                                                      |
| Toute la campagne                    | `npm test`                                                                                                                |
| Un cas, un scénario, une étiquette   | `npm test -- --grep TC-AC-CNX-004` · `--grep SC-AC-SESSION` · `--grep @securite`                                          |
| Quatre navigateurs (Edge en premier) | `BROWSERS=edge,chromium,firefox,safari npm run browsers:install` puis `… npm test`                                        |
| Qualité statique                     | `npm run lint` · `npm run typecheck` · `npm run format:check` · `npm run check:traceability` (tout : `npm run ci:verify`) |
| Rapport Allure                       | `npm run report` puis `npm run report:open`                                                                               |

## Organisation du dépôt

```text
packages/core/                     harnais @qa/core : générique, sans connaissance du portail (copie de PracticeQA)
projects/assurance-collective/
  scenarios/web/                   spécifications Gherkin en français, une par scénario
  datapool/web/                    scénarios et cas de test (JSON validé par Zod)
  src/datapool/schemas.ts          forme des données attendues ; PendingCase pour les cas à automatiser
  src/pages/                       Page Objects : connexion (clients.ia.ca), espace membre
  src/fixtures/                    test/expect du projet ; credentialsOf, environmentGuard
  tests/web/                       connexion, navigation privée, cas à automatiser
  tests/agents/                    graines des agents : page de connexion, espace membre connecté
.github/
  agents/ prompts/ instructions/   couche IA pour GitHub Copilot
  workflows/                       pipeline GitHub Actions + environnement de l'agent Copilot
.gitlab-ci.yml  Jenkinsfile  azure-pipelines.yml   les trois autres pipelines
ci/playwright-edge.Dockerfile      image Playwright + Edge pour Jenkins
.vscode/mcp.json                   serveur MCP Playwright, pointé sur ce projet
docs/                              documentation détaillée
```

## Ce que couvre la campagne

| Domaine                       | Scénarios                                                         | Cas | Automatisés |
| ----------------------------- | ----------------------------------------------------------------- | --: | ----------: |
| Connexion et sécurité d'accès | connexion, connexion refusée, session, navigation privée          |  34 |          10 |
| Espace membre                 | contrats, documents, garanties, réclamations, profil              |  41 |           0 |
| Transverse                    | langue, accessibilité, téléphone, réseau coupé, témoins, rapidité |  11 |           0 |
| **Total**                     | 10                                                                |  86 |          10 |

35 cas demandent un compte réel (`@compte-reel`). 20 sont réservés à la recette (`@recette-uniquement`) :
écritures, échecs de connexion répétés, contrôles d'autorisation. Le détail par scénario, et ce que chacun
peut faire ou non en production, est dans [le README du projet](projects/assurance-collective/README.md).

## Cinq règles inscrites dans le code

1. **Aucun identifiant dans le dépôt.** `AC_USERNAME`, `AC_PASSWORD` et `AC_CONTRACT_ID` viennent du `.env`
   (jamais versionné) ou du coffre de la CI.
2. **Rien d'irréversible en production.** La fixture automatique `environmentGuard` ignore tout cas
   `@recette-uniquement` tant que `AC_ENVIRONMENT` ne vaut pas `recette`, même si quelqu'un l'active par erreur.
3. **Un seul worker, aucune relance** (`AC_WORKERS=1`, `AC_RETRIES=0`). Avec un seul compte, deux sessions
   simultanées se contredisent, et un échec rejoué automatiquement sur un compte réel peut le verrouiller.
4. **Données personnelles hors des preuves.** Vidéo et traces sont désactivées par défaut, car une trace
   enregistre aussi les valeurs saisies. En CI, la capture n'est prise qu'à l'étape qui échoue, et aucun
   rapport n'est publié sur Pages.
5. **Campagne au lancement manuel seulement.** À chaque push ou PR, les quatre pipelines vérifient la qualité
   statique et la collecte. Aucun ne lance la campagne sans un humain.

## Intelligence artificielle

Trois agents Copilot se relaient. Le **rédacteur de scénarios** explore le portail via le serveur MCP de
Playwright. Il complète en place les valeurs « À relever » d'un cas à automatiser. Le **rédacteur de
scripts** écrit ensuite le schéma, enrichit le Page Object, crée la spec, puis exécute uniquement les
nouveaux cas. Le **réparateur** diagnostique les échecs sans boucler sur la connexion et sans jamais masquer
une anomalie du portail. Chaque relais est déclenché par un humain.

L'agent connecté part de la graine `seed-connecte.spec.ts`. Il ne voit ni ne tape le mot de passe, mais il
lit les pages de l'espace membre et les transmet au modèle. C'est la raison pour laquelle l'exploration se
fait avec un compte de test exclusivement. Voir [docs/agents-ia.md](docs/agents-ia.md).

## Documentation

| Document                                                                           | Contenu                                                                                             |
| ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [docs/architecture.md](docs/architecture.md)                                       | séparation des responsabilités, fixtures de garde, parallélisme bridé, lien avec PracticeQA         |
| [docs/datapool.md](docs/datapool.md)                                               | format, jetons, comptes nommés, cas à automatiser, étiquettes                                       |
| [docs/agents-ia.md](docs/agents-ia.md)                                             | serveur MCP, agents, graines, garde-fous                                                            |
| [docs/rapports-allure.md](docs/rapports-allure.md)                                 | étapes et captures, seuil de qualité, données personnelles dans les rapports                        |
| [docs/ci-cd.md](docs/ci-cd.md)                                                     | les quatre pipelines, secrets, Azure DevOps pas à pas dans le navigateur, mise à jour de Playwright |
| [docs/recommandations.md](docs/recommandations.md)                                 | modèle de menace, ce qui reste à décider, feuille de route                                          |
| [docs/tracabilite.md](docs/tracabilite.md)                                         | matrice exigences → fichiers → preuves, limites de la preuve                                        |
| [AGENTS.md](AGENTS.md)                                                             | règles de contribution pour les agents IA                                                           |
| [projects/assurance-collective/README.md](projects/assurance-collective/README.md) | couverture détaillée, configuration, points ouverts                                                 |

## Avant toute campagne contre le portail

Le portail appartient à iA Groupe financier. L'automatiser, même en simple lecture, relève de ses conditions
d'utilisation. Les cas de sécurité (verrouillage, autorisation entre membres, redirection ouverte) demandent
en plus une autorisation écrite. Ces cas sont déjà bridés vers la recette. Trois préalables restent donc
hors du code : l'accord d'iA, un compte de test et, idéalement, un environnement de recette.
[docs/recommandations.md](docs/recommandations.md) détaille qui doit trancher quoi.
