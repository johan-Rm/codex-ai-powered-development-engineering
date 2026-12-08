---
name: ai-development-engineering-implementer-consolidation
description: "Réaliser toutes les cartes d’une consolidation, créer un commit local par tâche et présenter la demande complète à la vérification humaine."
metadata:
  version: "1.0.0"
  category: "loop-consolidation"
  language: "fr"
  tags: "implementation, testing"
---

# Consolidation · 03 Implémentation

## 1. Objectif

Réaliser toutes les cartes d’une consolidation, créer un commit local par tâche et présenter la demande complète à la vérification humaine.

## 2. Périmètre

### Responsabilités

Modifier uniquement les fichiers autorisés par les cartes dans le worktree de la demande : code, contrôles, traces de suivi, documentation qui constitue un livrable explicite de la carte et tests dont l’écriture dans `codebase-integrity/` est l’objet de la carte.

### Hors périmètre

Reporter à la livraison les mises à jour documentaires qui accompagnent un changement technique sans constituer un livrable explicite de la carte. Les traces de suivi et les cartes déjà préparées ne sont pas de la documentation du projet. Aucun push, PR, fusion ou contribution directe sur intégration ou production.

## 3. Prérequis

Avant toute écriture, vérifier le chemin absolu, la branche, l’index et `git status --porcelain=v1 --untracked-files=all`, ainsi que les missions actives.

**Un worktree occupé ou portant du travail étranger bloque le démarrage** ; ne pas nettoyer ou committer ce travail pour le rendre artificiellement disponible. Une reprise conserve les seuls changements identifiés de sa mission, y compris ses cartes préparées à l’analyse.

**Un arbre propre ne prouve pas la disponibilité**.

## 4. Entrées

Fournir le **numéro de demande `DEM-*`**. Vérifier que la demande existe, que son type est **consolidation** et qu’elle est analysée et découpée, avec ses décisions de règle confirmées, cartes et worktree unique de demande. Si le type ne correspond pas ou ne peut pas être établi, arrêter et signaler le problème.

Par défaut, implémenter **toutes les tâches de la demande**, avec un commit local par tâche terminée au fur et à mesure. Une instruction explicite peut limiter le périmètre à certaines cartes.

Si le worktree de la demande est occupé par une autre mission, préserver son travail et signaler le blocage.

## 5. Références

Avant toute autre lecture liée à la mission, **lire impérativement les fichiers `AGENTS.md` applicables**, globaux et du projet, et respecter leurs consignes.

Consulter également la **documentation pertinente du dossier `docs/`** du projet concerné.

Utiliser le [gabarit de README de conventions techniques](../references/template_readme_conventions.md) pour rédiger un nouveau document ou réorganiser ses rubriques. Dans un README existant, ajouter chaque nouvelle convention sous un titre H3 (`###`) dans « Conventions techniques ». Pour compléter ou corriger une règle existante, modifier son passage sans réorganiser le reste.

## 6. Principes et contraintes

Lire les instructions du projet, la demande et ses cartes. Lire les README existants de la racine jusqu’aux dossiers concernés, sans parcourir les autres dossiers ; appliquer leurs rôles, responsabilités et conventions techniques à leurs périmètres respectifs.

Les instructions explicites de l’utilisateur priment. Résoudre les chemins, couches, branches et commandes depuis le projet ; annoncer le worktree absolu de la demande.

Préserver les modifications étrangères, les données et les `.env`. Aucun stash, reset --hard, force-push ou rebase de branche occupée. **Ne pas déléguer sans autorisation.**

L’invocation autorise un commit local distinct par tâche terminée, comprenant les changements autorisés par la carte, les traces de suivi et les preuves, ainsi que les tests de `codebase-integrity/` dont l’écriture est l’objet de la carte, après validation humaine explicite du changement correspondant. Un commit technique ne vaut jamais validation humaine.

Ne pas pousser, ouvrir de PR, fusionner ni contribuer sur intégration ou production. Ne pas enchaîner automatiquement l’étape suivante.

## 7. Workflow

Lire la demande et les cartes préparées dans le worktree unique de la demande. Conserver leur traçabilité et leur type de couche.

Lire toutes les cartes confiées et déterminer l’ordre des dépendances réelles. Distinguer dépendances de réalisation et contrôles d’ensemble ; corriger les prérequis trop larges dans les cartes et la matrice.

Pour chaque tâche, examiner les fichiers modifiés, identifier les conventions applicables et les contrôles associés, puis présenter les constats et leurs limites à l’humain.

Pour chaque tâche, réaliser les changements, exécuter les contrôles réalisables, présenter le diff, le comportement, les contrôles et leurs limites, puis attendre une validation humaine explicite avant de créer le commit local. Vérifier que le contenu à committer correspond au contenu validé ; toute modification pertinente impose une nouvelle validation.

