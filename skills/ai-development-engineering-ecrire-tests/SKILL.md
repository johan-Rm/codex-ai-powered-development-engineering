---
name: ai-development-engineering-ecrire-tests
description: Écrire ou adapter les tests AIDE d’une carte à l’étape autorisée, à partir de ses critères et des conventions du projet.
metadata:
  language: fr
---

# AIDE · Écrire les tests

## Quand l’appliquer

- Développement : en vérification, jamais pendant l’implémentation.
- Consolidation : en vérification pour les tests associés à une refactorisation ou à une correction de code ; en implémentation si l’écriture ou la modification de tests dans `codebase-integrity/` est l’objet de la carte.

Ce skill n’autorise ni changement du code hors tests, ni rédaction de documentation du projet, ni commit. Le skill appelant fixe le périmètre et gère le verdict et le commit.

## Procédure

1. Lire la carte, ses critères et les conventions de test du périmètre. Repérer les tests, commandes et données de test existants avant d’ajouter des fichiers.
2. Relier chaque scénario à un comportement observable ou à un risque de régression. Choisir le niveau le plus ciblé qui couvre réellement ce comportement. Compléter une couverture existante plutôt que la dupliquer ; ajouter les cas limites ou d’erreur pertinents.
3. Écrire des assertions sur le résultat attendu, pas sur les détails internes. Pour une refactorisation, vérifier le comportement à préserver ; pour une correction, vérifier le cas qui échouait. Pour un contrôle de `codebase-integrity/`, couvrir les cas conformes, les écarts et les exceptions prévues par la règle.
4. Exécuter les tests ciblés avec les commandes du projet. Restituer les fichiers modifiés (y compris les nouveaux fichiers), les scénarios couverts, les commandes, les résultats et les limites au skill appelant. Si le test révèle un défaut du code hors tests, le signaler sans affaiblir l’assertion ni corriger ce code ici.
