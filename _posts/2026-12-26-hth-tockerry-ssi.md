---
layout: post
title: "Hack The Holidays — Tockerry : injection SSI"
date: 2026-12-26 18:10:00 +0000
categories: [Writeups, Hack The Holidays CTF 2026]
tags: [ctf, web, ssi, rce, peshawar-pentesters]
author: josias
hidden: true
description: "Write-up du challenge Tockerry (Hack The Holidays CTF 2026) : une injection Server-Side Includes dans un panneau d'affichage mène à l'exécution de commandes."
---

> Challenge web du [Hack The Holidays CTF 2026]({% post_url 2026-12-26-hack-the-holidays-ctf-2026 %}). La compétition est terminée, le flag est donné en fin d'article.
{: .prompt-info }

## Le contexte

Un panneau d'affichage de village : chaque habitant publie une annonce, et **chaque annonce génère sa propre page** avec le nom de l'auteur. Deux indices mettent sur la voie :

- l'énoncé précise que le site est « hébergé sur le même serveur depuis 2004 » ;
- les pages générées sont en **`.shtml`**.

Ces deux détails pointent vers du **Server-Side Includes (SSI)** : une vieille fonctionnalité des serveurs web qui interprète des directives spéciales dans le HTML au moment de servir la page.

## L'exploitation

Si le serveur interprète le SSI et que le **nom de l'auteur** est réinjecté tel quel dans la page `.shtml`, alors ce champ est un point d'injection. La directive dangereuse est `exec cmd`, qui exécute une commande système :

```html
<!--#exec cmd="id"-->
```

En plaçant une telle directive dans le champ *nom de l'auteur*, puis en ouvrant la page d'annonce générée, la commande s'exécute **côté serveur** et son résultat s'affiche à la place du nom. C'est une **exécution de code à distance (RCE)**.

À partir de là, il suffit de localiser puis de lire le fichier du flag :

```html
<!--#exec cmd="cat /flag.txt"-->
```

## À retenir

- Des pages en `.shtml` + du contenu utilisateur réaffiché = toujours tester le **SSI**.
- Le correctif : désactiver `Includes`/`exec` côté serveur, et surtout **échapper** toute donnée utilisateur avant de l'écrire dans une page interprétée.

## Flag

```
WEBVERSE{9f8ad2c9ad4df6066e01caa248e614ae}
```