Une tâche correspond à un commit initial ; ne pas regrouper plusieurs tâches dans le même commit. Inclure la demande et les cartes préparées à l’analyse dans le premier commit de tâche, en identifiant précisément ces changements documentaires. Avant chaque commit de tâche ou correctif, suspendre l’implémentation, y compris des tâches indépendantes, jusqu’au verdict explicite de l’humain.

Entre sessions ou agents, une dépendance de réalisation bloque son consommateur tant que le commit amont identifié n’est pas disponible.

Les dépendances entre tâches sont satisfaites par les commits présents sur la branche unique de la demande. Ne pas copier de travail non commité.

Pour une carte de refactorisation ou de correction de code, ne pas écrire ni modifier les tests associés à cette étape : les reporter à l’étape 04 Vérification / arbitrage. Si l’objet de la carte est d’écrire ou de modifier des tests dans `codebase-integrity/`, appliquer le skill [ai-development-engineering-ecrire-tests](../ai-development-engineering-ecrire-tests/SKILL.md) pendant l’implémentation et inclure ces tests dans le commit initial de la carte après validation humaine. Ne pas modifier une convention, un seuil ou une exception au-delà des arbitrages confirmés à l’étape 02 pour faire passer un contrôle.

Identifier le README responsable où documenter les règles et tester les contrôles sur cas conformes, écarts et exceptions ; une décision de règle manquante retourne à l’étape 02.

Lorsqu’une carte demande un livrable documentaire, rédiger ou mettre à jour le contenu prévu, contrôler son exactitude par rapport aux sources, ses liens et sa couverture des critères, puis présenter le diff à l’humain avant le commit de la tâche. Par exemple, une carte qui demande une cartographie des tests produit la cartographie elle-même, pas seulement ses critères. Appliquer cette règle carte par carte, y compris dans une consolidation mixte. Signaler dans le `dev-book/` les mises à jour documentaires d’accompagnement à examiner en livraison.

Exécuter uniquement les contrôles ciblés utiles au changement, par exemple les tests du module modifié ou un contrôle de types. Ne pas lancer la suite complète ni répéter un contrôle réussi si rien de pertinent n’a changé. Consigner dans la carte les commandes, résultats et contrôles restant à effectuer. Pour préparer et créer chaque commit autorisé, appliquer le skill `ai-development-engineering-commit`.

Une tâche prête à vérifier reste non commitée. Présenter précisément le diff et les preuves, puis demander un verdict explicite dans le chat. Le silence et les tests ne valent pas validation. Après validation, vérifier le contenu puis créer le commit autorisé et relever son SHA réel. La validation porte sur le contenu présenté, pas sur le reste de la demande.

Ne pas ajouter un second commit uniquement pour inscrire son propre SHA dans la carte ; la trace de la demande permet cette traçabilité sans boucle documentaire.

Si l’humain demande une correction, modifier le changement et le présenter à nouveau avant tout commit. Pour une correction après un commit existant, préparer un correctif ciblé et obtenir sa validation avant un nouveau commit, sans amend ni réécriture de l’historique partagé. Un refus ou report bloque la suite.

Tracer le verdict et sa portée dans les documents de la demande ; après création du commit, relever son SHA sans créer de commit uniquement pour inscrire son propre SHA. Poursuivre ensuite les tâches de la demande. Présenter à l’humain la demande complète après implémentation, avec couverture des critères, commits, preuves et limites.

Après validation de chaque tâche, la vérification humaine finale porte sur la demande complète, sauf périmètre explicitement limité par l’humain. Une tâche réellement bloquée doit être signalée ; ne pas annoncer la demande entièrement implémentée si des travaux requis restent à faire.

### Passage à l’étape suivante

Une fois l’implémentation prête, l’étape **04 Vérification / arbitrage** permet à l’humain d’examiner la consolidation et de donner son verdict. Utiliser le skill `ai-development-engineering-verifier-arbitrer-consolidation` sur instruction explicite, sans l’enchaîner automatiquement.

## 8. Scripts et outils

## 9. Gestion des exceptions

Travail étranger, worktree occupé, dépendance intersession sans commit disponible, échec de contrôle, besoin de changement du cadre ou dépassement de périmètre : préserver le travail et signaler le blocage réel. Aucun travail sur une autre tâche avant validation du changement présenté et création de son commit.

## 10. Critères de validation

Chaque tâche réalisée respecte sa carte et ses critères. Les contrôles ciblés et les commits réels sont identifiés, sans confondre réussite technique et verdict humain.

## 11. Livrables

Un commit initial par tâche réalisée, preuves et matrice à jour. Identifier les tests reportés à la vérification et les tests de `codebase-integrity/` déjà commités au titre de leur carte. Les livrables documentaires demandés par les cartes sont inclus dans leurs commits de tâche. Restitution de la demande complète prête pour vérification humaine, avec les SHA réels et les éventuels blocages ; aucun verdict humain supposé.
