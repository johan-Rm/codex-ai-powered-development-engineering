---
name: ai-development-engineering-verifier-arbitrer-consolidation
description: "Vérifier avec l’humain une consolidation entièrement implémentée et commitée, en écrivant les tests reportés, puis tracer les verdicts sans recréer les commits de tâches."
metadata:
  version: "1.0.0"
  category: "loop-consolidation"
  language: "fr"
  tags: "revue, testing"
---

# Consolidation · 04 Vérification / arbitrage

## 1. Objectif

Vérifier avec l’humain une consolidation entièrement implémentée et commitée, en écrivant les tests reportés, puis tracer les verdicts sans recréer les commits de tâches.

## 2. Périmètre

### Responsabilités

Écrire ou adapter les tests reportés par l’implémentation. Après validation humaine explicite des vérifications et du contenu présenté, créer un commit local distinct pour ces tests et tracer le verdict dans la demande et les cartes concernées.

### Hors périmètre

Ne modifier ni code hors tests ni documentation du projet. Aucun push, PR ou merge.

### Exploration

- Demande, cartes et arbitrages confirmés.
- Commits, différences et verdicts intermédiaires.
- Occurrences, exceptions et écarts identifiés.
- Contrôles, tests et livrables documentaires concernés.
- Ne pas reproduire la cartographie initiale sans justification.

## 3. Prérequis

Identifier le projet, le périmètre et les instructions applicables avant d’intervenir.

## 4. Entrées

Travaux d’implémentation terminés, cartes et commits disponibles identifiés, tests existants, tests reportés et preuves disponibles. L’humain peut explicitement limiter la vérification à certaines cartes.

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

Lire la demande, les cartes et les verdicts donnés avant les commits dans le worktree unique de la demande. Vérifier que chaque tâche et chaque correctif requis ont été présentés et validés avant leur commit ; un verdict final ne remplace pas une validation intermédiaire absente.

Présenter la couverture de la demande complète, les comportements observables, les critères, preuves, commandes et limites, associés aux SHA réellement implémentés.

Confronter les résultats aux arbitrages de l’étape 02 : occurrences couvertes, exceptions, écarts détectés et cas conformes acceptés. Distinguer réussite du contrôle et adéquation de la règle ; fournir les commandes reproductibles, préconditions et preuves positives et négatives.

Pour une carte dont la documentation est un livrable, relire le contenu commité avec l’humain au regard des critères et des preuves ; si le livrable manque ou doit être corrigé, retourner à l’implémentation avant le verdict. Ne pas écrire de tests uniquement parce que la carte est documentaire.

Vérifier que le contenu présenté correspond toujours à ces commits et relever tout diff supplémentaire. Ne pas réécrire l’historique pour imposer rétroactivement un format.

Appliquer le skill [ai-development-engineering-ecrire-tests](../ai-development-engineering-ecrire-tests/SKILL.md) pour écrire ou adapter les tests reportés des cartes de refactorisation ou de correction. Pour une carte d’écriture de tests dans `codebase-integrity/`, vérifier les tests déjà commités sans les réécrire à cette étape. Exécuter les contrôles ciblés et présenter le diff des tests, les résultats et leurs limites avant le verdict. Identifier la version vérifiée par le SHA de base et, si les tests ne sont pas encore commités, par le diff exact présenté.

Avant le verdict, le vérificateur humain lance lui-même la suite complète prévue par le projet et applicable à la demande sur la version présentée. L’agent fournit les commandes et les prérequis, puis consigne le résultat et la version réellement testée.

Attendre un verdict libre dans le chat, sans formulaire interactif : l’humain valide, ajuste, diffère ou rejette. Une validation globale couvre seulement les cartes présentées. **Ne déduire aucun verdict du silence, des tests ou de l’invocation.**

### Après le verdict

Si le verdict valide les vérifications et le diff des tests, vérifier que ce diff est inchangé, puis appliquer le skill `ai-development-engineering-commit` pour créer un commit local des seuls tests, distinct des commits d’implémentation et de verdict. Ne pas créer de commit de tests en l’absence de changement validé.

Après verdict explicite, appliquer le skill `ai-development-engineering-tracer-verdict` pour le rattacher aux cartes et commits examinés, en reliant le commit de tests au diff validé et à la version testée.

Une correction du code hors tests ou d’un livrable documentaire retourne à l’implémentation, puis à une nouvelle vérification. Un ajustement des tests reportés reste dans cette étape et doit être présenté à nouveau avant commit. Un changement de besoin retourne à l’analyse. Conserver les commits existants ; aucun amend ni réécriture de branche partagée.

### Passage à l’étape suivante

Une fois les cartes nécessaires validées, l’étape **05 Livraison** peut être engagée avec le skill `ai-development-engineering-livrer-consolidation`, sur instruction explicite et sans enchaînement automatique.

## 8. Scripts et outils

## 9. Gestion des exceptions

Preuve manquante, verdict absent, contenu différent des commits présentés ou périmètre ambigu : préserver le travail et signaler les points à résoudre sans inventer de validation.

## 10. Critères de validation

Les résultats de la suite exécutée par l’humain, lorsqu’elle s’applique, et le verdict explicite sont distincts et associés au périmètre réellement vérifié.

## 11. Livrables

Verdict explicite de la demande, associé aux cartes et commits présentés, et SHA du commit distinct des tests validés, le cas échéant ; couverture, corrections et éventuels critères non vérifiés identifiés. Une demande acceptée reste à préparer pour livraison.
