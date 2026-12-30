---
layout: post
title: "Hack The Holidays CTF 2026"
date: 2026-12-26 18:00:00 +0000
categories: [Achievements, CTF Competitions]
tags: [ctf, web, api, ssi, xxe, xss, peshawar-pentesters]
author: josias
description: "171e sur 1 071 joueurs au Hack The Holidays CTF 2026 de Peshawar Pentesters, avec les write-ups des trois challenges web résolus."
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

> Les flags ne sont pas publiés. Chaque write-up décrit la démarche et la vulnérabilité, pas la valeur du drapeau.
{: .prompt-info }

J'ai résolu trois challenges web :

- [**Tockerry** — injection SSI menant à une RCE]({% post_url 2026-12-26-hth-tockerry-ssi %})
- [**Clearclaim** — XInclude, pour contourner un parseur XML aux entités désactivées]({% post_url 2026-12-26-hth-clearclaim-xinclude %})
- [**Rostrum** — XSS stocké exécuté dans le contexte du bot du comité]({% post_url 2026-12-26-hth-rostrum-xss %})

## Et un quatrième, non abouti

J'ai aussi passé du temps sur **Billfold** (facturation, génération de PDF). J'avais confirmé une **SSRF via wkhtmltopdf** (le logo SVG est ré-inséré en HTML brut dans le PDF, ce qui permet d'injecter une balise `<iframe>` exécutée côté serveur), mais la sortie réseau était verrouillée, `file://` bloqué, et l'instance s'est arrêtée avant que je trouve le bon chemin interne. Un bon rappel que tout ne tombe pas en trois heures.

![Certificat de participation au Hack The Holidays CTF 2026](/assets/img/certificates/hack-the-holidays-ctf-2026.webp)
_Certificat de participation_
