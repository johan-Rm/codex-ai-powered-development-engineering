---
name: ai-development-engineering-commit
description: Préparer et créer un commit Git autorisé en respectant la traçabilité AIDE et les conventions du projet.
metadata:
  version: "1.0.0"
  category: "development"
  language: "fr"
  tags: "git"
---

# Créer un commit AIDE

## 1. Objectif

Préparer et créer un commit Git autorisé en respectant la traçabilité AIDE et les conventions du projet.

## 2. Périmètre

### Responsabilités

Indexer le contenu autorisé et créer le commit local correspondant.

### Hors périmètre

Aucun push, amend ni réécriture sans autorisation distincte.

## 3. Prérequis

Créer un commit uniquement si l’utilisateur ou l’étape active l’autorise ; l’invocation de ce skill n’ajoute aucune autorisation Git.

## 4. Entrées

Tâche et changements autorisés, dépôt et branche, règles applicables au message.

## 5. Références

Lire d’abord les règles de rédaction et de contrôles du `AGENTS.md` applicable, puis le [workflow Git](../references/git-workflow.md).

## 6. Principes et contraintes

## 7. Workflow

Identifier les fichiers et modifications de la tâche, puis indexer uniquement le contenu autorisé. Relire le diff indexé avant de committer. Ne pas effectuer de push, amend ou réécriture d’historique sans autorisation distincte.

Déterminer le format du message, les identifiants de traçabilité et les éventuelles restrictions de scope à partir des conventions du dépôt et de ses contrôles. Rédiger un titre qui exprime le résultat concret du changement.

## 8. Scripts et outils

Utiliser Git et, lorsqu’il existe, le vérificateur de message du projet.

## 9. Gestion des exceptions

## 10. Critères de validation

Utiliser le vérificateur automatique du projet pour le message du commit. Examiner le périmètre, les changements et leurs références selon les conventions applicables ; signaler toute incohérence ou limite. Le contrôle de contribution par l’agent suit la référence commune.

## 11. Livrables

Après création, relever le SHA réel et signaler le périmètre, les contrôles et leurs limites. Un commit technique ne vaut pas validation humaine.
