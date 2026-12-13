---
title: "Un --host de trop : la faille du serveur de dev Vite est exploitée"
date: "2026-12-14"
category: "Actu"
level: "Semaine 51"
summary: "Le 11 décembre, la CISA a ajouté à son catalogue des failles exploitées une faille du serveur de développement de Vite. Une seule requête HTTP suffit à exécuter du code sur la machine, à condition que le serveur soit joignable depuis le réseau. Le correctif existe depuis le 10 novembre. Plus : NemesIIS, une faille ASP.NET exploitée dans les heures qui ont suivi le correctif, GPT-6.3 Astra et une enquête britannique sur Meta qui bloque les agents IA concurrents sur WhatsApp."
---

## La une

Le **11 décembre**, la CISA, l'agence américaine de cybersécurité, a ajouté **CVE-2026-140097** à son catalogue des failles exploitées (KEV). La faille touche le **serveur de développement de Vite**, celui que lance `npm run dev` dans la plupart des projets React, Vue ou Svelte récents.

D'après l'avis de sécurité de Vite (GHSA-p4f5-76q4-ffq7) et les analyses publiées cette semaine :

- **Le bug.** Le serveur de dev génère des modules virtuels (`__vite-browser-external:…`, `__vite-optional-peer-dep:…`) en recopiant une partie de l'URL dans du code JavaScript **sans l'échapper**. Une URL bien construite injecte donc du code dans le module généré.
- **Pourquoi c'est grave.** Vite fait confiance au code qu'il génère lui-même. Le code injecté peut importer des fichiers hors de la zone autorisée (`.env`, clés), et comme Vite évalue certaines expressions avec `eval`, il s'exécute dans le processus Node du serveur. Pas de compte, pas de clic : **une requête HTTP suffit**. Score CVSS 4.0 : 9,1.
- **La condition.** Il faut que le serveur de dev soit **exposé au réseau**, avec `--host` ou l'option `server.host`. Par défaut, Vite n'écoute que sur `localhost` et n'est pas joignable de l'extérieur. Les analystes rangent dans la même catégorie un conteneur Docker dont le port est publié.
- **Le correctif.** Publié le **10 novembre** : versions 6.4.6, 7.3.8, 8.1.7, 8.2.5 et 8.3.7. Les branches 4 et 5 n'ont pas de correctif, il faut changer de version majeure.
- **L'exploitation.** Unit 42 (Palo Alto Networks) a signalé le **10 décembre** des attaques sur des serveurs de dev Vite publics. D'après les analyses citées par Tuskira, les attaquants y installent un implant Havoc, un outil de contrôle à distance, chargé en mémoire.

Un détail intéressant : l'avis de Vite précise que le signalement a été rédigé « avec l'aide d'une IA ».

**Pourquoi c'est notable.** Un serveur de dev n'est pas fait pour Internet : pas d'authentification, accès aux fichiers du projet, rechargement de code à la volée. Pourtant on l'expose souvent sans y penser, pour tester sur son téléphone, montrer une démo depuis un VPS ou faire tourner un conteneur. Un mois entre le correctif et les attaques, c'est le temps que beaucoup de projets mettent à mettre à jour leurs dépendances de dev, qu'on croit sans risque.

> 🎤 **En entretien** : si on vous demande « une actu tech qui vous a marqué ? », vous pouvez répondre : « La faille du serveur de dev Vite, exploitée cette semaine. Elle ne touche que les serveurs lancés avec `--host`, mais c'est justement ce qu'on fait pour tester sur mobile ou montrer une démo. Ça m'a fait vérifier mes projets : le serveur de dev reste sur localhost, et ce qui est en ligne, c'est le build statique servi par nginx. » Vous montrez que vous savez faire la différence entre un environnement de dev et un environnement de prod.

## Aussi cette semaine

