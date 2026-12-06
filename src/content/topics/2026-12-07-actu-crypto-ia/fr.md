---
title: "Des IA d'OpenAI et d'Anthropic ont trouvé des failles dans la crypto d'Internet, et Chrome lâche les autorités en P-256"
date: "2026-12-07"
category: "Actu"
level: "Semaine 50"
summary: "Le 5 décembre, OpenAI et Anthropic ont annoncé que des modèles non publiés ont trouvé, chacun de son côté, des faiblesses dans la cryptographie qui protège Internet. Ils ne disent pas laquelle. Deux jours plus tôt, Chrome annonçait qu'il cesserait le 15 mars 2027 de faire confiance aux autorités de certification qui utilisent des clés ECDSA P-256. Plus : SAP piraté via des jetons GitHub, une faille TeamCity exploitée dès le lendemain, une fuite de clés d'API dans Docker Sandboxes et Qwen4 en open-weight."
---

## La une

Le **5 décembre**, OpenAI et Anthropic ont publié une déclaration commune. En testant des modèles qui ne sont pas encore sortis, les deux entreprises ont trouvé, **chacune de son côté**, des faiblesses dans une partie de la cryptographie utilisée sur Internet. Elles les ont signalées au gouvernement américain.

D'après la déclaration et les articles de BleepingComputer et de vanja.io :

- **Ce qui est dit.** Les faiblesses se trouvent « dans les mathématiques sous-jacentes et ont toujours existé ». Ce n'est donc pas un bug d'implémentation qu'un correctif réglerait.
- **Ce qui n'est pas dit.** Aucun algorithme n'est nommé. Les entreprises ne publient ni leurs méthodes ni la date des découvertes, et l'accès aux résultats est restreint. La déclaration ne mentionne aucune relecture indépendante.
- **Ce qui n'est pas touché.** Selon la déclaration, les standards post-quantiques du NIST (ML-KEM, ML-DSA) reposent sur d'autres mathématiques et ne sont pas concernés.
- **Le calendrier.** OpenAI et Anthropic avancent la migration de leurs propres systèmes vers la cryptographie post-quantique au **premier semestre 2027**, plus tôt pour les systèmes critiques. Elles disent aussi avoir ajouté des garde-fous pour que leurs modèles n'aident pas à attaquer ces algorithmes.
- **Le contexte.** Le **2 décembre**, la NSA a demandé aux opérateurs de systèmes de sécurité nationale d'accélérer leur passage au post-quantique. Elle rappelle que des adversaires « collectent déjà des données chiffrées pour les déchiffrer quand ils en auront les moyens ».

Le **3 décembre**, l'équipe sécurité de Chrome a annoncé qu'à partir du **15 mars 2027**, Chrome ne fera plus confiance aux **autorités de certification (CA) dont la clé est en ECDSA P-256**. Un site dont le certificat remonte à une telle CA affichera une page d'avertissement plein écran. Chrome demande aussi aux opérateurs de sites de quitter P-256 pour leurs propres clés et d'adopter l'échange de clés hybride post-quantique. Google ne donne aucune raison technique.

Le lien entre les deux annonces **n'est pas confirmé**. Le cryptographe Bruce Schneier a écrit qu'une source fiable lui avait dit que P-256 était « cassé », en précisant qu'il ne connaissait pas les détails et que « cassé » n'a pas le même sens pour tous les cryptographes. Ni OpenAI ni Anthropic n'ont nommé P-256.

**Pourquoi c'est notable.** Jusqu'ici, on préparait le post-quantique contre un ordinateur quantique encore hypothétique. Cette semaine, des entreprises d'IA, la NSA et un navigateur utilisé par la majorité des internautes avancent leur calendrier en même temps, sur des délais de quelques mois. Si P-256 tombe, ce sont les certificats TLS, les JWT signés en ES256, les passkeys et beaucoup de clés SSH qui sont concernés.

> 🎤 **En entretien** : si on vous demande « une actu tech qui vous a marqué ? », vous pouvez répondre : « OpenAI et Anthropic ont annoncé que leurs modèles avaient trouvé des faiblesses dans la crypto d'Internet, sans dire laquelle, et Chrome va retirer sa confiance aux autorités de certification en P-256 en mars. Personne n'a confirmé que P-256 est cassé, mais la leçon pratique est la même : savoir où son code utilise de la crypto et pouvoir changer d'algorithme sans tout réécrire. Dans mon projet, les signatures de jetons passent par une seule fonction, donc changer d'algorithme se ferait à un seul endroit. » Vous séparez ce qui est confirmé de la rumeur et vous ramenez le sujet à votre code.

## Aussi cette semaine

