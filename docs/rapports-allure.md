# Rapports Allure : lire un résultat sans relancer le test

> Les illustrations viennent de PracticeQA, le dépôt frère dont ce projet reprend l'architecture : le rapport
> de l'assurance collective a exactement la même forme. Sa particularité, les données personnelles, est
> traitée au § 5.

## 1. Ce qu'un bon rapport doit permettre

Un rapport de test répond à trois publics. Le responsable de recette veut une **vue d'ensemble** :
quelles fonctionnalités sont couvertes, lesquelles régressent. Le développeur veut comprendre **un échec
sans le reproduire** : quelle étape, quel écran, quelle requête. L'auditeur veut une **preuve** : que
s'est-il passé, avec quelles données ?

Le framework structure chaque résultat pour ces trois lectures :

| Besoin                 | Réponse dans Allure                                                            | Source                      |
| ---------------------- | ------------------------------------------------------------------------------ | --------------------------- |
| Vue par fonctionnalité | arbre _epic → feature → story_                                                 | bloc `scenario` du datapool |
| Priorisation           | gravité (`blocker` … `trivial`), étiquettes `@smoke`, `@negative`              | `severity`, `tags` du cas   |
| Traçabilité            | ID du cas dans le titre, lien vers la spécification Gherkin, ticket (`issue`)  | datapool                    |
| Données du cas         | onglet _Paramètres_ (valeurs sensibles masquées `••••••`)                      | fixture `caseMetadata`      |
| Déroulé                | étapes Gherkin en français : _Étant donné, Quand, Alors, Et, Mais_             | `StepRunner`                |
| Preuve visuelle        | capture après **chaque** étape ; capture **pleine page** de l'étape qui échoue | `EvidenceCollector`         |
| Preuve technique       | requêtes et réponses API (JSON masqué), trace Playwright, vidéo                | `ApiClient`, Playwright     |
| Tendance               | historique des 20 dernières campagnes, tests instables                         | `allure-history/`           |

