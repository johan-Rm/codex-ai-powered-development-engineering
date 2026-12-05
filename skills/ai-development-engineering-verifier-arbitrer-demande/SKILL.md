---
name: ai-development-engineering-verifier-arbitrer-demande
description: "Accompagner la vérification humaine d’une demande entièrement implémentée et commitée, puis tracer les verdicts sans recréer les commits de tâches."
metadata:
  version: "1.0.0"
  category: "loop-dev"
  language: "fr"
  tags: "revue, testing"
---

# Développement · 04 Vérification / arbitrage

## 1. Objectif

Accompagner la vérification humaine d’une demande entièrement implémentée et commitée, puis tracer les verdicts sans recréer les commits de tâches.

## 2. Périmètre

### Responsabilités

Après verdict explicite, écrire et committer uniquement les traces de verdict autorisées dans la demande et les cartes concernées.

### Hors périmètre

Ne modifier ni code, ni tests, ni documentation de référence. Aucun push, PR ou merge.

## 3. Prérequis

Identifier le projet, le périmètre et les instructions applicables avant d’intervenir.

## 4. Entrées

Travaux d’implémentation terminés, cartes et commits disponibles identifiés, tests et preuves. Pour une tâche uniquement documentaire, vérifier le périmètre et les critères sans rédiger le contenu ; sa relecture aura lieu en livraison. L’humain peut explicitement limiter la vérification à certaines cartes.

## 5. Références

Avant toute autre lecture liée à la mission, **lire impérativement les fichiers `AGENTS.md` applicables**, globaux et du projet, et respecter leurs consignes.

Consulter également la **documentation pertinente du dossier `docs/`** du projet concerné.

## 6. Principes et contraintes

Lire les instructions du projet, la demande et ses cartes. Les instructions explicites de l’utilisateur priment. Vérifier worktrees, branches, index et changements présents avant toute écriture ; préserver travail étranger, `.env` et données.

Aucun stash, reset --hard, force-push ou rebase de branche occupée. Ne pas déléguer ni enchaîner automatiquement une autre étape.

Les commits de tâches sont déjà créés à l’implémentation ; ils ne constituent pas un verdict humain. L’invocation autorise les seules traces documentaires nécessaires après verdict explicite. Aucun nouveau développement, push, PR ou merge ici.

## 7. Workflow

Lire la demande, les cartes et les commits dans le worktree unique. Examiner pour chaque tâche son objectif, le résultat obtenu et les éventuelles dérives du code ou du périmètre. La validation humaine intervient après l’ensemble des commits présentés.

Présenter la couverture de la demande complète, les comportements observables, les critères, preuves, commandes et limites, associés aux SHA réellement implémentés. Vérifier que le contenu présenté correspond toujours à ces commits et relever tout diff supplémentaire.

Ne pas réécrire l’historique pour imposer rétroactivement un format.

Avant le verdict, le vérificateur humain lance lui-même la suite complète prévue par le projet sur la version présentée. L’agent fournit les commandes et les prérequis, puis consigne le résultat et le SHA réellement testé.

Attendre un verdict libre dans le chat, sans formulaire interactif : l’humain valide, ajuste, diffère ou rejette. Une validation globale couvre seulement les cartes présentées. **Ne déduire aucun verdict du silence, des tests ou de l’invocation.**

### Après le verdict

Après verdict explicite, appliquer le skill `ai-development-engineering-tracer-verdict` pour le rattacher aux cartes et commits examinés et créer les seules traces documentaires autorisées.

Une correction retourne à l’implémentation, puis à une nouvelle vérification ; un changement de besoin retourne à l’analyse. Ne pas coder durant la vérification. Conserver les commits existants ; aucun amend ni réécriture de branche partagée.

### Passage à l’étape suivante

Une fois les cartes nécessaires validées, l’étape **05 Livraison** peut être engagée avec le skill `ai-development-engineering-livrer-demande`, sur instruction explicite et sans enchaînement automatique.

## 8. Scripts et outils

## 9. Gestion des exceptions

Preuve manquante, verdict absent, contenu différent des commits présentés ou périmètre ambigu : préserver le travail et signaler les points à résoudre sans inventer de validation.

## 10. Critères de validation

Les résultats de la suite exécutée par l’humain et le verdict explicite sont distincts et associés au périmètre réellement vérifié.

## 11. Livrables

Verdict explicite de la demande, associé aux cartes et commits présentés ; couverture, corrections et éventuels critères non vérifiés identifiés. Une demande acceptée reste à préparer pour livraison.
