---
layout: post
title: "Hack The Holidays CTF 2026"
date: 2026-12-26 18:00:00 +0000
categories: [achievements, ctf]
tags: [ctf, web, api, ssi, xxe, xss, peshawar-pentesters]
author: josias
description: "171e sur 1 071 joueurs au Hack The Holidays CTF 2026 de Peshawar Pentesters : write-ups des challenges web (SSI, XInclude, XSS stocké)."
image:
  path: /assets/img/posts/hack-the-holidays-ctf-2026.jpg
  alt: "Certificat de participation au Hack The Holidays CTF 2026"
---

Participation au **Hack The Holidays CTF 2026**, une compétition en ligne organisée par **Peshawar Pentesters**, sous le pseudo **千_乃_𝟷**.

- **Date :** 26 décembre 2026
- **Durée :** 3 heures
- **Classement :** 171e sur 1 071 joueurs
- **Score :** 800 points, 3 challenges résolus
- **Thèmes :** sécurité Web, API et côté serveur
- **Vérification :** code `HTH26-KBQJ-KF76` sur [peshawarpentesters.org/verify](https://peshawarpentesters.org/verify)

Trois heures, c'est court : il faut vite comprendre comment une application fonctionne, choisir ses pistes et savoir en abandonner une quand elle ne mène nulle part. C'est ce que j'aime dans les CTF — on y apprend autant de ses blocages que de ses flags.

C'est ma deuxième participation à un CTF de cette organisation, après [HackTheWeb CTF 2026]({% post_url 2026-12-05-hacktheweb-ctf-2026 %}).

## Mes write-ups

> Les flags ne sont pas publiés. Ces notes décrivent la démarche et la vulnérabilité, pas la valeur du drapeau.
{: .prompt-info }

### Tockerry — injection SSI

Un panneau d'affichage de village : chaque annonce génère une page dédiée, avec le nom de l'auteur. L'indice « hébergé sur le même serveur depuis 2004 » et les pages en `.shtml` pointaient vers du **Server-Side Includes (SSI)**. En injectant `<!--#exec cmd="…"-->` dans le champ *nom de l'auteur*, la commande était exécutée côté serveur au rendu de la page — une exécution de code à distance qui m'a permis de lire le fichier du flag.

### Clearclaim — XInclude (contournement d'XXE désactivé)

Une plateforme de traitement de demandes de remboursement dentaires, avec un **upload de fichier XML** validé côté serveur : un cas classique d'**XXE**. Mais le parseur avait la résolution d'entités désactivée (`&xxe;` et même une entité interne revenaient littéralement). Le contournement : **XInclude**, qui ne dépend pas des entités. Un `<xi:include href="file:///…" parse="text"/>` inséré dans le champ réfléchi a fait apparaître le contenu du fichier local dans la réponse.

### Rostrum — XSS stocké en contexte comité

Une plateforme d'appel à communications : on propose une conférence, le comité relit chaque proposition. Le résumé (abstract) était affiché en **HTML brut** côté comité, alors qu'il était nettoyé côté public. En soumettant un résumé contenant un **XSS stocké**, le payload s'exécutait dans le navigateur du bot du comité au moment de la relecture. Il récupérait les ressources authentifiées du comité et les ré-exfiltrait dans une nouvelle soumission publique que je pouvais lire. Piège repéré au passage : un jeton au format `WEBVERSE{…}` servi par `/api/me` qui n'était **pas** le bon flag.

## Et un quatrième, non abouti

J'ai aussi passé du temps sur **Billfold** (facturation, génération de PDF). J'avais confirmé une **SSRF via wkhtmltopdf** (le logo SVG ré-inséré en HTML brut dans le PDF permet d'injecter une balise `<iframe>` exécutée côté serveur), mais la sortie réseau était verrouillée, `file://` bloqué, et l'instance s'est arrêtée avant que je trouve le bon chemin interne. Un bon rappel que tout ne tombe pas en trois heures.

![Certificat de participation au Hack The Holidays CTF 2026](/assets/img/certificates/hack-the-holidays-ctf-2026.webp)
_Certificat de participation_
