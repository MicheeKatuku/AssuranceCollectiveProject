# Intégration continue : vérifier toujours, tester sur décision

## 1. Une règle, quatre plateformes

PracticeQA lance sa campagne à chaque push, et toutes les nuits : la cible est un site d'entraînement. Ici,
la cible est un portail réel et le compte celui d'un membre. Chaque campagne ouvre une vraie session,
consomme peut-être une tentative, et laisse des traces dans les journaux d'iA. La règle des pipelines en
découle, identique sur les quatre plateformes :

```mermaid
flowchart LR
  P["push · PR · MR"] --> Q["Qualité statique<br/>lint · format · types · traçabilité<br/>audit · collecte (--list)"]
  H(["lancement manuel<br/>navigateurs · environnement · filtre"]) --> Q2["Qualité statique"] --> C["Campagne<br/>1 job · 1 worker"] --> R["Rapport Allure<br/>seuil : 0 échec"]
```

- **Automatique** (push sur `main`, PR, MR) : qualité statique uniquement. Aucun navigateur ne s'ouvre sur
  le portail ; la collecte `--list` prouve seulement que chaque datapool est valide et chaque cas pris en charge.
- **Manuel** : la campagne. Trois paramètres, partout les mêmes : `browsers` (Edge par défaut),
  `environment` (`production` ou `recette`), `grep` (filtre facultatif).
- **Jamais** : de planification nocturne, de shards, de relance automatique, de publication du rapport
  sur un site (Pages).

## 2. Les fichiers

| Plateforme      | Fichier                     | Campagne lancée par                                   | Secrets                                              |
| --------------- | --------------------------- | ----------------------------------------------------- | ---------------------------------------------------- |
| GitHub Actions  | `.github/workflows/e2e.yml` | Actions › Tests E2E › _Run workflow_                  | Settings › Secrets and variables › Actions           |
| Azure Pipelines | `azure-pipelines.yml`       | _Run pipeline_ (`trigger: none`, `pr: none`)          | Library › groupe de variables `assurance-collective` |
| GitLab CI       | `.gitlab-ci.yml`            | Build › Pipelines › _Run pipeline_ (source `web`)     | Settings › CI/CD › Variables (Masked, Protected)     |
| Jenkins         | `Jenkinsfile`               | _Build with Parameters_ (`triggeredBy 'UserIdCause'`) | Credentials › Secret text (`ac-username`…)           |

Les trois secrets sont `AC_USERNAME`, `AC_PASSWORD` et `AC_CONTRACT_ID`. Tous sont facultatifs : absents,
les cas `@compte-reel` sont ignorés avec la raison et les autres s'exécutent. Le harnais traite comme
absente une variable vide (GitHub, GitLab) ou une macro non résolue `$(AC_USERNAME)` (Azure).

Toutes les campagnes posent `STEP_SCREENSHOTS=failure` : en CI, seule l'étape qui échoue est photographiée
(voir [rapports-allure.md](rapports-allure.md), § 5).

## 3. Azure DevOps, entièrement dans le navigateur

1. **Pipelines › New pipeline**, choisir le dépôt GitHub `assurance-collective`, puis
   _Existing Azure Pipelines YAML file_ › `/azure-pipelines.yml`.
2. **Pipelines › Library › + Variable group** nommé `assurance-collective` : `AC_USERNAME`, `AC_PASSWORD`,
   `AC_CONTRACT_ID`, chacun marqué secret (cadenas). Autoriser le pipeline à l'utiliser.
3. Décommenter la ligne `- group: assurance-collective` dans `azure-pipelines.yml` (commit depuis l'éditeur
   web d'Azure DevOps ou de GitHub).
4. **Run pipeline** : choisir navigateurs, environnement et filtre. Le rapport Allure est publié comme
   artefact du pipeline (`allure-report-assurance-collective`), les résultats JUnit dans l'onglet _Tests_.

Les agents hébergés par Microsoft sortent sur Internet depuis des adresses de centres de données. Un
fournisseur d'identité peut les traiter comme suspectes (vérification supplémentaire, blocage) : si la
connexion échoue en CI et réussit en local, c'est la première hypothèse à vérifier, avec iA.

## 4. Mettre à jour Playwright

La version de `@playwright/test` (`package.json`) et celle de l'image Docker
`mcr.microsoft.com/playwright:vX.Y.Z-noble` doivent avancer **ensemble**, dans la même PR :

| Fichier                         | Ligne à modifier                                   |
| ------------------------------- | -------------------------------------------------- |
| `package.json`                  | `"@playwright/test": "X.Y.Z"`, puis `npm install`  |
| `.github/workflows/e2e.yml`     | `image: mcr.microsoft.com/playwright:vX.Y.Z-noble` |
| `.gitlab-ci.yml`                | `image: mcr.microsoft.com/playwright:vX.Y.Z-noble` |
| `Jenkinsfile`                   | `PLAYWRIGHT_IMAGE`                                 |
| `ci/playwright-edge.Dockerfile` | ligne `FROM` et `playwright@X.Y.Z`                 |

Dependabot ouvre la PR du paquet (groupe `playwright`) mais ne sait pas modifier les images : c'est la
seule étape manuelle. Azure installe les navigateurs à la volée (`browsers:install -- --with-deps`) et n'a
pas d'image à suivre. Vérification : `npm run ci:verify` puis `npm run test:private` (aucun accès au portail).
