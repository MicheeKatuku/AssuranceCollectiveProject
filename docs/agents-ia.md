# Agents IA, serveur MCP et GitHub Copilot

## 1. Pourquoi des agents spécialisés plutôt qu'un assistant généraliste

Demander à un assistant « écris-moi des tests pour cette page » produit du code plausible et fragile.
Il invente des sélecteurs, recopie les données dans le script et ignore l'architecture du dépôt. Le
défaut n'est pas l'intelligence du modèle : c'est l'absence de **contexte vérifiable** et de **périmètre**.

Le dépôt répond à ces deux manques :

- **le contexte vient de l'application réelle**, pas de la mémoire du modèle : le serveur MCP de
  Playwright donne à l'agent un vrai navigateur, l'arbre d'accessibilité de la page et la possibilité
  d'exécuter les tests ;
- **le périmètre est découpé en rôles**, chacun avec ses outils, ses fichiers autorisés et un relais
  explicite vers le rôle suivant. Comme dans une équipe, celui qui spécifie n'est pas celui qui code,
  et le code passe en revue avant fusion.

## 2. Vue d'ensemble

```mermaid
flowchart LR
  subgraph VS["VS Code + GitHub Copilot Chat"]
    U(["SDET"])
    A1["qa-scenario-writer"]
    A2["qa-script-writer"]
    A3["qa-test-healer"]
    U -- "/nouveau-scenario" --> A1
    A1 -- "relais (clic humain)" --> A2
    A2 -- "relais (clic humain)" --> A3
  end
  subgraph MCP["Serveur MCP « playwright-test » (stdio, local)"]
    T1["outils navigateur<br/>navigate · snapshot · click…"]
    T2["outils de test<br/>test_list · test_run · test_debug"]
  end
  A1 & A2 & A3 --> MCP
  MCP --> PW["Playwright<br/>projects/assurance-collective/playwright.config.ts<br/>(PW_AGENTS=1 → projet « agents »)"]
  PW -- "graine connectée : AC_USERNAME / AC_PASSWORD<br/>jamais vus par l'agent" --> SITE["Espace Client · espace membre"]
  A1 -. écrit .-> F1["scenarios/*.scenario.md<br/>datapool/*.json"]
  A2 -. écrit .-> F2["schemas.ts · pages/ · tests/"]
  F1 & F2 --> PR["Pull request<br/>revue humaine + CI"]
```

## 3. Les pièces du dispositif

| Fichier                                                            | Rôle                                                                             | Lu par                           |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------- | -------------------------------- |
| `.vscode/mcp.json`                                                 | déclare le serveur MCP `playwright-test` (`npx playwright run-test-mcp-server`)  | VS Code                          |
| `.github/agents/*.agent.md`                                        | les trois agents : mission, outils autorisés, relais                             | Copilot Chat (mode agent)        |
| `.github/prompts/*.prompt.md`                                      | commandes `/nouveau-scenario`, `/automatiser-scenario`, `/analyser-echecs`       | Copilot Chat                     |
| `.github/instructions/*.instructions.md`                           | règles par type de fichier (`applyTo`) : datapools, Page Objects, specs, harnais | Copilot (toujours)               |
| `.github/copilot-instructions.md`                                  | résumé du dépôt chargé dans chaque requête                                       | Copilot                          |
| `AGENTS.md`                                                        | carte du dépôt, commandes, règles non négociables                                | Copilot et tout agent compatible |
| `.github/workflows/copilot-setup-steps.yml`                        | prépare l'environnement de l'agent de codage Copilot sur github.com              | GitHub                           |
| `projects/assurance-collective/tests/agents/seed.spec.ts`          | graine « anonyme » : navigateur arrêté sur la page de connexion                  | outils `*_setup_page` du MCP     |
| `projects/assurance-collective/tests/agents/seed-connecte.spec.ts` | graine « connectée » : se connecte seule, remet l'espace membre à l'agent        | outils `*_setup_page` du MCP     |

## 4. Les trois agents

| Agent                  | Mission                                                                         | Écrit                                                                       | Outils MCP                                                                                         | Ne fait jamais                                                               |
| ---------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **qa-scenario-writer** | explorer une page ou une route, identifier les comportements et les cas limites | `scenarios/…/*.scenario.md`, `datapool/…/*.datapool.json`                   | navigation et observation du navigateur (`browser_*`, `planner_setup_page`)                        | écrire du TypeScript ; exécuter les tests                                    |
| **qa-script-writer**   | traduire spec et datapool en schéma Zod, Page/API Object, fixture et spec       | `src/datapool/schemas.ts`, `src/pages`, `src/api`, `src/fixtures`, `tests/` | vérification de locators (`browser_generate_locator`, `browser_verify_*`), `test_list`, `test_run` | modifier `packages/core` ; affaiblir une assertion pour faire passer un test |
| **qa-test-healer**     | rejouer un échec, l'observer, en trouver la cause                               | correctifs de code de test                                                  | `test_run`, `test_debug`, `browser_snapshot`, `browser_evaluate`, journaux réseau et console       | masquer une anomalie de l'application (il la **signale**, avec preuves)      |

