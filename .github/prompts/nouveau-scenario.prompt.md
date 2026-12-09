---
agent: qa-scenario-writer
description: Explorer une page ou un endpoint et rédiger sa spécification Gherkin + son datapool.
---

Rédige la spécification et le datapool de la fonctionnalité suivante :

- Page ou endpoint : ${input:cible:Documents et formulaires (espace membre)}
- Couche : ${input:couche:web}
- Objectif métier / risques à couvrir : ${input:objectif:parcours nominal, variantes, erreurs de saisie}

Respecte le format des fichiers existants (`scenarios/web/connexion.scenario.md`, `datapool/web/connexion.datapool.json`).
Termine par un tableau récapitulatif des cas et la liste des points « À CONFIRMER ».
