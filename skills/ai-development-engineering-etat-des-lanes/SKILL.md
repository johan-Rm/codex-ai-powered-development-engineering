---
name: ai-development-engineering-etat-des-lanes
description: "Lire l’état des branches et worktrees AIDE sans choisir ni démarrer de tâche."
metadata:
  version: "1.0.0"
  category: "development"
  language: "fr"
  tags: "git, worktrees"
---

# ai-development-engineering-etat-des-lanes

## 1. Objectif

Lire l’état des branches et worktrees AIDE sans choisir ni démarrer de tâche.

## 2. Périmètre

### Responsabilités

Inventorier les branches, worktrees et missions en lecture seule.

### Hors périmètre

Aucune écriture, aucun fetch implicite, changement de branche ou choix d’une tâche.

## 3. Prérequis

## 4. Entrées

dépôt et demandes ou périmètres à examiner, ou tous les worktrees enregistrés.

## 5. Références

Lire les instructions applicables dans les fichiers `AGENTS.md`.

## 6. Principes et contraintes

Lire les instructions du projet, la demande ou carte fournie et les README applicables.
Résoudre les chemins, demandes et branches depuis le projet ; annoncer les valeurs utilisées et les inconnues.
Préserver les modifications préexistantes et les `.env`. Ne pas utiliser stash, reset --hard,
force-push ou suppression de worktree pour résoudre une situation. Ne pas rebaser une branche occupée.
Commit, push, PR et merge nécessitent l’autorisation prévue par le projet ; une invocation d’étape
ne les autorise pas implicitement. Les autorisations explicites déjà données restent valables.
Ne pas déléguer sans autorisation. Ne pas enchaîner automatiquement une autre étape.

## 7. Workflow

Découvrir les conventions et git worktree list. Pour chaque worktree, relever branche, chemin absolu,
HEAD, modifications suivies et non suivies, écarts avec l’intégration locale et upstream connu.
Examiner les demandes, missions et cartes pertinentes pour distinguer disponibilité et propreté Git.
Ne pas déduire qu’une tâche est libre d’un identifiant de session absent ou d’un arbre propre.
Distinguer en cours, changements à livrer, repos confirmé et disponibilité inconnue.

## 8. Scripts et outils

Utiliser `git worktree list` et les commandes Git locales en lecture seule.

## 9. Gestion des exceptions

inventaire terminé ; signaler les chemins inaccessibles plutôt que les considérer libres.

## 10. Critères de validation

Distinguer les faits Git de la disponibilité des missions ; ne pas assimiler une référence locale à l’état distant.

## 11. Livrables

tableau daté des faits Git, missions et incertitudes ; les références locales
ne garantissent pas l’état distant. Aucun fetch implicite, switch, écriture ou sélection de travail.