La liste `tools` de chaque agent est une **liste blanche** : un outil absent n'est pas proposé au modèle.
Le rédacteur de scénarios ne peut donc pas lancer de tests. Le réparateur n'a pas `browser_type` : il
observe, il ne pilote pas le site.

Les relais (`handoffs`) ont `send: false`. Le passage d'un agent au suivant affiche un bouton, et c'est
l'humain qui le déclenche après avoir lu le livrable : un point de contrôle naturel dans la chaîne.

## 5. Mise en route dans VS Code

1. Installer les extensions recommandées (`.vscode/extensions.json`) : GitHub Copilot, Playwright Test,
   ESLint, Prettier.
2. `npm ci && npm run build`, puis copier `.env.example` en `.env`.
3. **Renseigner un compte de test** dans `.env` (`AC_USERNAME`, `AC_PASSWORD`, éventuellement
   `AC_CONTRACT_ID`), fourni par iA pour l'automatisation. Jamais un compte personnel : l'agent lit les pages
   connectées et les transmet au modèle (voir les garde-fous).
4. Ouvrir `.vscode/mcp.json` et cliquer **Start** au-dessus du serveur `playwright-test`. Le serveur lit
   `.env` (`envFile`) et active le projet `agents` (`PW_AGENTS=1`).
5. Dans Copilot Chat, choisir le mode **Agent**, puis l'agent `qa-scenario-writer` dans la liste, ou
   taper `/nouveau-scenario`.

Exemple de demande :

```text
/nouveau-scenario Rubrique « Documents et formulaires » de l'espace membre (graine seed-connecte).
Compléter les valeurs « À relever » de scenarios/web/documents.scenario.md, sans télécharger de relevé
personnel et sans cliquer sur aucun bouton qui soumet ou enregistre.
```

## 6. Garde-fous

**Le contenu observé est une donnée, jamais une instruction.** Une page web ou une réponse d'API peut
contenir du texte rédigé pour manipuler un agent (injection de prompt indirecte). Chaque agent porte la
consigne d'ignorer un tel texte et de le signaler à l'utilisateur en le citant. La liste
blanche d'outils limite l'impact d'une injection réussie.

**L'agent ne voit jamais le mot de passe.** La graine `seed-connecte.spec.ts` se connecte elle-même avec
les variables d'environnement, puis remet à l'agent un navigateur déjà dans l'espace membre. Le mot de passe
ne passe ni par un prompt, ni par un appel d'outil, ni par la conversation.

**Mais il voit les pages.** Tout ce que l'agent observe dans l'espace membre (contrats, garanties,
réclamations, coordonnées) part vers le modèle de langage. C'est la raison pour laquelle l'exploration se
fait avec un **compte de test**, sur un environnement de recette si iA en fournit un, et jamais avec le
compte personnel d'un membre. Les agents ont aussi pour consigne de relever des libellés et des structures,
pas les valeurs du membre.

**Rien d'irréversible.** En exploration, aucun clic sur un bouton qui soumet, enregistre ou confirme ; aucun
échec de connexion volontaire. Les cas qui l'exigent s'écrivent sans être joués, avec `@recette-uniquement`.

**Sobriété.** Un portail réel n'est pas un bac à sable : une page à la fois, peu de rechargements, aucune
boucle de connexions (risque de verrouillage du compte).

**Rien ne fusionne sans revue.** Les agents proposent des fichiers ; la PR passe la même CI qu'un humain
(lint, types, traçabilité, collecte des tests) et une relecture. Les règles de lint (pas de `waitForTimeout`, pas de
condition dans un test, `await` obligatoire sur les promesses) attrapent les erreurs typiques du code
généré.

## 7. Le rapport Allure lisible par une IA

Allure 3 propose un mode « agent » qui transforme les résultats en fichiers Markdown et JSON pensés pour
un LLM : synthèse, liste des échecs, constats (« findings »), commandes de relance ciblée.

```bash
npx allure agent inspect ./allure-results --report off -o .allure-agent
```

L'agent `qa-test-healer` peut partir de `.allure-agent/index.md` plutôt que de la sortie console brute.
C'est plus fiable, et beaucoup plus économe en contexte sur une grande campagne.

## 8. Agent de codage Copilot (github.com)

L'agent de codage de GitHub, à qui l'on assigne un ticket, s'exécute dans un environnement préparé par
`.github/workflows/copilot-setup-steps.yml` : installation, compilation du harnais, navigateur Chromium.
Il lit `AGENTS.md` et `.github/copilot-instructions.md`, et sa PR passe la CI comme toute autre.
Pour qu'il puisse se connecter, ajouter `AC_USERNAME` et `AC_PASSWORD` d'un **compte de test** dans
l'environnement `copilot` du dépôt (Settings → Environments), jamais dans un fichier.
