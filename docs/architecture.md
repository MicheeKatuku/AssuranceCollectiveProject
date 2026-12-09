# Architecture du framework

## 1. Le problème de départ

Une suite de tests automatisés vieillit mal pour trois raisons, presque toujours les mêmes. Les données
sont **mêlées au code** : ajouter un cas oblige à toucher un script. Le savoir-faire technique (captures,
rapports, appels HTTP, secrets) est **recopié** dans chaque projet, puis il dérive. Et un échec se lit
mal, faute d'étapes nommées et de preuves rattachées à l'étape fautive.

L'architecture retenue répond à chacune de ces causes par une séparation explicite :

| Préoccupation                                               | Où elle vit                                   | Qui la modifie                          |
| ----------------------------------------------------------- | --------------------------------------------- | --------------------------------------- |
| _Quoi_ tester (cas, données, résultats attendus)            | `datapool/*.json` + `scenarios/*.scenario.md` | analyste QA, agent `qa-scenario-writer` |
| _Comment_ interagir avec l'application                      | Page Objects (`src/pages`)                    | SDET, agent `qa-script-writer`          |
| _Ce qui_ est vérifié, étape par étape                       | specs (`tests/web`)                           | SDET, agent `qa-script-writer`          |
| Mécanique commune (étapes, preuves, HTTP, masquage, config) | harnais `@qa/core`                            | équipe framework, sur revue             |

## 2. Vue d'ensemble

```mermaid
flowchart TB
  subgraph repo["Monorepo npm (workspaces)"]
    direction TB
    subgraph core["packages/core — @qa/core (harnais)"]
      direction LR
      C1["config<br/>defineEnv · .env"]
      C2["data<br/>datapool · interpolation · registre"]
      C3["steps<br/>StepRunner · @step"]
      C4["reporting<br/>EvidenceCollector · Allure"]
      C5["api<br/>ApiClient · matchers"]
      C6["web<br/>BasePage · en-têtes cadrés"]
      C7["security<br/>masquage"]
      C8["services<br/>LocalService"]
    end
    subgraph proj["projects/assurance-collective — @qa/assurance-collective (projet de test)"]
      direction LR
      P1["datapool/ + scenarios/"]
      P2["src/datapool/schemas.ts"]
      P3["src/pages · src/support"]
      P4["src/fixtures"]
      P5["tests/web"]
    end
    proj -- "importe uniquement depuis @qa/core" --> core
  end
  core -. "peerDependencies" .-> PW["@playwright/test"]
  core -. .-> AL["allure-js-commons"]
  P5 --> SUT2["Espace membre<br/>iac.secureweb.inalco.com"]
  SUT2 -- "sans session : SAML" --> SUT1["Espace Client<br/>clients.ia.ca"]
```

Le harnais est **compilé et typé** comme une bibliothèque (`tsc -b`, déclarations `.d.ts`). Il ne connaît
aucune application : aucune URL, aucun sélecteur, aucune donnée métier. C'est pourquoi il a pu être repris
tel quel de la plateforme PracticeQA, dont ce dépôt partage l'architecture sans partager l'historique. C'est
aussi le critère qui garantit la séparation : si une modification du harnais nomme l'application testée, elle
n'est pas à sa place.

Les dépendances `@playwright/test` et `allure-js-commons` sont déclarées _peer_ : le projet de test fixe
leur version, et le harnais n'en embarque pas une seconde copie. Deux copies de `@playwright/test`
produiraient deux objets `test` incompatibles, une erreur classique et déroutante.

## 3. Du datapool au rapport : le cycle de vie d'un cas

```mermaid
sequenceDiagram
  autonumber
  participant J as datapool JSON
  participant L as Chargeur (@qa/core)
  participant S as Spec Playwright
  participant F as Fixtures
  participant R as StepRunner
  participant A as Allure
  J->>L: lecture du fichier
  L->>L: interpolation ${env:…} et ${uniq}
  L->>L: validation Zod (scénario + schéma du cas)
  L->>L: unicité des IDs, enregistrement dans le registre
  L-->>S: Datapool typé
  S->>S: describeScenario / forEachCase : 1 cas = 1 test
  F->>A: métadonnées du cas (epic, feature, story, gravité, paramètres masqués)
  S->>R: given / when / then / and / but
  R->>A: étape nommée + capture après l'étape
  R--xA: en cas d'échec : capture pleine page « ÉCHEC · … » dans l'étape fautive
```

