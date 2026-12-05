---
name: ai-development-engineering-integrer-dependances
description: Vérifier les commits nécessaires à une dépendance AIDE sur la branche de demande.
metadata:
  version: "1.0.0"
  category: "development"
  language: "fr"
  tags: "git, integration"
---

# Intégrer les commits d’une dépendance

## 1. Objectif

Vérifier les commits nécessaires à une dépendance AIDE sur la branche de demande.

## 2. Périmètre

### Responsabilités

Lire l’état du worktree et des commits ; n’intégrer une dépendance que sur la branche de la demande et avec une autorisation applicable.

### Hors périmètre

Pas de cherry-pick par défaut, de copie de travail non commité ni de réécriture partagée.

## 3. Prérequis

Vérifier le chemin absolu du worktree de la demande, sa branche, son index, `git status --porcelain=v1 --untracked-files=all` et les missions actives. Un worktree occupé par une autre mission ou portant du travail étranger reste intact ; signaler le blocage. Un arbre propre seul ne prouve pas sa disponibilité. Une reprise conserve les seuls changements identifiés de la demande.

## 4. Entrées

Respecter les instructions et autorisations du projet et de l’étape appelante ; ce skill n’autorise pas d’opération Git supplémentaire. Identifier la carte consommatrice, les commits nécessaires et leur provenance. Vérifier leur contenu, leur ordre et leur présence sur la branche de la demande.

## 5. Références

## 6. Principes et contraintes

## 7. Workflow

Dans le workflow à worktree unique, poursuivre lorsque les commits requis sont présents ; sinon signaler la dépendance manquante. Ne pas effectuer de cherry-pick ou d’autre intégration par défaut. Pour une demande ancienne ou une dépendance externe, toute opération Git exige une autorisation applicable et la vérification de sa provenance et de son périmètre. Ne pas copier des changements non commités, déplacer une mission ou réécrire une branche partagée. Préserver les données, `.env` et worktrees ; aucun stash, reset destructif ou force-push.

## 8. Scripts et outils

## 9. Gestion des exceptions

## 10. Critères de validation

## 11. Livrables

Consigner les commits vérifiés et les limites ; en cas d’intégration autorisée, relever les SHA sources et obtenus ainsi que les conflits. Un conflit qui modifierait un résultat déjà validé nécessite une décision humaine ; ne pas inventer de validation. Restituer la branche et les SHA réels.
