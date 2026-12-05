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

## Consignes impératives

Avant toute autre lecture liée à la mission, **lire impérativement les fichiers `AGENTS.md` applicables**, globaux et du projet, et respecter leurs consignes.

Consulter également la **documentation pertinente du dossier `docs/`** du projet concerné.

Ne lancer aucun test à cette étape. Examiner l’existant sans exécuter les contrôles. Identifier les contrôles à prévoir pour les étapes suivantes.

## Entrée

Demande cadrée et décisions humaines identifiées.

## Contexte et conventions du projet

Lire les instructions du projet, la demande ou carte fournie et les README applicables. Les instructions explicites de l’utilisateur priment sur les règles locales.

Résoudre les chemins, couches, branches, commandes de tests et qualité depuis le projet ; annoncer les valeurs utilisées et les inconnues, sans imposer de valeurs personnelles. Avant une écriture, confirmer le worktree absolu, la branche autorisée et la disponibilité du worktree de la demande.

Préserver les modifications préexistantes et les `.env`. Ne pas utiliser stash, reset --hard, force-push ou suppression de worktree pour résoudre une situation. Ne pas rebaser une branche occupée.

Respecter les autorisations Git du projet : une invocation peut autoriser les commits locaux prévus par cette étape si le projet le définit explicitement. Push, PR et merge restent soumis à leurs autorisations propres. Conserver les autorisations explicites déjà données.

**Ne pas déléguer sans autorisation.** **Ne pas enchaîner automatiquement une autre étape.**

## Procédure

Analyser le besoin, les impacts et les conventions applicables avant de découper. Comparer les options utiles et faire confirmer les décisions de besoin encore ouvertes, sans redemander celles déjà explicites. La sortie couvre toutes les cartes de la demande.

Créer ou reprendre dès cette étape le worktree unique de la demande et sa branche `demands/<identifiant>-<sujet>` depuis `develop` local vérifié ; si le worktree ou la branche existe déjà, vérifier son identité et reprendre la même demande sans la recréer ni la déplacer. Vérifier leur disponibilité et préserver tout travail existant. La création du worktree et de sa branche est autorisée par cette étape. Préparer les cartes dans ce worktree, en respectant les conventions du projet.

Dans VS Code, rattacher la conversation courante au worktree identifié avant de matérialiser la demande ou de préparer les cartes. Si elle y est déjà rattachée, poursuivre. Sinon, utiliser le mécanisme de changement d’espace disponible et respecter sa confirmation et ses autorisations ; reprendre la même conversation après le changement. Vérifier alors le chemin, la branche et l’état du worktree. Ne pas créer un second worktree pour effectuer ce rattachement. Si le changement est refusé ou indisponible, arrêter et signaler le blocage.

Appliquer le skill `ai-development-engineering-materialiser-demande` pour créer le document de demande depuis le brouillon confirmé, puis `ai-development-engineering-preparer-cartes` pour préparer les cartes, leur matrice et leurs dépendances. Les couches identifient les responsabilités techniques, sans affectation à des worktrees de couche.

Réaliser le découpage en autonomie ; questionner seulement une décision de besoin manquante. Ne pas implémenter les cartes.

## Sortie et preuve

**Résultat attendu :** Cartes et matrice demande/tâches, ordre et dépendances, état réel des branches préparées. Preuve : chemins des cartes et états Git observés.

## Arrêt

**Situation bloquante :** Worktree de demande occupé, identifiant ambigu ou dépendance de réalisation sans commit : signaler les missions non prêtes sans copier le travail non commité.

## Prochaine étape

Une fois l’analyse et les cartes prêtes, l’étape **03 Implémentation** peut être engagée avec le skill `ai-development-engineering-implementer-demande`, sur instruction explicite et sans enchaînement automatique.
