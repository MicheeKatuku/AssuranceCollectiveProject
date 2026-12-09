# Datapools : les cas de test comme données

## 1. Principe

Un **scénario** décrit une intention métier (« se connecter pour accéder à son espace membre ») ; il se
décline en **cas de test**, qui en sont les variations : formulaire affiché, accès sans session, connexion
acceptée… Dans
ce framework, un scénario et ses cas forment un fichier JSON, le _datapool_. La spec Playwright, elle,
décrit une seule fois les étapes, valables pour tous les cas.

```mermaid
flowchart LR
  subgraph D["datapool/web/connexion.datapool.json"]
    SC["scenario<br/>SC-AC-CONNEXION"]
    C1["TC-AC-CNX-001"]
    C2["TC-AC-CNX-004"]
    C3["TC-AC-CNX-005"]
    C4["…"]
  end
  SP["tests/web/connexion.spec.ts<br/>étapes écrites une fois"]
  D --> SP
  SP --> T1["test TC-AC-CNX-001"] & T2["test TC-AC-CNX-004"] & T3["test TC-AC-CNX-005"] & T4["…"]
```

Chaque cas devient un **test indépendant**, avec son propre statut, ses captures et sa trace. Un cas en
échec n'interrompt jamais les suivants. Ajouter un cas, c'est ajouter un objet JSON, sans toucher au code.

## 2. Anatomie d'un datapool

<!-- prettier-ignore -->
```jsonc
{
  "scenario": {
    "id": "SC-AC-CONNEXION",                 // préfixe SC- obligatoire, unique dans le dépôt
    "title": "Connexion du membre à l'Espace Client",
    "epic": "Accès à l’Espace Client",       // ┐
    "feature": "Connexion",                  // ├ arborescence « Comportements » d'Allure
    "story": "Se connecter pour accéder à son espace membre", // ┘
    "layer": "web",                          // web | api | hybrid (ici : web)
    "owner": "equipe-qa",
    "specification": "scenarios/web/connexion.scenario.md",
    "description": "Contexte utile au lecteur du rapport…",
    "tags": ["@connexion"]                   // étiquettes héritées par tous les cas
  },
  "cases": [
    {
      "id": "TC-AC-CNX-005",                 // préfixe TC- obligatoire, unique dans le dépôt
      "title": "Le titulaire se connecte et arrive dans son espace membre",
      "severity": "blocker",                 // blocker | critical | normal | minor | trivial
      "tags": ["@smoke", "@compte-reel"],
      "issue": "JIRA-123",                   // facultatif : lien vers un ticket
      "enabled": true,                       // false → test « ignoré », visible dans le rapport
      "skipReason": "…",                     // raison affichée quand enabled = false
      "data": { "account": "titulaire" },    // un compte NOMMÉ, jamais ses identifiants
      "expected": { "outcome": "member-space", "urlContains": "/memberspace/" }
    }
  ]
}
```

La partie commune (`scenario`, `id`, `title`, `severity`, `tags`, `enabled`…) est validée par le harnais.
Les blocs `data` et `expected` sont propres à chaque scénario : leur forme est déclarée en Zod dans
`src/datapool/schemas.ts` avec `caseSchema(data, expected)`.

## 3. Jetons dynamiques

| Jeton                | Résultat                                 | Usage typique                                 |
| -------------------- | ---------------------------------------- | --------------------------------------------- |
| `${env:NOM}`         | valeur de la variable `NOM`, obligatoire | secret sans valeur par défaut                 |
| `${env:NOM:-défaut}` | valeur de `NOM`, sinon `défaut`          | mot de passe de démonstration surchargé en CI |
| `${uniq}`            | 6 chiffres aléatoires                    | SKU, e-mail, référence à créer                |
| `${uniq:N}`          | N chiffres aléatoires                    | clé d'idempotence, suffixe de nom             |

Une variable vide, ou laissée sous forme de macro non résolue (`$(NOM)` sous Azure Pipelines), est
considérée comme **absente** : la valeur par défaut s'applique. C'est ainsi que se présente un secret
non configuré en CI.

**Aucun secret ni aucune donnée personnelle ne doit apparaître dans un datapool.** Ce projet va plus loin
que le jeton `${env:…}` : un datapool nomme un **compte** (`"account": "titulaire"`), et c'est la fixture
`credentialsOf` qui lit `AC_USERNAME` / `AC_PASSWORD`. Le compte manque ? Le cas est ignoré avec la raison,
au lieu de faire échouer le chargement de tout le datapool. Le numéro de contrat suit la même règle
(`AC_CONTRACT_ID`).

## 4. Orienter les cas vers les bons blocs de test

Un même scénario mélange souvent des cas nominaux et des cas d'erreur, dont les étapes diffèrent. Plutôt
qu'un `if` dans le test (interdit par le lint, car il rend le scénario illisible et cache des chemins non
testés), on sépare les blocs et on filtre avec une **garde de type** :

