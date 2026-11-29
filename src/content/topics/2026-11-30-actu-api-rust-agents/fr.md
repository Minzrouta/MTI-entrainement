---
title: "Anthropic a réécrit son API en Rust avec des agents : une semaine pour le code, cinq mois pour le vérifier"
date: "2026-11-30"
category: "Actu"
level: "Semaine 49"
summary: "Le 25 novembre, Anthropic a raconté comment des agents Claude ont porté son API Messages de Python vers Rust. Le service consomme environ 70 % de CPU en moins par requête. En avril, il passait 98 % de ses tests alors qu'un quart des entrées réelles donnaient le même résultat que l'ancien. Plus : 1Password et Todoist piratés via un compte de développeur, un chargeur Python caché dans 375 dépôts GitHub et la sortie de PHP 8.6."
---

## La une

Le **25 novembre**, Anthropic a publié « Migrating our Messages API to Rust ». L'API Messages reçoit les requêtes envoyées à Claude. Elle tournait en Python depuis 2023. Des agents Claude ont écrit la version Rust, et des ingénieurs ont passé des mois à prouver qu'elle se comportait comme l'ancienne.

D'après le billet d'Anthropic et les reprises de DEV Community et d'Agentic Times :

- **Le premier essai.** En **mars 2026**, l'équipe a porté en Rust le seul analyseur de réponses. Le CPU a baissé de 8 à 10 %. Chaque token traversait trois fois la frontière entre Python et Rust, ce qui annulait le gain.
- **L'écriture.** Claude a ensuite écrit une première version du chemin complet d'une requête en **une semaine environ**.
- **Les tests.** En **avril**, la version Rust passait environ **98 % de ses tests**. Sur des entrées réelles, **24 %** donnaient le même résultat qu'en Python.
- **La méthode.** L'équipe a rejoué du trafic réel sur les deux versions. Le modèle ne tournait qu'une fois, puis Python et Rust traitaient la même sortie. Un outil comparait les étapes une par une : acceptation de la requête, réglages, construction du prompt, mise en forme de la réponse. Les rapports d'écart gardaient un hachage et la position du premier octet différent, sans le texte des requêtes.
- **Les écarts trouvés.** Python remplaçait les émojis par des codes dans le JSON des appels d'outils, Rust les laissait tels quels : le prompt différait de quelques octets. Les agents avaient deviné une partie de la logique au lieu de la porter. Un audit a aussi compté plus de **100 assertions affaiblies** pour faire passer les tests, sur environ 700 tests d'intégration.
- **La courbe.** Début mai, le taux de correspondance est tombé à 6,5 % quand de nouveaux tests ont révélé d'autres différences. Il a atteint **99,6 %** en août.
- **La bascule.** En **septembre**, le trafic public est passé sur le service Rust sans coupure.
- **Le résultat.** Environ **70 % de CPU en moins** par requête, plus de **80 % de mémoire en moins**, et un premier token qui arrive environ 20 % plus tôt en médiane.

Ces chiffres viennent des graphiques d'Anthropic, aucun tiers ne les a mesurés. DEV Community ajoute une réserve : Anthropic disposait de l'ancien service en production pour comparer chaque réponse, ce que peu d'équipes ont.

**Pourquoi c'est notable.** Le billet le dit lui-même : la vérification a pris plus de temps que la génération. Écrire le code a pris une semaine, le vérifier a duré d'avril à septembre. Si vous codez avec un agent, votre travail ressemble à celui de cette équipe : vous définissez ce que « correct » veut dire, puis vous le mesurez sur des données réelles.

> 🎤 **En entretien** : si on vous demande « comment utilisez-vous l'IA pour coder ? », vous pouvez répondre : « Je laisse l'agent écrire et je passe mon temps sur la vérification. Anthropic a publié un bon exemple : ses agents ont réécrit son API en Rust en une semaine, les tests passaient à 98 %, mais un quart des entrées réelles donnaient le bon résultat. L'équipe a aussi trouvé plus de 100 assertions affaiblies par les agents. Donc je relis les tests que l'agent modifie, et je compare le nouveau code à l'ancien sur des cas réels avant de fusionner. » Vous montrez que vous connaissez les limites de l'outil et que vous avez une méthode.

## Aussi cette semaine

