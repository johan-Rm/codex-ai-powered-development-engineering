# Tests lourds dans les missions AIDE

- Les suites complètes, tests E2E et tests nécessitant des services sont lourds ; ne pas les lancer directement ou indirectement.
- Guider leur lancement manuel en précisant la commande, le répertoire, les prérequis et le résultat attendu.
- Arrêter tout test lancé par l’agent qui dépasse une minute ; il devient lourd et relève de l’humain.
- En cas de doute sur le coût d’un test, demander avant son lancement.
- Un résultat absent ou non vérifié reste inconnu ; poursuivre les travaux indépendants et signaler les blocages.

## Réutiliser les preuves en livraison

Avant de demander des tests ou leur renvoi, rechercher les preuves déjà accessibles : échange de vérification, preuve locale hors HEAD testé ou PR existante. Pour chaque contrôle requis, réutiliser un résultat humain réussi si le SHA testé, les commandes (ou le scénario manuel), la cible d’intégration et son SHA, et l’environnement pertinent correspondent à la livraison. Une même exécution peut couvrir plusieurs exigences ; ne demander que les contrôles non couverts. Conserver ces éléments avec le résultat, sans nouveau commit.

Si le HEAD a changé, refaire les contrôles requis, sauf pour une preuve déjà obtenue avant le seul commit de traçage du verdict : vérifier que le SHA testé est le parent direct du HEAD final et examiner le diff complet entre les deux. Réutiliser la preuve uniquement si le diff se limite au verdict documentaire et ne peut affecter le contrôle concerné (y compris les contrôles qui lisent cette documentation ou dépendent du HEAD), et si les autres critères restent satisfaits. Noter les deux SHA et la justification, sans prétendre que le HEAD final a été testé. Cette exception ne couvre ni une intégration de la cible ni un autre changement.

Si une information manque, demander uniquement ce qui est nécessaire pour établir la preuve ; ne faire réexécuter que les contrôles requis dont la preuve ne peut pas être établie ou n’est plus valable. Les contrôles CI/CD sur la PR et les protections du projet restent inchangés.
