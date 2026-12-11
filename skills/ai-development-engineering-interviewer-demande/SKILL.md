---
name: ai-development-engineering-interviewer-demande
description: "Clarifier une demande de développement avec l’humain et documenter le besoin avant son découpage."
metadata:
  version: "1.0.0"
  category: "loop-dev"
  language: "fr"
  tags: "cadrage"
---

# Développement · 01 Interview

## 1. Objectif

Clarifier une demande de développement avec l’humain et documenter le besoin avant son découpage.

## 2. Périmètre

### Responsabilités

Écrire le brouillon de cadrage dans l’emplacement autorisé du dépôt principal. Sur demande de l’humain, modifier temporairement les seuls fichiers de code ou de documentation visés par un essai et conserver ces changements séparément, dans un espace d’essai ou sous forme de diff réutilisable.

### Hors périmètre

Ne pas intégrer ni livrer les changements d’essai, ni préparer les cartes.

### Exploration

- Demande et décisions humaines existantes.
- Documentation produit et métier concernée.
- Parcours utilisateurs et comportements concernés.
- Sources directement nécessaires à la compréhension du besoin.
- Ne pas anticiper l’analyse technique ni le découpage.

## 3. Prérequis

Identifier le projet, le périmètre et les instructions applicables avant d’intervenir.

## 4. Entrées

La demande de développement peut être **formulée directement par l’humain dans la session** ou **provenir d’un outil tiers de gestion de projet**, par exemple sous la forme d’une carte ou d’un ticket.

S’appuyer sur la demande et sur les éléments de contexte et de documentation produit disponibles pour préparer l’échange. Si la demande provient d’un outil tiers, conserver sa référence afin de pouvoir retrouver la source.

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

- le **problème et sa motivation**, les utilisateurs et leurs usages ;
- le **périmètre et les exclusions**, le comportement attendu et les contraintes ;
- les **cas limites et critères d’acceptation**, les preuves et tests attendus ;
- la **documentation concernée**.

Poser toutes les questions utiles au résultat, même pour une demande présentée comme simple ; éviter les questions artificielles ou sans incidence. Pour chaque dimension, s’appuyer sur une réponse humaine, une décision existante ou une justification de son absence de pertinence. Garder visibles les questions non résolues.

**Essai facultatif.** Si l’humain veut tester une idée en direct, réaliser une modification ciblée et réversible. Une fois l’essai terminé, mettre de côté uniquement ses changements, sans toucher au travail préexistant. Dans la restitution puis dans le brouillon confirmé, indiquer le résultat observé, ses limites et où retrouver les changements pour pouvoir les reprendre lors de l’implémentation de la boucle, sans transfert automatique.

Après avoir exploré ces sujets, restituer les **décisions, exclusions, critères observables et points ouverts**. Demander la **confirmation explicite dans le chat**, sans formulaire interactif, et attendre la réponse avant de documenter le cadrage.

Une correction rouvre les questions concernées ; une décision nécessaire absente empêche de considérer le cadrage confirmé. Le silence ne vaut pas confirmation.

### Documentation du cadrage

Après confirmation, appliquer le skill `ai-development-engineering-documenter-demande` pour documenter le brouillon.

Le fichier fait référence pour le besoin, le contexte, les utilisateurs concernés, les critères observables, les contraintes, les exclusions, les questions ouvertes et les décisions humaines. Conserver **l’identifiant, le titre, la date, l’état du cadrage et sa confirmation humaine**.

Le chat sert à construire et préciser la demande ; son lien est facultatif.

Une carte externe de suivi est facultative. Conserver son lien ne nécessite aucune connexion ; la créer ou la modifier requiert une instruction explicite. L’absence de lien vers le chat ou de carte externe n’empêche pas le cadrage.

Prévoir une rubrique pour les tâches issues du découpage ; cette étape ajoutera les liens vers les cartes et chaque carte référencera la demande d’origine.

**Ne pas lancer le découpage.** Une décision de besoin ne vaut pas validation d’un résultat implémenté.

### Passage à l’étape suivante

Une fois le cadrage confirmé et documenté, l’étape **02 Analyse / découpage** peut être engagée avec le skill `ai-development-engineering-analyser-decouper-demande`, sur instruction explicite et sans enchaînement automatique.

## 8. Scripts et outils

## 9. Gestion des exceptions

En cas de **besoin contradictoire** ou de **décision nécessaire absente**, garder les questions ouvertes et ne pas présenter la demande comme prête.

## 10. Critères de validation

Le cadrage restitue le besoin confirmé, les décisions prises et les questions ouvertes.

## 11. Livrables

**Sortie :** demande cadrée et référencée, décisions humaines et critères observables.

**Preuve :** restitution confirmée et chemin du document.
