---
name: ai-development-engineering-documenter-demande
description: Documenter un cadrage AIDE confirmé en préservant l’identité et les décisions de la demande.
metadata:
  version: "1.0.0"
  category: "development"
  language: "fr"
  tags: "cadrage, documentation"
---

# Documenter une demande cadrée

## 1. Objectif

Documenter un cadrage AIDE confirmé en préservant l’identité et les décisions de la demande.

## 2. Périmètre

### Responsabilités

Écrire le brouillon dans `tmp/demande-<sujet>.md` du dépôt principal et, si nécessaire, ajouter son exclusion à `.git/info/exclude`.

### Hors périmètre

Ne modifier ni fichiers suivis de develop, ni conventions ou contrôles. Ne créer ni carte ni branche sans instruction explicite.

## 3. Prérequis

Après confirmation humaine, appliquer les conventions de typage, routage et reprise du projet, notamment `dev-book/README.md#types-de-demandes` lorsqu’il existe. Lire les instructions et README applicables, identifier l’emplacement autorisé et préserver les documents existants. Rechercher une demande ou un brouillon existant avant d’en créer un autre ; conserver son identité et les décisions déjà prises.

## 4. Entrées

Cadrage confirmé, source de la demande et contexte réel de la session.

## 5. Références

## 6. Principes et contraintes

## 7. Workflow

Dans AIDE, utiliser `tmp/demande-<sujet>.md` à la racine du dépôt principal, hors worktrees de couche. Vérifier que `tmp/` est ignoré ; si nécessaire, ajouter `/tmp/` dans `.git/info/exclude`, sans modifier les fichiers suivis de develop. Pour une nouvelle demande, examiner les identifiants DEM des références Git locales, des brouillons et des worktrees concernés, sans fetch ; attribuer et réserver le numéro suivant le plus grand observé, sur au moins trois chiffres. Résoudre les collisions avant écriture. La demande définitive est matérialisée à l’analyse dans le worktree dédié, à partir du brouillon confirmé.

Documenter le constat ou besoin, le contexte, le résultat attendu, les contraintes, les critères et les questions ouvertes selon l’étape appelante. Renseigner l’identifiant réel de la session de création depuis le contexte ou une source locale fiable ; en cas d’absence ou de contradiction, signaler le blocage sans l’inventer. Une reprise conserve la session d’origine et ajoute la session intervenante.

## 8. Scripts et outils

## 9. Gestion des exceptions

## 10. Critères de validation

## 11. Livrables

Ne pas créer de cartes, de branches ou modifier les conventions et contrôles pendant l’interview, sauf instruction explicite. Restituer le chemin du document et les limites restantes.

Brouillon confirmé, identité préservée et limites signalées.
