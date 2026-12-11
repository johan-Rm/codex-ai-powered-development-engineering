---
name: ai-development-engineering-analyser-decouper-demande
description: "Analyser une demande de développement, ses impacts et dépendances, puis préparer toutes ses cartes et missions."
metadata:
  version: "1.0.0"
  category: "loop-dev"
  language: "fr"
  tags: "analyse, decoupage"
---

# Développement · 02 Analyse / découpage

## 1. Objectif

Analyser une demande de développement, ses impacts et dépendances, puis préparer toutes ses cartes et missions.

## 2. Périmètre

### Responsabilités

Écrire le brouillon de demande et ses traces dans le dépôt principal et le document, les cartes et la matrice dans le worktree autorisé de la demande. Créer ou reprendre uniquement la branche et le worktree de cette demande.

### Hors périmètre

Ne pas implémenter ni modifier la documentation de référence, les conventions ou les contrôles.

### Exploration

- Demande cadrée et décisions humaines.
- Sources concernées et dépendances nécessaires.
- Architecture et conventions applicables.
- Usages existants exposés aux régressions.
- Contrôles nécessaires aux étapes suivantes.
- Ne pas anticiper l’implémentation.

## 3. Prérequis

Identifier le projet, le périmètre et les instructions applicables avant d’intervenir.

## 4. Entrées

Demande cadrée et décisions humaines identifiées.

## 5. Références

- Appliquer les instructions AGENTS.md déjà chargées.
- Consulter uniquement les instructions manquantes applicables.
- Consulter uniquement les références et sections documentaires nécessaires à l’analyse. Utiliser les références de `.codex/config.toml` si elles y figurent ; sinon, se limiter aux README et aux sections pertinentes de `docs/`.

## 6. Principes et contraintes

- Ne lancer aucun test ni contrôle à cette étape.
- Identifier les contrôles nécessaires aux étapes suivantes.
- Résoudre les chemins, couches, branches et commandes de validation depuis le projet ; signaler les inconnues.
- Vérifier le chemin absolu et la disponibilité du worktree avant toute écriture.
- Respecter les autorisations Git du projet et de l’étape.
- Conserver les autorisations explicites déjà données.

## 7. Workflow

Analyser le besoin, les impacts et les conventions applicables avant de découper. Comparer les options utiles et faire confirmer les décisions de besoin encore ouvertes, sans redemander celles déjà explicites. La sortie couvre toutes les cartes de la demande.

Créer ou reprendre dès cette étape le worktree unique de la demande et sa branche `demands/<identifiant>-<sujet>` depuis `develop` local vérifié ; si le worktree ou la branche existe déjà, vérifier son identité et reprendre la même demande sans la recréer ni la déplacer. Vérifier leur disponibilité et préserver tout travail existant. La création du worktree et de sa branche est autorisée par cette étape. Préparer les cartes dans ce worktree, en respectant les conventions du projet.

Dans VS Code, rattacher la conversation courante au worktree identifié avant de matérialiser la demande ou de préparer les cartes. Si elle y est déjà rattachée, poursuivre. Sinon, utiliser le mécanisme de changement d’espace disponible et respecter sa confirmation et ses autorisations ; reprendre la même conversation après le changement. Vérifier alors le chemin, la branche et l’état du worktree. Ne pas créer un second worktree pour effectuer ce rattachement. Si le changement est refusé ou indisponible, arrêter et signaler le blocage.

Appliquer le skill `ai-development-engineering-materialiser-demande` pour créer le document de demande depuis le brouillon confirmé, puis `ai-development-engineering-preparer-cartes` pour préparer les cartes, leur matrice et leurs dépendances. Les couches identifient les responsabilités techniques, sans affectation à des worktrees de couche.

Réaliser le découpage en autonomie ; questionner seulement une décision de besoin manquante. Ne pas implémenter les cartes.

### Passage à l’étape suivante

Une fois l’analyse et les cartes prêtes, l’étape **03 Implémentation** peut être engagée avec le skill `ai-development-engineering-implementer-demande`, sur instruction explicite et sans enchaînement automatique.

## 8. Scripts et outils

## 9. Gestion des exceptions

Worktree de demande occupé, identifiant ambigu ou dépendance de réalisation sans commit : signaler les missions non prêtes sans copier le travail non commité.

## 10. Critères de validation

Le découpage couvre le périmètre confirmé ; chaque carte identifie ses critères et dépendances.

## 11. Livrables

Cartes et matrice demande/tâches, ordre et dépendances, état réel des branches préparées. Preuve : chemins des cartes et états Git observés.
