---
name: ai-development-engineering-livrer-demande
description: "Livrer une demande de développement avec vérification des contrôles CI/CD sur GitHub et fusion effectuée par l’humain, puis suivi local par l’agent."
metadata:
  version: "1.0.0"
  category: "loop-dev"
  language: "fr"
  tags: "livraison, testing, integration"
---

# Développement · 05 Livraison

## 1. Objectif

Livrer une demande de développement avec vérification des contrôles CI/CD sur GitHub et fusion effectuée par l’humain, puis suivi local par l’agent.

## 2. Périmètre

### Responsabilités

Mettre à jour, si nécessaire, la documentation dans le périmètre de `documenter-projet` et les seules traces autorisées. Limiter les opérations Git, la PR et le suivi aux branches et destinations autorisées.

### Hors périmètre

Ne pas modifier le produit, contourner les protections, fusionner à la place de l’humain ou fermer les espaces de travail.

## 3. Prérequis

Identifier le projet, le périmètre et les instructions applicables avant d’intervenir.

## 4. Entrées

Branche réunissant les commits attendus des tâches réalisées et leurs verdicts.

## 5. Références

Avant toute autre lecture liée à la mission, **lire impérativement les fichiers `AGENTS.md` applicables**, globaux et du projet, et respecter leurs consignes.

Consulter également la **documentation pertinente du dossier `docs/`** du projet concerné.

## 6. Principes et contraintes

Lire les instructions du projet, la demande ou carte fournie et les README applicables. Résoudre les chemins, couches, branches et exigences depuis le projet ; annoncer les valeurs utilisées et les inconnues, sans imposer de valeurs personnelles.

Avant une écriture, confirmer le worktree absolu, la branche autorisée et la disponibilité du worktree de la demande. Préserver les modifications préexistantes et les `.env`. Ne pas utiliser stash, reset --hard, force-push ou suppression de worktree pour résoudre une situation.

Ne pas rebaser une branche occupée. L’invocation autorise les commits documentaires nécessaires, la vérification distante, le push sans forcer, l’ouverture de la PR vers `develop` et le suivi local après fusion.

Préserver le worktree de la demande, les autres missions, les données et les fichiers locaux.

Respecter une demande explicitement plus limitée, les protections distantes et les contrôles. Si le projet contredit ce périmètre, tenir compte des instructions explicites déjà accordées dans la session ; sinon signaler la contradiction sans contourner les règles.

L’alignement durable d’AGENTS.md et des guides reste à traiter lorsqu’une mise à jour provisoire des seuls skills a été demandée explicitement. **Ne pas déléguer sans autorisation.** **Ne pas enchaîner automatiquement une autre étape.**

## 7. Workflow

Vérifier que tous les commits et verdicts attendus sont présents sur la branche unique de la demande ; contrôler la complétude, les SHA et le diff cumulé.

Inventorier avant livraison les worktrees, les missions, les modifications et les divergences locales. **Un arbre propre ne prouve pas la disponibilité** du worktree.

Lire les règles d’intégration et de suivi du projet et les autorisations `AGENTS.md`. Si elles imposent encore la reconstitution ou les couches permanentes, signaler leur divergence et respecter les instructions explicites de l’utilisateur.

Respecter les préconditions de suivi applicables après intégration du commit unique. Respecter les limites explicites de l’utilisateur, notamment une demande limitée à la PR.

### Documentation du projet

Appliquer le skill [documenter-projet](../ai-development-engineering-documenter-projet/SKILL.md) avant de préparer la PR, y compris pour une demande uniquement documentaire. Si une mise à jour est pertinente, faire relire le contenu par l’humain, puis committer la version approuvée avec le skill `ai-development-engineering-commit`. Sinon, ne rien modifier.

### Contrôles et PR

Fournir systématiquement à l’humain le titre exact et la description complète de la PR, conformes au [workflow Git](../references/git-workflow.md) et au modèle du dépôt. Si la PR est ouverte ou reprise, fournir le texte vérifié sur le distant et son URL. Si l’ouverture est bloquée, fournir le texte préparé, indiquer ce qui reste à vérifier et ne pas inventer d’URL. Distinguer ces éléments du message de squash.

Examiner chaque commit et le diff complet entre la cible vérifiée et le HEAD final selon la référence commune [workflow Git](../references/git-workflow.md).

Avant tout push ou ouverture de PR, actualiser par fetch la référence distante de la branche cible d’intégration et relever son SHA ainsi que le HEAD de la branche de demande. Vérifier que le SHA de la cible est un ancêtre du HEAD de la demande. Si la cible a avancé, si la comparaison ou le fetch échoue, suspendre le push et la PR et signaler le blocage. Intégrer les changements de la cible uniquement selon les autorisations et conventions du projet, sans rebase d’une branche occupée ni force-push ; résoudre les conflits sans perdre de travail. Après toute intégration, réexaminer le diff et les commits. Revérifier la cible immédiatement avant le push et l’ouverture de la PR ; si elle a encore avancé, reprendre cette vérification.

Pour les seules traces documentaires nécessaires et autorisées, appliquer le skill `ai-development-engineering-commit` avant l’ouverture de la PR.

Aucun contrôle inconnu ou échoué ne vaut réussite. Ne pas affaiblir une règle, un seuil ou une exception pour livrer ; une correction fonctionnelle retourne à la validation humaine.

Appliquer le skill `ai-development-engineering-creer-pr` pour préparer et ouvrir la PR autorisée.

### Intégration et suivi

Côté tests, vérifier uniquement que les contrôles CI/CD requis sur GitHub sont réussis pour le HEAD courant de la PR. Ne pas lancer de tests locaux ni redemander les preuves de la vérification humaine. Signaler les contrôles manquants, en attente ou en échec ; l’humain déclenche les éventuels contrôles GitHub manuels requis.

Une fois les contrôles et protections satisfaits, l’humain effectue lui-même le **Squash and merge** vers `develop` avec le message de commit préparé pour la livraison. L’agent vérifie que la PR couvre une seule demande et transmet le message final avec le lien de la PR. L’agent indique que la livraison attend la confirmation explicite de l’humain que cette PR a été fusionnée. Une instruction limitée à la PR arrête la livraison à son ouverture.

Ne pas lancer le suivi local post-fusion ni mettre à jour l’état local de livraison avant cette confirmation. Une fois la fusion confirmée par l’humain, la vérifier côté distant, puis appliquer le skill `ai-development-engineering-suivre-integration` pour le suivi local autorisé et sa traçabilité.

## 8. Scripts et outils

## 9. Gestion des exceptions

Contrôle requis absent, inconnu ou échoué, arbre incomplet ou verdict manquant : exposer ce qui empêche la livraison.

## 10. Critères de validation

La documentation modifiée a été relue par l’humain et les contrôles GitHub requis correspondent au HEAD courant. La fusion et le suivi ne sont déclarés réalisés qu’après vérification.

La livraison est achevée lorsque l’intégration et le suivi requis sont vérifiés. Une livraison limitée à la PR ou un suivi requis bloqué reste à poursuivre. La clôture des espaces est distincte et peut être différée : indiquer les espaces conservés et leurs éventuels blocages, sans considérer leur conservation comme un échec de livraison.

## 11. Livrables

Dossier de livraison contrôlé, URL réelle de PR, SHA de fusion et état de develop après suivi ; en cas de blocage, stade atteint, éléments prêts et cause précise. Ne pas annoncer une opération non exécutée.
