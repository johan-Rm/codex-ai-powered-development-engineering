---
name: ai-development-engineering-analyser-decouper-consolidation
description: "Analyser une convention dans toute la base, confirmer les décisions nécessaires et préparer toutes les cartes de consolidation."
metadata:
  version: "1.0.0"
  category: "loop-consolidation"
  language: "fr"
  tags: "analyse, decoupage"
---

# Consolidation · 02 Analyse / découpage

## Consignes impératives

Avant toute autre lecture liée à la mission, **lire impérativement les fichiers `AGENTS.md` applicables**, globaux et du projet, et respecter leurs consignes.

Consulter également la **documentation pertinente du dossier `docs/`** du projet concerné.

Ne lancer aucun test à cette étape. Examiner l’existant sans exécuter les contrôles. Identifier les contrôles à prévoir pour les étapes suivantes.

## Entrée

Proposition de convention et périmètre à analyser ; aucun livrable de développement requis.

## Contexte et conventions du projet

Lire les instructions du projet, la demande ou carte fournie et les README applicables. Résoudre les chemins, couches, branches, commandes de tests et qualité depuis le projet ; annoncer les valeurs utilisées et les inconnues, sans imposer de valeurs personnelles.

Avant une écriture, confirmer le worktree absolu, la branche autorisée et la disponibilité du worktree de la demande. Préserver les modifications préexistantes et les `.env`. Ne pas utiliser stash, reset --hard, force-push ou suppression de worktree pour résoudre une situation.

Ne pas rebaser une branche occupée. Commit, push, PR et merge nécessitent l’autorisation prévue par le projet ; une invocation d’étape ne les autorise pas implicitement. Les autorisations explicites déjà données restent valables.

**Ne pas déléguer sans autorisation.** **Ne pas enchaîner automatiquement une autre étape.**

## Procédure

Examiner toutes les zones concernées par la règle, en respectant les exclusions du projet et sans parcourir les copies de worktrees comme des occurrences supplémentaires. Relever fichiers, occurrences conformes, écarts, exceptions et limites.

Distinguer ce qui a été lu de ce qui reste non vérifié. Rechercher les contrôles existants, leur portée et leurs angles morts.

Proposer les corrections et un contrôle déterministe avec cas conformes, écarts détectables et exceptions ; distinguer règle documentée et règle déjà contrôlée. Comparer les options et leurs coûts, niveaux bloquants et impacts par couche.

Documenter l’analyse dans le brouillon `tmp/demande-<sujet>.md` du dépôt principal, sans modifier code, contrôles ou conventions. Un état Git ou un échantillon ne prouve pas une analyse globale ; expliciter toute zone inaccessible.

### Confirmer puis découper

Présenter les options, leurs coûts, corrections, exceptions et contrôles proposés (bloquants ou informatifs). Faire confirmer explicitement la règle, sa portée, les exceptions et contrôles nécessaires à l’implémentation ; consigner exactement la décision.

Une décision déjà explicite reste acquise. **Le silence ne vaut pas accord.** Sans décision suffisante, conserver la proposition en attente, sans code ni contrôle modifié.

Créer ou reprendre dès cette étape le worktree unique de la demande et sa branche `demands/<identifiant>-<sujet>` depuis `develop` local vérifié ; si le worktree ou la branche existe déjà, vérifier son identité et reprendre la même demande sans la recréer ni la déplacer. Vérifier leur disponibilité et préserver tout travail existant. La création du worktree et de sa branche est autorisée par cette étape. Préparer les cartes dans ce worktree, en respectant les conventions du projet.

Dans VS Code, rattacher la conversation courante au worktree identifié avant de matérialiser la demande ou de préparer les cartes. Si elle y est déjà rattachée, poursuivre. Sinon, utiliser le mécanisme de changement d’espace disponible et respecter sa confirmation et ses autorisations ; reprendre la même conversation après le changement. Vérifier alors le chemin, la branche et l’état du worktree. Ne pas créer un second worktree pour effectuer ce rattachement. Si le changement est refusé ou indisponible, arrêter et signaler le blocage.

Appliquer le skill `ai-development-engineering-materialiser-demande` pour créer le document de demande depuis le brouillon confirmé, puis `ai-development-engineering-preparer-cartes` pour préparer les cartes, leur matrice et leurs dépendances. Les couches identifient les responsabilités techniques, sans affectation à des worktrees de couche. Ne pas implémenter, committer, pousser ni appeler l’étape suivante.

## Sortie et preuve

**Résultat attendu :** Analyse référencée et couverture explicite, décisions initiales confirmées, toutes les cartes prêtes avec leurs critères et preuves. La vérification / arbitrage du résultat intervient à l’étape 04.

## Arrêt

**Situation bloquante :** Zone essentielle inaccessible ou périmètre inconnu : signaler la couverture incomplète avant arbitrage.

## Prochaine étape

Une fois l’analyse et les cartes prêtes, l’étape **03 Implémentation** peut être engagée avec le skill `ai-development-engineering-implementer-consolidation`, sur instruction explicite et sans enchaînement automatique.
