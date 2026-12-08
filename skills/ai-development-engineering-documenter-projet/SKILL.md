---
name: ai-development-engineering-documenter-projet
description: Concevoir, corriger ou réorganiser la documentation de référence d’un projet pour qu’elle soit exacte, facile à trouver et utile au lecteur.
metadata:
  version: "1.0.0"
  category: "development"
  language: "fr"
  tags: "documentation"
---

# Documenter le projet

## 1. Objectif

Aider le lecteur à comprendre, utiliser ou maintenir le projet sans connaître les échanges à l’origine du changement.

## 2. Périmètre

### Responsabilités

Créer, modifier, déplacer ou retirer des pages uniquement dans `docs/`, à l’exclusion du dossier des conventions techniques et de tout son contenu.

### Hors périmètre

Ne rien écrire hors de ce périmètre, y compris pour corriger un lien. La documentation des conventions techniques peut être consultée et citée, mais pas modifiée. Le suivi des demandes et la livraison relèvent des skills appelants.

## 3. Prérequis

Identifier le projet, son dossier `docs/` et le dossier des conventions techniques à exclure.

## 4. Entrées

- Besoin documentaire ou changement confirmé.
- Pages existantes, sources vérifiables et conventions applicables.

## 5. Références

| Référence | Condition de consultation |
|---|---|
| [Conventions documentaires](../references/documentation.md) | Choisir l’emplacement, organiser la navigation et vérifier les liens. |
| [Gabarit de page documentaire](../references/template_page_documentation.md) | Consulter avant de créer ou de réviser un guide, une explication ou une page de référence. Ne pas appliquer aux sommaires ni aux documents de conventions techniques. |

## 6. Principes et contraintes

- Expliquer le fonctionnement en vigueur, pas l’historique de la tâche.
- Une information a une page de référence ; les autres pages y renvoient plutôt que de la recopier.

## 7. Workflow

1. **Identifier le besoin du lecteur.** Déterminer ce qu’il doit comprendre, décider ou faire. Si rien ne manque, n’est inexact ou n’est obsolète, ne rien modifier.
2. **Choisir la destination.** Corriger la page de référence si elle existe. Créer une page seulement si aucune page existante ne répond au besoin ; l’insérer dans la navigation.
3. **Rédiger avec le gabarit.** Pour une nouvelle page documentaire, partir du gabarit et adapter ses sections au sujet et aux conventions applicables. Pour une page existante, s’appuyer sur le gabarit sans restructurer les parties non concernées. Ne pas recopier les commentaires d’aide dans la page finale.
4. **Relire comme le lecteur.** Confronter les affirmations aux sources et vérifier la structure, la navigation et les liens concernés.

## 8. Scripts et outils

## 9. Gestion des exceptions

Ne pas présenter une information incertaine comme acquise. Signaler les faits non vérifiés, les décisions manquantes et les corrections nécessaires hors périmètre.

## 10. Critères de validation

- Le contenu correspond aux sources vérifiées.
- Le lecteur trouve l’information et la comprend sans connaître le contexte de la demande.
- Les prérequis, résultats attendus et limites utiles sont précisés.
- Les pages touchées respectent la structure du projet et leurs renvois restent valides.

## 11. Livrables

Pages mises à jour ou constat motivé qu’aucune modification n’est utile. Indiquer les vérifications effectuées et leurs limites.
