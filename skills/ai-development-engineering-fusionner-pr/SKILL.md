---
name: ai-development-engineering-fusionner-pr
description: Fusionner une PR AIDE autorisée après vérification des contrôles et protections.
metadata:
  version: "1.0.0"
  category: "development"
  language: "fr"
  tags: "git, livraison, integration"
---

# Fusionner une pull request

## 1. Objectif

Fusionner une PR AIDE autorisée après vérification des contrôles et protections.

## 2. Périmètre

### Responsabilités

Vérifier la PR et ses protections, transmettre les éléments de fusion et vérifier le résultat distant. Les seules écritures de suivi sont celles autorisées par l’étape appelante.

### Hors périmètre

Ne pas contourner les protections ; pour une livraison AIDE, la fusion est effectuée par l’humain.

## 3. Prérequis

Respecter les instructions du projet, les autorisations déjà données et les limites explicites de l’utilisateur. Une demande limitée à la PR ne permet pas de fusionner. Ce skill n’autorise aucune action supplémentaire. Consulter la référence commune [workflow Git](../references/git-workflow.md).

## 4. Entrées

PR identifiée, HEAD courant, verdicts et contrôles requis.

## 5. Références

## 6. Principes et contraintes

## 7. Workflow

Pour une livraison AIDE de développement ou de consolidation, transmettre à l’humain la PR et le message du commit unique prévu par la référence Git commune, avec les résultats des contrôles disponibles et les vérifications humaines restantes. L’humain effectue le Squash and merge vers `develop` après vérification des contrôles, du message et des protections. Signaler tout blocage de la méthode prévue. Préserver les branches partagées ou occupées.

Après fusion, vérifier l’état intégré de la PR, le SHA résultant et sa présence dans la cible distante. Tracer la correspondance entre commits sources, reconstitués et réécrits ; une équivalence de patch seule ne prouve pas l’intégration. Restituer l’URL réelle, le HEAD vérifié, les contrôles et le SHA intégré. Une PR fusionnée ne prouve pas un déploiement. Le suivi local relève de l’étape appelante.

## 8. Scripts et outils

## 9. Gestion des exceptions

## 10. Critères de validation

Vérifier la PR réelle, sa branche source, sa cible, son HEAD exact, les verdicts, les contrôles, revues et protections requis. Un résultat inconnu ou échoué bloque la fusion. Vérifier que la méthode autorisée est disponible ; ne pas modifier les protections ni les contourner avec un droit administrateur.

## 11. Livrables

URL, HEAD vérifié, résultats des contrôles et SHA intégré.