```ts
const pool = loadDatapool('web/connexion.datapool.json', ConnexionCase);

// Garde de type : dans le bloc filtré, TypeScript sait que expected.returnParameter existe.
type Outcome = ConnexionCase['expected']['outcome'];
type CaseWith<O extends Outcome> = ConnexionCase & { expected: Extract<ConnexionCase['expected'], { outcome: O }> };
const outcome =
  <O extends Outcome>(wanted: O) =>
  (tc: ConnexionCase): tc is CaseWith<O> =>
    tc.expected.outcome === wanted;
const isRedirectedToLogin = outcome('redirected-to-login');

describeScenario(pool, () => {
  test.describe('Accès sans session', () => {
    forEachCase(
      pool,
      (tc) => {
        test(caseTitle(tc), caseDetails(pool.scenario, tc), async ({ connexionPage, page, steps }) => {
          await steps.when('l’utilisateur ouvre directement une page de l’espace membre, sans session', () =>
            connexionPage.open(),
          );
          // …
          await steps.and(`l’adresse conserve la page demandée (paramètre « ${tc.expected.returnParameter} »)`, () =>
            expect(new URL(page.url()).searchParams.has(tc.expected.returnParameter)).toBe(true),
          );
        });
      },
      isRedirectedToLogin,
    );
  });
  // … un bloc « Formulaire de connexion », un bloc « Connexion acceptée »…
});
```

Le harnais contrôle que **chaque cas est pris en charge exactement une fois**, tous blocs confondus. Un
nouveau type de résultat ajouté au datapool, sans bloc correspondant, fait échouer la collecte avec la
liste des cas orphelins. Il ne peut pas être ignoré par mégarde.

## 5. Les cas « à automatiser »

Un scénario peut être **spécifié avant d'être automatisable** : la rubrique n'a pas encore été explorée,
les libellés exacts sont inconnus, un compte de test manque. Ses cas utilisent alors le schéma commun
`PendingCase`, qui décrit le cas en langage métier plutôt qu'en valeurs typées :

<!-- prettier-ignore -->
```jsonc
{
  "id": "TC-AC-DOC-003",
  "title": "Un document du contrat se télécharge en PDF valide",
  "enabled": false,                          // obligatoire : PendingCase refuse true
  "skipReason": "À automatiser — à relever sur le portail : …",
  "data": { "start": "…", "actions": ["il clique sur le document de référence (brochure du régime)"] },
  "expected": {
    "observable": ["c’est un PDF valide et non vide (signature %PDF)"],
    "toConfirm": ["téléchargement ou ouverture dans le navigateur"]
  }
}
```

La spec `tests/web/a-automatiser.spec.ts` charge ces datapools : chaque cas apparaît « ignoré » dans le
rapport, avec ce qu'il reste à relever. Automatiser le scénario, c'est remplacer `PendingCase` par un schéma
typé, écrire le Page Object et la spec, puis retirer le datapool de la liste de `a-automatiser.spec.ts`.

## 6. Ajouter un cas, ajouter un scénario

**Un cas de plus dans un scénario existant** : ajouter l'objet JSON avec un nouvel ID `TC-…`, puis lancer
`npm test -- --grep TC-NOUVEAU`. Si le schéma refuse la donnée, le message nomme le fichier, l'ID et le
champ.

**Un nouveau scénario** : c'est le travail des agents IA (voir [agents-ia.md](agents-ia.md)).

```mermaid
flowchart LR
  A["qa-scenario-writer<br/>explore via MCP"] --> B["scenarios/…/x.scenario.md<br/>datapool/…/x.datapool.json"]
  B --> C["qa-script-writer"] --> D["schéma Zod · Page Object · spec"]
  D --> E["npx playwright test --grep SC-…"] --> F{"vert ?"}
  F -- non --> G["qa-test-healer"] --> E
  F -- oui --> H["revue humaine (PR)"]
```

## 7. Règles de rédaction

- **Un ID ne se réutilise jamais.** Un cas supprimé libère son numéro, mais l'historique Allure reste
  attaché à l'ancien ID. Mieux vaut désactiver (`enabled: false` + `skipReason`) que renuméroter.
- **Le titre dit ce qui est vérifié, pas comment.** « Le mot de passe saisi reste masqué » plutôt que
  « Taper un texte et lire l'attribut type ».
- **Le résultat attendu est écrit, jamais calculé par le test.** Un solde de garantie attendu se calcule
  à la main et s'inscrit dans le datapool. Un test qui recalcule avec la même formule que l'application
  reproduirait son erreur.
- **Une gravité honnête.** `blocker` : le reste de la fonctionnalité en dépend ; `critical` : parcours
  principal ; `normal` : variante courante ; `minor` : cas limite ; `trivial` : cosmétique ou démo.
- **Les étiquettes servent à la sélection.** `@smoke` (fumée), `@negative`, `@securite`, `@compte-reel`
  (exige un compte configuré), `@recette-uniquement` (ignoré d'office hors recette), `@ecriture` (modifie
  des données). Elles se combinent : `--grep "@smoke.*@securite"`.
