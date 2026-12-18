# AUDIT
## Paul Florindo, Arthur Chabot
Les problèmes sont :

- Le manque de gitignore donc Git peut suivre des fichiers qui devraient rester en local (fichiers temporaires, configs, .env). Solution : Ajouter le gitignore.

- Le .env est exposé : versionné dans le dépôt, donc les identifiants ou clés présents dedans sont visibles par tout le monde. Solution : Nettoyer l'historique.

- Deux branches partent du même commit (1739c76) et entrent en conflit au moment de fusionner. Tant que ce n'est pas réglé, on ne sait pas quelle version garder et on risque d'écraser du travail. Solution : fusionner proprement.

- Les messages de commit ne decrivent rien (ça marche ??). Solution : Appliquer la méthodologie dorénavent.

- Avec git shortlog on s'aperçoit que Marc durand possède deux compte et commit avec les deux. Solution : Qu'il n'en utilise plus qu'un seul.

3. Si le dépot avait été public il aurait fallu le mettre en privé le temps de réglé le problème et changer les token et accés