Quelques décisions méritent d'être justifiées :

- **La validation a lieu à la collecte, pas à l'exécution.** Un datapool invalide (champ manquant, gravité
  inconnue, ID dupliqué) arrête `playwright test --list` avec un message qui nomme le fichier et le champ.
  Une erreur de saisie ne devient jamais un test rouge, ce qui serait trompeur.
- **Chaque cas est un test Playwright à part entière.** Une boucle _à l'intérieur_ d'un test arrêterait la
  série au premier échec. Ici, `forEachCase` déclare un test par cas : l'échec de `TC-AC-CNX-004` n'empêche
  pas `TC-AC-CNX-005` de s'exécuter, et chaque cas a son propre statut, sa trace et son rapport.
- **Un cas qui n'est déclaré par aucun test fait échouer la collecte.** `forEachCase` accepte un filtre
  (garde de type) qui oriente les cas vers le bon bloc (`form-displayed`, `redirected-to-login`, `member-space`…). Le
  harnais vérifie que chaque cas du datapool est pris en charge **exactement une fois**. Un cas oublié
  par un filtre mal écrit ne disparaît donc pas en silence.
- **Un cas désactivé reste visible.** `"enabled": false` produit un `test.skip` qui porte la raison
  déclarée (`skipReason`). Il apparaît « ignoré » dans Allure, il ne s'évapore pas.
- **Un cas spécifié mais pas encore automatisé est désactivé par construction.** Le schéma `PendingCase`
  refuse `"enabled": true` : la spec `a-automatiser.spec.ts` charge ces datapools, chaque cas apparaît
  ignoré avec ce qu'il reste à relever, et personne ne peut croire couvert un cas qu'aucun script n'exécute.

## 4. Les fixtures : une chaîne de responsabilités

```mermaid
flowchart LR
  subgraph test["Portée test (1 par cas)"]
    T1["evidence"] --> T2["page<br/>(liée aux preuves)"]
    T2 --> T3["steps<br/>StepRunner"]
    T2 --> T5["Page Objects<br/>connexionPage, espaceMembrePage"]
    T6["credentialsOf(compte)<br/>AC_USERNAME / AC_PASSWORD"] --> T5
    T7["environmentGuard (auto)<br/>@recette-uniquement hors recette → ignoré"]
    T9["caseMetadata (auto)"]
  end
```

`@qa/core` fournit les fixtures génériques (`evidence`, `page`, `steps`, `api`, `testCase`,
`caseMetadata`, `openWindow`). Le projet les **étend** dans `src/fixtures/index.ts` avec ce qui lui est
propre : Page Objects, comptes nommés, garde d'environnement. Les specs n'importent `test` et `expect` que
de ce fichier, jamais directement de `@playwright/test`.

Deux fixtures portent les règles d'un portail réel. `credentialsOf('titulaire')` résout un compte nommé
dans l'environnement ; s'il manque, le test est **ignoré** avec la raison, au lieu d'échouer. La fixture
automatique `environmentGuard` ignore d'office tout cas étiqueté `@recette-uniquement` tant que
`AC_ENVIRONMENT` ne vaut pas `recette` : la règle ne dépend pas de la vigilance de celui qui lance.

