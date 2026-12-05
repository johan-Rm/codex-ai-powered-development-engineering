---
name: ai-development-engineering-creer-pr
description: Préparer et créer une pull request autorisée à partir d’une contribution vérifiée, sans la fusionner.
metadata:
  version: "1.0.0"
  category: "development"
  language: "fr"
  tags: "git, livraison"
---

# Créer une pull request

## 1. Objectif

Préparer et créer une pull request autorisée à partir d’une contribution vérifiée, sans la fusionner.

## 2. Périmètre

### Responsabilités

Créer ou reprendre uniquement la PR autorisée et publier sans forcer sa branche si nécessaire et autorisé.

### Hors périmètre

Ne pas fusionner ni assimiler ouverture, intégration et déploiement.

## 3. Prérequis

Ne créer ou modifier une PR et ne pousser une branche que dans leur périmètre autorisé ; l’invocation de ce skill ne permet pas de fusionner.

## 4. Entrées

Contribution vérifiée, branche source et cible autorisées, preuves et contrôles disponibles.

## 5. Références

Lire d’abord les règles de rédaction et de contrôles du `AGENTS.md` applicable, puis le [workflow Git](../references/git-workflow.md).

## 6. Principes et contraintes

## 7. Workflow

Identifier le dépôt distant, la branche source, la cible d’intégration et le HEAD ; vérifier l’authentification et les conventions du projet. Examiner les commits et le diff complet de la contribution par rapport à la cible vérifiée, ainsi que les preuves et contrôles requis. Un contrôle requis avant l’ouverture de la PR, inconnu ou échoué, bloque son ouverture ; signaler son état et poursuivre les préparatifs indépendants.

Vérifier si une PR existe déjà pour la même source et la même cible ; la reprendre selon les autorisations plutôt que la dupliquer. Si un push est nécessaire et autorisé, pousser sans forcer, puis vérifier la branche distante et le HEAD publié.

Rédiger un titre et une description adaptés au résultat final et au modèle du dépôt : problème, comportement obtenu, contrôles réalisés et limites. Pour une livraison AIDE, appliquer la référence commune au titre de PR et au message de squash préparé, distinctement des commits de contribution ; utiliser les vérificateurs disponibles ou demander la vérification humaine prévue. Créer la PR sur la cible autorisée, puis vérifier son URL, sa source et sa cible. Signaler les contrôles distants en attente ou échoués sans les présenter comme réussis.

## 8. Scripts et outils

Utiliser le connecteur du dépôt ou `gh`. Avec `gh`, passer la description multiligne via `--body-file`.

## 9. Gestion des exceptions

## 10. Critères de validation

## 11. Livrables

Restituer le lien réel, les branches, le HEAD, les vérifications et les éventuels blocages. Une PR ouverte ne signifie ni fusion, ni livraison terminée, ni déploiement. En cas d’accès manquant, conserver la description prête et indiquer la cause ; ne pas inventer d’URL.

URL réelle, source, cible, HEAD et état des contrôles.
