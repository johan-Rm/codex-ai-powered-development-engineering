---
name: ai-development-engineering-verifier-arbitrer-demande
description: "Accompagner la vérification humaine d’une demande entièrement implémentée et commitée, en écrivant les tests reportés, puis tracer les verdicts sans recréer les commits de tâches."
metadata:
  version: "1.0.0"
  category: "loop-dev"
  language: "fr"
  tags: "revue, testing"
---

# Développement · 04 Vérification / arbitrage

## 1. Objectif

Accompagner la vérification humaine d’une demande entièrement implémentée et commitée, en écrivant les tests reportés, puis tracer les verdicts sans recréer les commits de tâches.

## 2. Périmètre

### Responsabilités

Écrire ou adapter les tests reportés par l’implémentation. Après validation humaine explicite des vérifications et du contenu présenté, créer un commit local distinct pour ces tests et tracer le verdict dans la demande et les cartes concernées.

### Hors périmètre

Ne modifier ni code hors tests ni documentation du projet. Aucun push, PR ou merge.

### Exploration

- Demande, cartes et critères d’acceptation.
- Commits et différences de code associés.
- Usages concernés et risques de régression.
- Tests existants, tests reportés et preuves disponibles.
- Ne pas reproduire l’analyse initiale de la demande.

## 3. Prérequis

Identifier le projet, le périmètre et les instructions applicables avant d’intervenir.

## 4. Entrées

Travaux d’implémentation terminés, cartes et commits disponibles identifiés, tests existants, tests reportés et preuves disponibles. Pour une tâche uniquement documentaire, vérifier le périmètre et les critères sans rédiger le contenu ; sa relecture aura lieu en livraison. L’humain peut explicitement limiter la vérification à certaines cartes.

## 5. Références

- Appliquer les instructions AGENTS.md déjà chargées.
- Consulter uniquement les instructions manquantes applicables.
- Consulter uniquement les références et sections documentaires nécessaires à la vérification. Utiliser les références de `.codex/config.toml` si elles y figurent ; sinon, se limiter aux README et aux sections pertinentes de `docs/`.

## 6. Principes et contraintes

- Avant toute écriture, vérifier le worktree et la branche autorisés, puis examiner l’index et les changements présents pour préserver le travail existant.
- Réutiliser les preuves disponibles lorsqu’elles restent applicables à la version vérifiée.
- Les commits d’implémentation ne constituent pas un verdict final.
- Modifier uniquement les tests reportés et les traces de verdict autorisées.
- Attendre la validation humaine explicite avant tout commit de tests.

## 7. Workflow

Lire la demande, les cartes et les commits dans le worktree unique. Examiner pour chaque tâche son objectif, le résultat obtenu et les éventuelles dérives du code ou du périmètre. La validation humaine intervient après l’ensemble des commits présentés.

Présenter la couverture de la demande complète, les comportements observables, les critères, preuves, commandes et limites, associés aux SHA réellement implémentés. Vérifier que le contenu présenté correspond toujours à ces commits et relever tout diff supplémentaire.

Ne pas réécrire l’historique pour imposer rétroactivement un format.

Appliquer le skill [ai-development-engineering-ecrire-tests](../ai-development-engineering-ecrire-tests/SKILL.md) pour écrire ou adapter les tests nécessaires aux comportements et critères des cartes examinées. Exécuter les contrôles ciblés et présenter le diff des tests, les résultats et leurs limites avant le verdict. Identifier la version vérifiée par le SHA de base et, si les tests ne sont pas encore commités, par le diff exact présenté.

Avant le verdict, le vérificateur humain lance lui-même la suite complète prévue par le projet sur la version présentée. L’agent fournit les commandes et les prérequis, puis consigne le résultat et la version réellement testée.

Attendre un verdict libre dans le chat, sans formulaire interactif : l’humain valide, ajuste, diffère ou rejette. Une validation globale couvre seulement les cartes présentées. **Ne déduire aucun verdict du silence, des tests ou de l’invocation.**

### Après le verdict

Si le verdict valide les vérifications et le diff des tests, vérifier que ce diff est inchangé, puis appliquer le skill `ai-development-engineering-commit` pour créer un commit local des seuls tests, distinct des commits d’implémentation et de verdict. Ne pas créer de commit de tests en l’absence de changement validé.

Après verdict explicite, appliquer le skill `ai-development-engineering-tracer-verdict` pour le rattacher aux cartes et commits examinés, en reliant le commit de tests au diff validé et à la version testée.

Une correction du code hors tests retourne à l’implémentation, puis à une nouvelle vérification. Un ajustement des tests reportés reste dans cette étape et doit être présenté à nouveau avant commit. Un changement de besoin retourne à l’analyse. Conserver les commits existants ; aucun amend ni réécriture de branche partagée.

### Passage à l’étape suivante

Une fois les cartes nécessaires validées, l’étape **05 Livraison** peut être engagée avec le skill `ai-development-engineering-livrer-demande`, sur instruction explicite et sans enchaînement automatique.

## 8. Scripts et outils

## 9. Gestion des exceptions

Preuve manquante, verdict absent, contenu différent des commits présentés ou périmètre ambigu : préserver le travail et signaler les points à résoudre sans inventer de validation.

## 10. Critères de validation

Les résultats de la suite exécutée par l’humain et le verdict explicite sont distincts et associés au périmètre réellement vérifié.

## 11. Livrables

Verdict explicite de la demande, associé aux cartes et commits présentés, et SHA du commit distinct des tests validés, le cas échéant ; couverture, corrections et éventuels critères non vérifiés identifiés. Une demande acceptée reste à préparer pour livraison.
