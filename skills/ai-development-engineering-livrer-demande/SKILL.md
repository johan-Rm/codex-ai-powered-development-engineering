---
name: ai-development-engineering-livrer-demande
description: "Livrer une demande de développement avec contrôles CI/CD et fusion effectués par l’humain, puis suivi local par l’agent."
---

# Développement · 05 Livraison

## Consignes impératives

Avant toute autre lecture liée à la mission, **lire impérativement les fichiers `AGENTS.md` applicables**, globaux et du projet, et respecter leurs consignes.

Consulter également la **documentation pertinente du dossier `docs/`** du projet concerné.

Appliquer les [règles AIDE relatives aux tests lourds](../references/tests-lourds.md).

## Entrée

Branche réunissant tous les commits de tâches validées et documentation à jour.

## Contexte et conventions du projet

Lire les instructions du projet, la demande ou carte fournie et les README applicables. Résoudre les chemins, couches, branches, commandes de tests et qualité depuis le projet ; annoncer les valeurs utilisées et les inconnues, sans imposer de valeurs personnelles.

Avant une écriture, confirmer le worktree absolu, la branche autorisée et la disponibilité du worktree de la demande. Préserver les modifications préexistantes et les `.env`. Ne pas utiliser stash, reset --hard, force-push ou suppression de worktree pour résoudre une situation.

Ne pas rebaser une branche occupée. L’invocation autorise les commits documentaires nécessaires, la vérification distante, le push sans forcer, l’ouverture de la PR vers `develop` et le suivi local après fusion.

Préserver le worktree de la demande, les autres missions, les données et les fichiers locaux.

Respecter une demande explicitement plus limitée, les protections distantes et les contrôles. Si le projet contredit ce périmètre, tenir compte des instructions explicites déjà accordées dans la session ; sinon signaler la contradiction sans contourner les règles.

L’alignement durable d’AGENTS.md et des guides reste à traiter lorsqu’une mise à jour provisoire des seuls skills a été demandée explicitement. **Ne pas déléguer sans autorisation.** **Ne pas enchaîner automatiquement une autre étape.**

## Procédure

Vérifier que tous les commits et verdicts attendus sont présents sur la branche unique de la demande ; contrôler la complétude, les SHA et le diff cumulé.

Inventorier avant livraison les worktrees, les missions, les modifications et les divergences locales. **Un arbre propre ne prouve pas la disponibilité** du worktree.

Lire les règles d’intégration et de suivi du projet et les autorisations `AGENTS.md`. Si elles imposent encore la reconstitution ou les couches permanentes, signaler leur divergence et respecter les instructions explicites de l’utilisateur.

Respecter les préconditions de suivi applicables après intégration du commit unique. Respecter les limites explicites de l’utilisateur, notamment une demande limitée à la PR.

### Contrôles et PR

Examiner chaque commit et le diff complet entre la cible vérifiée et le HEAD final selon la référence commune [workflow Git](../references/git-workflow.md).

Avant les contrôles finaux et avant tout push ou ouverture de PR, actualiser par fetch la référence distante de la branche cible d’intégration et relever son SHA ainsi que le HEAD de la branche de demande. Vérifier que le SHA de la cible est un ancêtre du HEAD de la demande. Si la cible a avancé, si la comparaison ou le fetch échoue, suspendre le push et la PR et signaler le blocage. Intégrer les changements de la cible uniquement selon les autorisations et conventions du projet, sans rebase d’une branche occupée ni force-push ; résoudre les conflits sans perdre de travail. Après toute intégration, réexaminer le diff et les commits, puis refaire les contrôles requis sur le nouveau HEAD. Revérifier la cible immédiatement avant le push et l’ouverture de la PR ; si elle a encore avancé, reprendre cette vérification.

Pour les seules traces documentaires nécessaires et autorisées, appliquer le skill `ai-development-engineering-commit` avant les tests sur le HEAD final.

Lire `TEST.md` à la racine du worktree de la demande. Indiquer à l’humain le chemin absolu, le SHA final, les commandes, prérequis et résultats attendus ; lui demander d’exécuter la suite complète et consigner son résultat et ce SHA dans une preuve locale hors HEAD testé ou dans la PR. Si `TEST.md` manque ou le résultat est absent ou échoué, bloquer la livraison. Si un nouveau commit est nécessaire après les tests, refaire les contrôles requis sur le nouveau HEAD ; ne pas modifier le HEAD testé pour consigner leur résultat.

L’humain exécute les tests CI/CD préalables à l’ouverture de la PR sur le HEAD final à livrer. L’agent indique les commandes, le répertoire, les prérequis et les résultats attendus, puis vérifie les résultats transmis. Une preuve existante reste valable pour le même HEAD, les mêmes commandes et le même environnement.

Aucun contrôle inconnu ou échoué ne vaut réussite. Ne pas affaiblir une règle, un seuil ou une exception pour livrer ; une correction fonctionnelle retourne à la validation humaine.

Les nouveaux contrôles de consolidation disposent d’une commande stable et de cas conformes, écarts et exceptions testés.

Une fois les contrôles requis réussis sur le HEAD final, appliquer le skill `ai-development-engineering-creer-pr` pour préparer et ouvrir la PR autorisée.

### Intégration et suivi

L’humain vérifie les résultats des contrôles CI/CD de la PR et déclenche les éventuels contrôles manuels requis. Une fois les contrôles et protections satisfaits, il effectue lui-même le **Squash and merge** vers `develop` avec le message de commit préparé pour la livraison. L’agent vérifie que la PR couvre une seule demande et transmet le message final avec le lien de la PR. L’agent attend la fusion humaine avant de reprendre le suivi. Une instruction limitée à la PR arrête la livraison à son ouverture.

Après intégration distante vérifiée, appliquer le skill `ai-development-engineering-suivre-integration` pour le suivi local autorisé et la traçabilité de la livraison.

## Sortie et preuve

**Résultat attendu :** Dossier de livraison contrôlé, URL réelle de PR, SHA de fusion et état de develop après suivi ; en cas de blocage, stade atteint, éléments prêts et cause précise. Ne pas annoncer une opération non exécutée.

## Arrêt

**Situation bloquante :** Contrôle requis absent, inconnu ou échoué, arbre incomplet ou verdict manquant : exposer ce qui empêche la livraison.

## Fin de la boucle

La livraison est achevée lorsque l’intégration et le suivi requis sont vérifiés. Une livraison limitée à la PR ou un suivi requis bloqué reste à poursuivre. La clôture des espaces est distincte et peut être différée : indiquer les espaces conservés et leurs éventuels blocages, sans considérer leur conservation comme un échec de livraison.