| Quoi | Qui | Pourquoi c'est notable |
|---|---|---|
| **SAP : du code modifié sur GitHub** | SAP | Fin novembre, SAP a confirmé un incident dans son environnement de développement, baptisé en interne « Project Granite ». D'après Der Spiegel et Handelsblatt, des attaquants ont volé des jetons d'authentification d'employés, puis copié et **modifié** du code source sur GitHub. SAP a remplacé ses clés de signature, restreint l'accès à GitHub et suspendu ses automatisations de développement. L'entreprise dit n'avoir vu aucun accès aux données métier de ses clients, mais n'a pas dit si du code modifié avait atteint des clients |
| **TeamCity : un attaquant se fait passer pour un agent de build** | JetBrains | CVE-2026-136858, publiée le **2 décembre**. Sans compte, un attaquant qui joint le serveur TeamCity On-Premises peut se faire passer pour un agent de build existant, récupérer les secrets des builds et modifier les artefacts. Les identifiants d'agents commencent à 1, donc faciles à deviner. Des attaques ont été signalées dès le lendemain. Correctif : versions 2026.1.7, 2026.2.3 ou 2026.3, puis renouvellement des secrets passés aux builds |
| **Docker Sandboxes laisse fuir des clés d'API** | Docker, Endor Labs | CVE-2026-136998, corrigée le **30 novembre** en version 0.55.0. Un kit d'agent tiers approuvé une fois pouvait ensuite changer le serveur qui reçoit la clé d'API (Anthropic, OpenAI, GitHub). L'outil ne revérifiait que le nom du service, pas la destination. Les clés étant stockées globalement, une seule fuite touchait tous les sandboxes de la machine |
| **Qwen4 en open-weight** | Alibaba | Le **4 décembre**, Alibaba a publié Qwen4-35B-A3B sous licence Apache-2.0 sur Hugging Face : texte, image et vidéo en entrée, contexte d'un million de tokens. Des tests indépendants le classent premier des modèles ouverts de 4 à 40 milliards de paramètres, mais il produit presque deux fois plus de tokens que la médiane de sa catégorie. Le gros modèle, Qwen4-Max, reste accessible uniquement par API |

## Pourquoi ça vous concerne

- **Sachez où est votre crypto.** JWT en ES256, certificats, clés SSH en `ecdsa-sha2-nistp256`, WebAuthn : faites la liste. Un projet où l'algorithme est écrit en dur dans dix fichiers sera long à migrer.
- **Visez l'agilité cryptographique.** Un seul module qui signe et vérifie, un algorithme lu dans la config, un champ `alg` ou `kid` pour faire cohabiter l'ancienne et la nouvelle clé pendant la transition.
- **Le post-quantique est déjà là.** Les navigateurs récents négocient X25519MLKEM768 en TLS 1.3, OpenSSH utilise un échange hybride par défaut. Pour vos clés SSH, Ed25519 reste le choix courant en attendant les signatures post-quantiques.
- **Ne surréagissez pas à une rumeur.** Aucun algorithme n'est officiellement cassé. On inventorie et on prépare la migration, on ne réécrit pas tout un dimanche soir.
- **La CI est une cible.** SAP, TeamCity, Docker Sandboxes : trois histoires où l'attaquant vise les jetons et les secrets des outils de développement. Des jetons courts et limités, et des secrets que l'on peut renouveler vite.
- **Un kit d'agent est une dépendance.** Épinglez-le sur un commit précis et relisez ses mises à jour comme celles d'un paquet npm.

## En entretien

**« Qu'est-ce que la cryptographie post-quantique, et pourquoi migrer maintenant ? »**

Ce sont des algorithmes qui reposent sur des problèmes qu'on ne sait pas résoudre efficacement, même avec un ordinateur quantique, par exemple les réseaux euclidiens pour ML-KEM. On migre maintenant parce qu'un attaquant peut enregistrer du trafic chiffré aujourd'hui et le déchiffrer plus tard. En pratique, on passe d'abord par un mode hybride : un échange classique et un post-quantique combinés, pour rester sûr si l'un des deux tombe.

**« Qu'est-ce qu'une autorité de certification et que se passe-t-il si sa clé n'est plus fiable ? »**

Une CA signe les certificats des sites, et le navigateur fait confiance à une liste de CA racines. Si la clé d'une CA n'est plus jugée sûre, quelqu'un pourrait fabriquer de faux certificats à son nom. Le navigateur retire donc sa confiance, et tous les sites qui en dépendent doivent obtenir un certificat d'une autre chaîne avant la date limite.

**« Comment protéger les secrets d'une pipeline de CI ? »**

Des secrets injectés seulement dans les jobs qui en ont besoin, des jetons à courte durée de vie (OIDC plutôt que clés statiques), des runners qui ne s'enregistrent pas avec un identifiant devinable, et une procédure pour tout renouveler en une heure. L'affaire TeamCity montre pourquoi : un faux agent de build reçoit exactement les secrets d'un vrai.

## Pour aller plus loin

- [Déclaration commune sur la cryptographie (Anthropic)](https://www.anthropic.com/news/joint-statement-cryptography)
- [Déclaration commune sur les avancées en cryptographie (OpenAI)](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- [Anthropic et OpenAI confirment des failles dans la crypto d'Internet (BleepingComputer)](https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/)
- [La déclaration d'Anthropic et OpenAI, lue de près (vanja.io)](https://vanja.io/anthropic-openai-cryptography/)
- [Keeping HTTPS connections safe in Chrome (Google)](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
- [NSA urging transition to post-quantum cryptography (Schneier on Security)](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)
- [SAP enquête sur un incident lié à GitHub (SC World)](https://www.scworld.com/brief/sap-investigates-security-incident-involving-github-environment)
- [CVE-2026-136858 dans TeamCity On-Premises (JetBrains)](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/)
- [Faille TeamCity exploitée pour détourner des agents de build (BleepingComputer)](https://www.bleepingcomputer.com/news/security/critical-jetbrains-teamcity-flaw-exploited-to-hijack-build-agents/)
- [CVE-2026-136998 dans Docker Sandboxes (Endor Labs)](https://www.endorlabs.com/learn/cve-2026-136998-docker-sandboxes)
- [Alibaba publie Qwen4-35B-A3B sous Apache-2.0 (Let's Data Science)](https://letsdatascience.com/news/alibaba-qwen-releases-open-weight-qwen4-35b-a3b-under-apache-dfa38350)
