---
name: ai-development-engineering-tracer-verdict
description: Tracer un verdict humain explicite sur les cartes et commits AIDE examinés.
metadata:
  version: "1.0.0"
  category: "development"
  language: "fr"
  tags: "revue"
---

# Tracer un verdict humain

Appliquer les consignes et conventions du projet. Ne tracer un verdict qu’après une décision humaine explicite ; le silence, les tests ou l’invocation ne constituent pas une validation. Respecter la portée réellement présentée et le verdict formulé, y compris les réserves et critères non vérifiés.

Vérifier les cartes, les SHA et les preuves examinés ainsi que la concordance du contenu présenté avec ces commits. Si la portée, le verdict ou les preuves sont ambigus ou si le contenu diffère, préserver le travail et signaler le blocage sans inventer de décision.

Avant toute écriture, vérifier le worktree, sa branche, l’index, les fichiers non suivis et la disponibilité de la mission. Associer fidèlement la décision aux cartes et commits concernés dans leurs traces et dans la demande existante, selon les conventions du projet. Préserver les changements étrangers et les documents existants.

Lorsque l’étape appelante autorise des commits documentaires et qu’ils sont nécessaires, appliquer le skill `ai-development-engineering-commit` aux seules traces concernées sur les branches de mission. Ne pas recréer les commits d’implémentation, réécrire leur historique, réaliser de développement ou engager d’action distante. Restituer les verdicts et leur portée, les références réelles et les éventuels blocages.