`caseMetadata` est une fixture _automatique_ : elle s'exécute pour chaque test sans être demandée. Elle
retrouve le cas courant dans le registre (grâce à l'annotation `case` posée par `caseDetails`) et publie
ses paramètres dans Allure. Les valeurs sensibles sont masquées, et les paramètres sont exclus du
`historyId`, pour qu'un mot de passe tourné ne casse pas l'historique.

## 5. Le parallélisme, volontairement bridé

Le parallélisme reste une propriété de **conception** : `fullyParallel: true`, aucun état partagé, un
contexte de navigateur neuf par test. Chaque cas pourrait tourner sur n'importe quel worker.

Le **réglage**, lui, est bridé : `AC_WORKERS=1` et `AC_RETRIES=0` par défaut, un seul job en CI, aucun
shard. La raison n'est pas technique. Il n'y a qu'un compte membre ; deux sessions simultanées du même
membre fausseraient les cas de session et ressembleraient, vues du portail, à un usage anormal du compte.
Une relance automatique, elle, rejouerait une connexion réelle à l'insu de l'équipe. Le jour où un
environnement de recette fournit plusieurs comptes de test, il suffit d'élever `AC_WORKERS` : rien dans
le code ne suppose l'exécution séquentielle. `maxFailures: 0` garantit qu'aucun seuil d'échecs
n'interrompt la campagne : tous les cas sont toujours exécutés et rapportés.

## 6. Projets Playwright et navigateurs

| Projet Playwright  | Contenu        | Navigateur                         | Commande                         |
| ------------------ | -------------- | ---------------------------------- | -------------------------------- |
| `web-<navigateur>` | `tests/web`    | un projet par entrée de `BROWSERS` | `npm test`                       |
| `agents`           | `tests/agents` | premier navigateur de `BROWSERS`   | seulement si `PW_AGENTS=1` (MCP) |

### Navigateurs : Edge d'abord, tous en navigation privée

Le catalogue vit dans le harnais (`packages/core/src/web/browsers.ts`), pas dans le projet : tout projet
de test hérite des mêmes noms, du même ordre et du même mode privé.

| Nom `BROWSERS` | Navigateur réel                   | Moteur   | Drapeau de navigation privée        | Installation               |
| -------------- | --------------------------------- | -------- | ----------------------------------- | -------------------------- |
| `edge`         | Microsoft Edge (canal `msedge`)   | Chromium | `--inprivate`                       | dépôt Microsoft (`msedge`) |
| `chromium`     | Chromium fourni par Playwright    | Chromium | `--incognito`                       | `chromium`                 |
| `firefox`      | Firefox fourni par Playwright     | Gecko    | `browser.privatebrowsing.autostart` | `firefox`                  |
| `safari`       | WebKit, profil « Desktop Safari » | WebKit   | aucun : contextes éphémères natifs  | `webkit`                   |

`parseBrowsers()` accepte les alias `webkit` et `msedge`, retire les doublons et **remet toujours la liste
dans cet ordre** : Edge passe en premier, quel que soit l'ordre de saisie.

La navigation privée tient sur deux niveaux. Au niveau de la **fenêtre**, Playwright donne à chaque test
un contexte neuf, en mémoire, détruit à la fin du test. Au niveau du **navigateur**, `browserUse()` ajoute
le drapeau natif de chacun. Le scénario `SC-AC-PRIVATE` vérifie l'effet, sur chaque navigateur : une
trace (stockage local, cookie persistant, IndexedDB) écrite dans une fenêtre n'est jamais lisible depuis
une autre, ni après fermeture, ni en parallèle. Pour un portail de membres, c'est plus qu'une question de
stabilité : une session qui survivrait à son test ouvrirait l'espace membre au test suivant. Safari, enfin,
est piloté par **WebKit**, son moteur : Playwright ne sait pas piloter Safari.app.

## 7. Un dépôt frère de PracticeQA

Ce dépôt reprend l'architecture de la plateforme PracticeQA (même harnais, mêmes conventions, mêmes agents),
mais il en est **indépendant** : son propre historique, sa propre branche `main`, ses propres pipelines et
secrets. Rien ne passe de l'un à l'autre par une fusion.

Le prix de cette indépendance est connu : `packages/core` existe en deux exemplaires. Une correction du
harnais faite d'un côté doit être reportée de l'autre, à la main. Si les deux dépôts vivent longtemps, la
bonne réponse est de publier `@qa/core` comme paquet versionné (GitHub Packages ou Azure Artifacts) et d'en
dépendre des deux côtés ; tant que le harnais bouge peu, la copie reste le choix le plus simple.

```text
projects/
  assurance-collective/   ← le projet de ce dépôt
  autre-portail/          ← un second projet éventuel : copier la structure, pas le code
    datapool/ scenarios/ src/{config,datapool,pages,support,fixtures}/ tests/
    playwright.config.ts  allurerc.mjs  package.json (dépend de @qa/core)
```
