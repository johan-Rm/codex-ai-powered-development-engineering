---
name: development
description: >
  Développer, modifier ou corriger une fonctionnalité logicielle
  en respectant l'architecture, les conventions et les exigences
  du projet. Utiliser ce skill pour toute tâche d'implémentation.
metadata:
  version: "1.0.0"
  category: '["development"|"loop-dev"|"loop-consolidation"]'
  language: "fr"
  tags: "implementation, testing"
---

# Development

<!-- Tous les chapitres H2 sont obligatoires. Laisser le chapitre vide s'il n'y a rien à mentionner. -->

<!--
Avant de rédiger ou de modifier un skill, il est impératif de connaître son
périmètre d’écriture : quels fichiers, dossiers ou autres ressources le skill
peut créer, modifier ou supprimer. Si ce périmètre est incertain, le clarifier
avant de rédiger. Si le skill est en lecture seule, l’indiquer explicitement.

Remplacer l'énumération de category par une seule des valeurs suivantes :
- loop-dev : étape propre à la boucle de développement d'une demande.
- loop-consolidation : étape propre à la boucle de consolidation.
- development : pratique de développement réutilisable hors d'une boucle ou commune aux deux.

Les tags précisent les activités couvertes, indépendamment de la catégorie.
Il n'y a pas de nombre imposé. Séparer les tags par des virgules et omettre
le champ si aucun tag n'est pertinent. Réutiliser les tags existants avant
d'en créer de nouveaux, en minuscules et avec des tirets si nécessaire.

Tags de départ : cadrage, analyse, decoupage, implementation, testing,
revue, documentation, git, worktrees, livraison, integration.
-->

## 1. Objectif

Définir la finalité du skill et les résultats attendus.

## 2. Périmètre

### Responsabilités

- Analyser les demandes de développement.
- Concevoir et implémenter les solutions.
- Garantir la conformité aux exigences du projet.

### Hors périmètre

- Modifier les conventions du projet.
- Modifier l'architecture sans autorisation.
- Traiter des problèmes sans rapport avec la demande.

## 3. Prérequis

- Disposer d'une demande suffisamment explicite.
- Identifier le projet et le périmètre d'intervention.
- Vérifier la disponibilité des outils nécessaires.
- Identifier les instructions applicables au projet.

## 4. Entrées

- Demande utilisateur.
- Spécifications fonctionnelles et techniques.
- Documentation du projet.
- Critères d'acceptation.
- Éventuelles maquettes et ressources de référence.

## 5. Références

Consulter uniquement les références nécessaires à la tâche.

| Référence | Condition de consultation |
|---|---|
| `references/architecture.md` | Intervention architecturale |
| `references/conventions.md` | Production ou modification de code |
| `references/testing.md` | Création ou modification de tests |
| `references/security.md` | Intervention sensible à la sécurité |

## 6. Principes et contraintes

- Respecter les instructions applicables.
- Préserver l'intégrité de la base de code.
- Respecter le périmètre de la demande.
- Privilégier les solutions simples et maintenables.
- Réutiliser les composants et mécanismes existants.
- Ne pas contourner les contrôles de validation.
- Ne pas introduire de dépendance sans justification.
- Ne pas modifier les fichiers étrangers à la demande.

## 7. Workflow

### Étape 1 — Analyse

- Comprendre la demande.
- Identifier les exigences et critères d'acceptation.
- Examiner l'existant.
- Identifier les impacts et les risques.

### Étape 2 — Conception

- Déterminer la stratégie d'implémentation.
- Consulter les références pertinentes.
- Identifier les fichiers concernés.
- Définir les contrôles nécessaires.

### Étape 3 — Exécution

- Implémenter la solution.
- Respecter les conventions applicables.
- Maintenir un périmètre de modification minimal.
- Mettre à jour la documentation si nécessaire.

### Étape 4 — Validation

- Exécuter les contrôles applicables.
- Examiner les modifications produites.
- Corriger les anomalies identifiées.
- Vérifier les critères d'acceptation.

### Étape 5 — Restitution

- Présenter les modifications réalisées.
- Communiquer les résultats des contrôles.
- Signaler les limitations et risques résiduels.

## 8. Scripts et outils

Utiliser les scripts disponibles lorsque leur usage est pertinent.

| Script | Responsabilité |
|---|---|
| `scripts/validate.py` | Validation des modifications |
| `scripts/check-conventions.py` | Contrôle des conventions |

Respecter les permissions et restrictions de l'environnement.

## 9. Gestion des exceptions

- Ne pas inventer les informations manquantes.
- Signaler les contradictions entre les instructions.
- Demander une clarification en cas de blocage majeur.
- Signaler les contrôles impossibles à exécuter.
- Ne jamais déclarer une validation non effectuée.

## 10. Critères de validation

La tâche est considérée comme terminée si :

- [ ] Les exigences sont satisfaites.
- [ ] Les critères d'acceptation sont respectés.
- [ ] Les conventions sont respectées.
- [ ] Les contrôles applicables sont exécutés avec succès.
- [ ] Aucune régression connue n'est introduite.
- [ ] La documentation est à jour si nécessaire.

## 11. Livrables

Produire les livrables attendus par la demande.

Utiliser les templates disponibles :

- `assets/report-template.md`
- `assets/pull-request-template.md`

La restitution doit préciser :

- Synthèse des travaux.
- Modifications réalisées.
- Résultats des validations.
- Décisions techniques.
- Limitations et risques résiduels.