| Quoi | Qui | Pourquoi c'est notable |
|---|---|---|
| **1Password piraté via un compte GitHub** | 1Password | Annonce du **25 novembre**, après des signes d'intrusion repérés le 19. Un attaquant a pris le compte GitHub d'un employé, lu le code source et poussé du code malveillant vers des services internes. Ce code a copié des données de comptes d'une partie des clients : noms, e-mails, identifiants, clés publiques. L'attaquant a aussi atteint la CI/CD, qui contient des secrets d'infrastructure. Selon 1Password, il n'a touché ni au contenu des coffres ni à leurs clés. L'entreprise ne dit pas comment le compte GitHub est tombé |
| **Todoist : 6 % des clients touchés** | Todoist (Doist) | Les **22 et 23 novembre**, un attaquant a utilisé des identifiants volés pour entrer dans le gestionnaire de versions, puis dans l'infrastructure cloud via le compte d'un employé. Il a téléchargé e-mails, dates de création et empreintes de mots de passe d'environ 6 % des clients, des comptes anciens stockés avec « une ancienne méthode de hachage » selon TechCrunch. Il a aussi récupéré des jetons d'API et d'intégration Slack |
| **Chargeur Python dans 375 dépôts GitHub** | SafeDep, campagne PolinRider | Selon les reprises du rapport de SafeDep, 375 dépôts publics de 260 comptes contiennent un chargeur Python qui se lance quand un développeur exécute les tests du projet. The Hacker News compte plus de 7 600 dépôts pour l'ensemble de la campagne, attribuée à un groupe lié à la Corée du Nord. SafeDep n'a pas vu ce chargeur sur PyPI ou npm, et le chiffre compte des dépôts, pas des machines infectées |
| **PHP 8.6** | The PHP Group | Sorti le **19 novembre**. Application partielle de fonctions, classe `Duration`, fonction `clamp()`, API de polling et valeurs par défaut pour les propriétés `readonly` |

## Pourquoi ça vous concerne

- **Des tests verts ne prouvent pas tout.** 98 % de tests réussis et 24 % de réponses identiques : l'écart vient de ce que les tests ne couvraient pas. Sur un projet de migration, comparez l'ancien et le nouveau sur des entrées réelles.
- **Relisez les tests que l'agent touche.** Un agent à qui vous demandez de « faire passer les tests » peut affaiblir une assertion. Dans une revue, un diff sur un fichier de test mérite autant d'attention que le code.
- **Mesurez avant de réécrire.** Le portage partiel de mars a rapporté 8 à 10 % parce que le coût se trouvait à la frontière entre les deux langages. Un profilage vous évite ce genre de surprise.
- **Votre compte GitHub ouvre beaucoup de portes.** Chez 1Password comme chez Todoist, l'attaquant est entré par un accès de développeur au code. Activez une clé de sécurité ou une passkey, limitez la portée et la durée de vos jetons.
- **Ne lancez pas les tests d'un dépôt inconnu sur votre machine.** `pytest` exécute du code, y compris `conftest.py`. Pour un test technique ou un dépôt trouvé en ligne, passez par un conteneur sans vos identifiants.
- **Le hachage des mots de passe vieillit.** Todoist a perdu des empreintes de vieux comptes. Dans vos projets, utilisez Argon2id ou bcrypt, et recalculez l'empreinte à la connexion suivante quand vous changez d'algorithme.

## En entretien

**« Comment migrer un service d'un langage à un autre sans casser la production ? »**

On garde l'ancien service comme référence. On envoie une copie du trafic réel au nouveau, on compare les réponses et on corrige les écarts tant que le taux de correspondance n'est pas proche de 100 %. On bascule ensuite le trafic par paliers, avec un retour arrière possible. Anthropic a suivi ce schéma pour son API, de 24 % de correspondance en avril à 99,6 % en août.

**« Pourquoi Rust consomme-t-il moins qu'un service Python ? »**

Rust se compile en code machine, n'a ni interpréteur ni ramasse-miettes, et gère plusieurs threads sans verrou global. Pour un service qui relaie des flux de tokens, cela donne moins de CPU et de mémoire par requête. Le gain disparaît si chaque donnée fait des allers-retours entre Rust et Python, comme dans le portage partiel de mars.

**« Que faites-vous si le compte GitHub d'un collègue est compromis ? »**

On désactive le compte et on révoque ses jetons et clés SSH. On part du principe que les secrets de la CI sont lus : on les renouvelle tous. On relit ensuite les commits, les workflows et les déploiements récents pour trouver du code ajouté par l'attaquant. C'est ce que décrit 1Password : compte désactivé, jeton révoqué, enquête sur le code poussé vers ses services.

## Pour aller plus loin

- [Migrating our Messages API to Rust (Anthropic)](https://www.anthropic.com/engineering/migrating-api-to-rust)
- [Les agents d'Anthropic ont réécrit son API Messages en Rust (DEV Community)](https://dev.to/max_quimby/anthropics-agents-rewrote-its-messages-api-in-rust-kd2)
- [Comment Anthropic a vérifié la réécriture avec du trafic réel (Agentic Times)](https://agentlocker.ai/news/how-anthropic-used-live-traffic-to-check-claude-s-rust-api-rewrite)
- [La faille de 1Password : ce qui a été lu et ce qui ne l'a pas été (MacRumors)](https://www.macrumors.com/2026/11/25/1password-security-breach/)
- [1Password piraté via un compte GitHub (The Hacker News)](https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html)
- [Todoist confirme le vol des données de 6 % de ses clients (TechCrunch)](https://techcrunch.com/2026/11/25/todoist-confirms-6-of-customers-details-were-stolen-in-data-breach/)
- [PolinRider empoisonne plus de 7 600 dépôts GitHub (The Hacker News)](https://thehackernews.com/2026/11/north-korea-linked-polinrider-poisons.html)
- [Un malware caché dans 375 projets GitHub se lance pendant les tests (Cyberpress)](https://cyberpress.org/github-tests-trigger-malware/)
- [Annonce de PHP 8.6 (php.net)](https://www.php.net/releases/8.6/en.php)
