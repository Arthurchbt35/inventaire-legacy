# AUDIT
## Paul Florindo, Arthur Chabot
Les problèmes sont :

- Le manque de gitignore donc Git peut suivre des fichiers qui devraient rester en local (fichiers temporaires, configs, .env)
- Le .env est exposé : versionné dans le dépôt, donc les identifiants ou clés présents dedans sont visibles par tout le monde.
- Deux branches partent du même commit (1739c76) et entrent en conflit au moment de fusionner. Tant que ce n'est pas réglé, on ne sait pas quelle version garder et on risque d'écraser du travail.
- Les messages de commit ne decrivent rien (ça marche ??)
- Avec git shortlog on s'aperçoit que Marc durand possède deux compte et commit avec les deux.