| Quoi | Qui | Pourquoi c'est notable |
|---|---|---|
| **NemesIIS, une faille ASP.NET exploitée en quelques heures** | Microsoft | CVE-2026-142748, score CVSS 9,8, corrigée le **8 décembre**. Une requête HTTP suffit pour exécuter du code sur un serveur IIS qui fait tourner l'ASP.NET classique (.NET Framework 3.5 et 4.x), y compris avec les applications par défaut. GreyNoise a vu les premières attaques le **9 décembre**, Huntress comptait plus de 3 000 serveurs touchés le 10 au soir. La CISA demande d'installer le correctif, puis de renouveler les machine keys ASP.NET, que les attaquants volent. ASP.NET Core et .NET 5+ ne sont pas concernés |
| **GPT-6.3 Astra** | OpenAI | Sorti le **11 décembre** dans ChatGPT et Codex pour les abonnés payants, un mois après un GPT-6.2 Astra mal reçu. Il traite directement l'audio et la vidéo et propose un mode persistant qui peut travailler « des heures, parfois plus d'une journée » sur une tâche. Prix API inchangés : 8 $ par million de tokens en entrée, 40 $ en sortie. OpenAI le classe à risque « critique » en cybersécurité, car il est meilleur pour transformer une faille connue en exploit |
| **Meta et les agents IA sur WhatsApp** | Régulateur britannique de la concurrence | Le **9 décembre**, le régulateur a ouvert une enquête parce que Meta empêche les agents IA concurrents de fonctionner sur WhatsApp. Il envisage des mesures provisoires, sans attendre la fin de l'enquête |
| **Encore une faille Microsoft IIS** | Microsoft | CVE-2026-105519, corrigée en urgence hors calendrier le **10 décembre** : elle permet de contourner les restrictions d'accès d'IIS sans être authentifié, et elle est déjà exploitée. Pour NemesIIS, il faut installer ce correctif en plus de celui du 8 décembre |

## Pourquoi ça vous concerne

- **`--host` n'est pas anodin.** Pour tester sur mobile, restez sur le réseau local et coupez le serveur ensuite. Pour une démo en ligne, déployez le build (`npm run build`), jamais `npm run dev`.
- **Les dépendances de dev comptent aussi.** Vite, webpack, les plugins ESLint tournent sur votre machine, avec accès à vos fichiers et à vos variables d'environnement. Un `npm audit` ou Dependabot sur le projet les couvre.
- **Un conteneur ne protège pas tout.** `docker run -p 5173:5173` sur un VPS publie le port sur Internet, quel que soit le pare-feu de la machine.
- **Le délai entre correctif et attaque se compte en heures.** NemesIIS a été exploitée le lendemain de sa publication. Mettre à jour le jour même, c'est la seule protection qui suffit à ce rythme.
- **Corriger ne suffit pas toujours.** Si un secret a pu être lu (machine keys, `.env`), il faut le renouveler. Le correctif bouche le trou, il ne rend pas les clés volées inutilisables.

## En entretien

**« Quelle différence entre un serveur de dev et un serveur de prod pour une application front ? »**

Le serveur de dev compile à la volée, recharge le code à chaque modification et donne accès aux sources du projet, sans authentification : il est fait pour la machine du développeur. En prod, on sert le résultat du build, des fichiers statiques, derrière un serveur comme nginx ou un CDN. Exposer le serveur de dev, c'est exposer son disque et son processus Node.

**« Qu'est-ce qu'une injection de code, et comment on s'en protège ? »**

C'est quand une donnée contrôlée par l'utilisateur finit interprétée comme du code. Ici, un morceau d'URL recopié dans un module JavaScript. On s'en protège en échappant ou en validant tout ce qui vient de l'extérieur, et surtout en évitant de construire du code par concaténation de chaînes, encore moins de le passer à `eval`. C'est le même principe que les requêtes SQL préparées.

**« Que faites-vous quand une faille critique touche une dépendance de votre projet ? »**

Je vérifie si ma version est concernée et si la condition d'exploitation s'applique, ici un serveur exposé. Je mets à jour, je relance les tests, puis je me demande ce qui a pu fuiter pendant la période d'exposition : si c'est le cas, je renouvelle les secrets. Le tout est plus rapide si les mises à jour de dépendances sont automatisées et la CI fiable.

## Pour aller plus loin

- [Avis de sécurité GHSA-p4f5-76q4-ffq7 (Vite, GitHub)](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)
- [CISA ajoute CVE-2026-140097 à son catalogue (CISA)](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog)
- [CVE-2026-140097, exploitée d'après Unit 42 (Tuskira)](https://www.tuskira.ai/advisories/cve-2026-140097)
- [La faille du serveur de dev Vite est exploitée : vérifiez votre option host (DEV Community)](https://dev.to/eric_culus/vite-dev-server-flaw-cve-2026-140097-is-now-exploited-check-your-host-setting-cii)
- [Failles critiques dans ASP.NET et .NET Framework (CISA)](https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerabilities-impacting-aspnet-and-net-framework-require-immediate-patching)
- [NemesIIS : versions touchées et correctifs (Aikido)](https://www.aikido.dev/blog/nemesiis)
- [Exploitation de NemesIIS sur des serveurs IIS (Huntress)](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet)
- [OpenAI lance GPT-6.3 Astra (MacRumors)](https://www.macrumors.com/2026/12/11/openai-gpt-6-3-astra/)
- [LLM Meter, semaine du 12 décembre (Implicator)](https://www.implicator.ai/llm-meter-week-of-dec-12-2026/)
