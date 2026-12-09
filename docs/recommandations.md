# Recommandations : sécurité, conformité, suite du projet

Ce dépôt hérite des protections de la plateforme PracticeQA (secrets hors du code, masquage, lint strict,
moindre privilège en CI, agents à outils restreints). Ce document traite de ce qui change quand la cible
n'est plus un site d'entraînement, mais le portail réel d'un assureur et le dossier d'un membre.

## 1. Le modèle de menace change de nature

| Menace                      | Sur un site d'entraînement     | Sur ce portail                                                                   |
| --------------------------- | ------------------------------ | -------------------------------------------------------------------------------- |
| Fuite d'identifiants        | compte de démonstration public | accès au dossier d'assurance d'une personne, et peut-être à d'autres services iA |
| Données dans les rapports   | sans importance                | données de santé et bancaires : renseignements personnels au sens de la Loi 25   |
| Action involontaire du test | sans conséquence               | fausse réclamation, changement de dépôt direct, compte verrouillé                |
| Agent IA qui explore        | lit un site public             | transmet au modèle les pages connectées du membre                                |
| Campagne répétée            | consomme un quota              | ressemble à un usage anormal ; peut déclencher la protection du compte           |

## 2. Mesures en place

| Risque                              | Mesure                                                                                           | Où                                          |
| ----------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------- |
| Identifiants dans le dépôt          | comptes **nommés** dans les datapools, résolus depuis l'environnement ; aucune valeur par défaut | `src/support/accounts.ts`, `.env.example`   |
| Compte absent                       | cas ignoré avec la raison, campagne poursuivie                                                   | fixture `credentialsOf`                     |
| Action irréversible en production   | étiquette `@recette-uniquement`, imposée par une fixture automatique                             | fixture `environmentGuard`                  |
| Sessions simultanées, relances      | `AC_WORKERS=1`, `AC_RETRIES=0`, un seul job en CI ; noms propres au projet                       | `src/config/env.ts`, pipelines              |
| Données dans les preuves            | traces et vidéos désactivées, captures à l'échec en CI, identifiant absent des titres d'étapes   | `playwright.config.ts`, `connexion.page.ts` |
| Rapport publié                      | aucune publication Pages ; artefacts 7 jours                                                     | pipelines                                   |
| Campagne déclenchée sans le vouloir | aucune campagne sur push, PR ou planification : lancement manuel uniquement                      | les quatre pipelines                        |
| Cas cru couvert sans script         | `PendingCase` interdit l'activation d'un cas non automatisé                                      | `src/datapool/schemas.ts`                   |
| Agent qui voit le mot de passe      | graine connectée : la connexion se fait dans le test, hors de la conversation                    | `tests/agents/seed-connecte.spec.ts`        |

## 3. Ce qui reste à décider (hors du code)

1. **Autorisation écrite d'iA.** Automatiser un portail client relève des conditions d'utilisation de
   l'assureur ; les cas de sécurité (`TC-AC-CTR-006`, `TC-AC-SES-008`) relèvent en plus du test
   d'intrusion. Aucune campagne avant cet accord.
2. **Compte de test et environnement de recette.** Sans eux, 20 cas restent inexécutables par conception,
   et l'exploration de l'espace membre par un agent exposerait le dossier d'une vraie personne.
3. **Vérification en deux étapes.** Si le portail l'exige, il faut un compte de test qui en est exempté,
   ou un secret TOTP de test fourni par iA ; jamais un contournement.
4. **Accessibilité.** `TC-AC-TRV-003` suppose d'ajouter `@axe-core/playwright` : décision d'équipe.

## 4. Feuille de route proposée

| Priorité | Action                                                                                    | Effort | Bénéfice                               |
| -------- | ----------------------------------------------------------------------------------------- | ------ | -------------------------------------- |
| 1        | Obtenir l'accord d'iA, un compte de test, si possible un environnement de recette         | —      | condition de tout le reste             |
| 1        | Premier passage sans compte : `test:private`, puis `TC-AC-CNX-001` à `004`                | 15 min | confirme libellés et redirection       |
| 2        | Automatiser `SC-AC-TRANSVERSE` (005, 007, 008, 009) et les validations de connexion       | ½ j    | couverture sans compte ni donnée       |
| 2        | Explorer l'espace membre (graine connectée, compte de test) ; compléter les « À relever » | 1 j    | rend automatisables 6 scénarios        |
| 3        | Automatiser documents, contrats, garanties, session                                       | 3–4 j  | le cœur du parcours membre             |
| 3        | Publier `@qa/core` comme paquet versionné, partagé avec PracticeQA                        | ½ j    | une seule copie du harnais à maintenir |
| 4        | Réclamations et profil en recette                                                         | 2–3 j  | les parcours qui écrivent              |
