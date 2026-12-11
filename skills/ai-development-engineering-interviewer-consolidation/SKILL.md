---
name: ai-development-engineering-interviewer-consolidation
description: "Clarifier un constat de consolidation et documenter une proposition de convention technique à examiner."
metadata:
  version: "1.0.0"
  category: "loop-consolidation"
  language: "fr"
  tags: "cadrage"
---

# Consolidation · 01 Interview

## 1. Objectif

Clarifier un constat de consolidation et documenter une proposition de convention technique à examiner.

## 2. Périmètre

### Responsabilités

Écrire le brouillon de cadrage dans l’emplacement autorisé du dépôt principal. Sur demande de l’humain, modifier temporairement les seuls fichiers de code ou de documentation visés par un essai et conserver ces changements séparément, dans un espace d’essai ou sous forme de diff réutilisable.

### Hors périmètre

Ne pas intégrer ni livrer les changements d’essai, ni préparer les cartes.

### Exploration

- Constat et décisions humaines existantes.
- Conventions techniques concernées.
- Exemples représentatifs du constat.
- Contrôles existants directement associés.
- Ne pas réaliser de cartographie exhaustive des écarts.

## 3. Prérequis

Identifier le projet, le périmètre et les instructions applicables avant d’intervenir.

## 4. Entrées

Le constat de consolidation peut être **formulé directement par l’humain dans la session** ou **provenir d’un outil tiers de gestion de projet**, par exemple sous la forme d’une carte ou d’un ticket. Il peut également résulter d’une revue ou d’une observation ; aucune demande de développement préalable n’est nécessaire.

S’appuyer sur le constat et sur les éléments de contexte et de documentation disponibles pour préparer l’échange. Si le constat provient d’un outil tiers, conserver sa référence afin de pouvoir retrouver la source.

## 5. Références

- Appliquer les instructions AGENTS.md déjà chargées.
- Consulter uniquement les instructions manquantes applicables.
- Consulter uniquement les références et sections documentaires nécessaires au cadrage. Utiliser les références de `.codex/config.toml` si elles y figurent ; sinon, se limiter aux README et aux sections pertinentes de `docs/`.

## 6. Principes et contraintes

Sans essai demandé, examiner l’existant sans exécuter de tests. Pour un essai, n’exécuter que les vérifications utiles pour observer son résultat ; elles ne valent pas validation de l’implémentation.

S’appuyer sur les informations disponibles pour préparer l’interview. Signaler les **éléments manquants ou incertains** et les clarifier avec l’humain lorsqu’ils sont nécessaires.

Respecter le périmètre demandé et préserver les éléments existants. **Ne pas déléguer ni passer à une autre étape** sans instruction explicite.

## 7. Workflow

Rechercher une demande ou un brouillon existant et lire les décisions déjà prises. Distinguer **faits, hypothèses, propositions et questions ouvertes**. Ne pas redemander une décision déjà prise ni présenter une proposition comme approuvée.

Conduire l’échange avec `request_user_input_async`, ou `request_user_input` si le mode actif l’autorise. Sans outil interactif disponible, poursuivre directement dans le chat.

Poser **une question à la fois**, avec des choix concrets et une réponse libre lorsque cela aide ; attendre la réponse avant la suivante. Une option présélectionnée ou le temps écoulé ne constituent pas une réponse.

Examiner :

- les **règles existantes**, leurs conséquences et le domaine concerné ;
- la distinction entre **correction ponctuelle et convention** à examiner globalement ;
- la **règle envisagée**, son périmètre, ses critères de conformité et ses exceptions supposées, sans les présenter comme approuvés.

**Essai facultatif.** Si l’humain veut tester une idée en direct, réaliser une modification ciblée et réversible. Une fois l’essai terminé, mettre de côté uniquement ses changements, sans toucher au travail préexistant. Dans la restitution puis dans le brouillon confirmé, indiquer le résultat observé, ses limites et où retrouver les changements pour pouvoir les reprendre lors de l’implémentation de la boucle, sans transfert automatique.

Après avoir exploré ces sujets, restituer les **décisions, exclusions, critères observables et points ouverts**. Demander la **confirmation explicite dans le chat**, sans formulaire interactif, et attendre la réponse avant de documenter le cadrage.

Une correction rouvre les questions concernées ; une décision nécessaire absente empêche de considérer le cadrage confirmé. Le silence ne vaut pas confirmation.

### Documentation du cadrage

Après confirmation, appliquer le skill `ai-development-engineering-documenter-demande` pour documenter le brouillon, avec le constat, les exemples disponibles et les questions pour l’analyse.

**Ne pas adopter de nouvelle convention ni modifier durablement ses contrôles à cette étape.** Ne pas lancer le découpage : il relève de l’étape 02 Analyse / découpage.

### Passage à l’étape suivante

Une fois le cadrage confirmé et documenté, l’étape **02 Analyse / découpage** peut être engagée avec le skill `ai-development-engineering-analyser-decouper-consolidation`, sur instruction explicite et sans enchaînement automatique.

## 8. Scripts et outils

## 9. Gestion des exceptions

En cas de **constat invérifiable** ou d’**intention ambiguë**, préciser les informations manquantes sans inventer de règle.

## 10. Critères de validation

Le cadrage restitue le besoin confirmé, les décisions prises et les questions ouvertes.

## 11. Livrables

**Sortie :** proposition documentée, exemples du constat et critères de conformité à analyser ; aucune règle adoptée implicitement.

**Preuve :** restitution confirmée et chemin du document.