![Détail d'un cas en échec : erreur, trace Playwright et paramètres masqués](images/allure-failed-step.png)

## 2. Étapes et captures : le mécanisme

```mermaid
sequenceDiagram
  participant S as Spec
  participant R as StepRunner
  participant P as page
  participant A as Allure
  S->>R: steps.when("il tente de se connecter…", action)
  R->>A: ouvre l'étape « Quand il tente de se connecter… »
  R->>P: exécute l'action
  alt l'action réussit
    R->>P: capture (viewport ou pleine page)
    R->>A: pièce jointe « 03 · Quand il tente… » dans l'étape
  else l'action échoue
    R->>P: capture pleine page
    R->>A: pièce jointe « 04 · ÉCHEC · Quand il tente… » dans l'étape fautive
    R-->>S: relance l'erreur d'origine (le test échoue normalement)
  end
  R->>A: ferme l'étape (statut, durée, ligne du code source)
```

L'étape porte l'**emplacement dans la spec** (fichier et ligne), pas celui du harnais. Allure affiche donc
le bon extrait de code autour de l'échec. Les captures sont numérotées dans l'ordre d'exécution, ce qui
permet de lire le parcours comme une bande dessinée.

![Étapes d'un cas avec la capture jointe à chaque étape](images/allure-steps.png)

Les méthodes des Page Objects décorées par `@step('Saisir l’identifiant {0}')` apparaissent comme
sous-étapes. Leurs arguments sont formatés dans le titre et **masqués** s'ils sont sensibles.

### Réglages

| Variable                    | Valeurs                                                       | Effet                                                          |
| --------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------- |
| `STEP_SCREENSHOTS`          | `all` (défaut), `failure`, `off`                              | capture après chaque étape, à l'échec seulement, ou jamais     |
| `STEP_SCREENSHOT_FULL_PAGE` | `false` (défaut), `true`                                      | pleine page pour toutes les captures (toujours vrai à l'échec) |
| `STEP_LANGUAGE`             | `fr` (défaut), `en`                                           | mots-clés _Étant donné…_ ou _Given…_                           |
| `VIDEO`                     | `retain-on-failure` (défaut), `on`, `off`                     | vidéo de l'exécution                                           |
| `TRACE`                     | `retain-on-failure` en local, `retain-on-first-failure` en CI | trace Playwright, ouvrable depuis Allure                       |
| `KEEP_ALLURE_RESULTS`       | `false` (défaut), `true`                                      | cumuler plusieurs commandes dans un même rapport               |

Une étape sans valeur visuelle (appel API dans un test Web) passe `{ screenshot: false }`. Une capture
d'écran n'y prouverait rien, et elle alourdirait le rapport.

## 3. Produire et consulter le rapport

```bash
npm test                 # exécution : résultats bruts dans projects/assurance-collective/allure-results
npm run report           # génération : projects/assurance-collective/allure-report (Allure 3, interface en français)
npm run report:open      # consultation dans le navigateur
```

`allure-results` est **vidé au début de chaque campagne** (`globalSetup`), sinon le rapport mélangerait
d'anciennes exécutions. L'historique, lui, vit à part (`allure-history/history.jsonl`, 20 campagnes) :
les tendances et la détection des tests instables survivent au nettoyage. En CI, ce fichier est
conservé d'un pipeline à l'autre par le cache de la plateforme.

![Page d'accueil du rapport : synthèse et arbre des comportements](images/allure-overview.png)

Le rapport HTML natif de Playwright reste disponible (`npm run report:html`), avec ses vues de trace
et de diff d'images. Il est plus technique et moins orienté recette.

## 4. Seuil de qualité

À la fin de chaque campagne en CI :

```bash
npx allure quality-gate ./allure-results --max-failures 0
```

Une campagne **vide** (filtre `--grep` erroné, spec exclue par mégarde) passerait ce seuil, puisque aucun
test n'a échoué. Le garde-fou est placé plus tôt : chaque push et chaque PR exécutent `npm run test:list`,
qui échoue si un datapool est invalide ou si un cas n'est pris en charge par aucun bloc de test. Le nombre
de tests réellement exécutés varie, lui, selon le compte configuré et l'environnement (`@compte-reel`,
`@recette-uniquement`) : un nombre minimal fixe serait faux une fois sur deux.

## 5. Données personnelles dans les rapports

Un rapport de PracticeQA ne montre qu'un site d'entraînement. Celui-ci peut montrer l'espace d'un membre :
contrats, garanties, réclamations, coordonnées. Les réglages en tiennent compte :

| Preuve                     | Défaut local         | En CI            | Pourquoi                                                             |
| -------------------------- | -------------------- | ---------------- | -------------------------------------------------------------------- |
| Capture après chaque étape | oui (`all`)          | non (`failure`)  | utile pour écrire un test, superflue une fois le test stable         |
| Capture de l'étape fautive | oui, pleine page     | oui, pleine page | c'est la preuve d'un échec : on la garde, et on restreint l'accès    |
| Trace Playwright           | non (`AC_TRACE=off`) | non              | une trace enregistre aussi les valeurs saisies, mot de passe compris |
| Vidéo                      | non (`AC_VIDEO=off`) | non              | rejoue tout l'écran du membre                                        |
| Paramètres du cas          | masqués              | masqués          | `maskDeep` remplace mots de passe, jetons, cookies par `••••••`      |

Le nom d'utilisateur n'apparaît dans aucun titre d'étape, et l'en-tête du rapport indique seulement si un
compte est configuré (`compte_configure : oui`). Les artefacts de CI sont conservés 7 jours, ne sont jamais
publiés sur GitHub Pages ni sur GitLab Pages, et se partagent au sein de l'équipe, pas au-delà.

## 6. Le rapport lu par une IA

```bash
npx allure agent inspect ./allure-results --report off -o .allure-agent
npx allure agent query --from .allure-agent findings
```

La sortie (`index.md`, `manifest/*.jsonl`) est conçue pour un LLM : synthèse, échecs, constats,
commandes de relance ciblée. C'est le point d'entrée recommandé pour l'agent `qa-test-healer` (voir
[agents-ia.md](agents-ia.md)).
