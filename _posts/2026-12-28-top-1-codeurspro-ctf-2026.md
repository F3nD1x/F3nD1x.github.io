---
layout: post
title: "Top 1 au CTF Codeurs Pro 2026 : premier sur 81 joueurs, à 75 points"
date: 2026-12-28 12:00:00 +0000
categories: [Achievements, CTF Competitions]
tags: [ctf, codeurspro, odyssey, reverse, cryptography, network, togo, top1]
author: josias
pin: true
description: "J'ai fini 1er du CTF Codeurs Pro 2026 (pseudo 千_乃_1), avec 81 423 points — 75 points devant la deuxième place après plus de trois semaines de compétition."
image:
  path: /assets/img/posts/top-1-codeurspro-ctf-2026-cover.jpg
  alt: "Palmarès du CTF Codeurs Pro 2026 : 1er · 千_乃_1 · 81 423 points"
---

Le classement est figé : j'ai terminé **1er du CTF Codeurs Pro 2026**, sous le pseudo **千_乃_1**. 81 423 points, et **75 points** d'avance sur la deuxième place après plus de trois semaines de compétition. Sur un CTF, c'est l'équivalent d'un photo-finish.

## En bref

| Élément | Détail |
| --- | --- |
| Événement | CTF Codeurs Pro 2026 (édition de Noël) |
| Organisateur | Codeurs Pro — challenges par Joël (Odyssey) et son équipe |
| Durée | Décembre 2026, plus de trois semaines |
| Format | CTF Jeopardy individuel, scoring dynamique |
| Participants | 126 inscrits, 81 joueurs classés |
| Challenges | 355 épreuves |
| Mon pseudo | 千_乃_1 (🇹🇬 Togo) |
| Résultat | **1re place, 81 423 points** |

![Ma fiche joueur : 1re place, 81 423 points](/assets/img/posts/codeurspro-ctf-2026/profil-1re-place.png)
_Ma fiche sur la plateforme : 1re place, 🇹🇬 Togo, scoreboard gelé_

## 75 points

| Rang | Joueur | Points |
| --- | --- | --- |
| 1er | **千_乃_1** | 81 423 |
| 2e | fake_flag | 81 348 |
| 3e | 6yb3rach1ll3 | 79 708 |
| 4e | mcfourrier | 65 355 |
| 5e | Forget_Me | 63 149 |

![Le graphe du Top 10 et le classement final](/assets/img/posts/codeurspro-ctf-2026/classement-top10.png)
_Le graphe des scores du Top 10 : tout se joue dans les derniers jours_

Le graphe raconte tout. Pendant une bonne partie du CTF, un peloton se tient en quelques centaines de points, et rien n'est joué. C'est dans la dernière ligne droite que l'écart se creuse — puis se referme. 75 points sur plus de 81 000, c'est **moins d'un dixième de pour cent**. Un challenge résolu plus tôt, un indice pris en moins, et le classement bascule.

> Avec le scoring dynamique, la valeur d'un challenge baisse à mesure qu'il est résolu. Ce ne sont pas seulement les épreuves qu'on résout qui comptent, mais aussi **le moment** où on les résout.
{: .prompt-tip }

## Ce que j'ai résolu

Les 355 challenges couvraient tout le spectre : web, réseau, cryptographie, reverse, forensics, stéganographie, OSINT… Quelques-uns que je retiens :

- **L'Écho du Glacier** — *Network* — analyse de capture, 546 points
- **Le Réseau Enchevêtré des Sept Clés** — *Cryptography*, 410 points
- **L'Horloger Paranoïaque** — *Reverse*, 297 points : un binaire qui n'accepte qu'un code hexadécimal précis, à retrouver par émulation du `main`
- **Zazamarin** — *Reverse / Mobile*, 400 points : un APK .NET MAUI dont le flag n'existe nulle part en clair, calculé par du natif anti-debug

Le challenge le plus résolu du CTF, « **Bienvenue dans le CTF** », l'a été 69 fois ; le plus rare, « **Les Fréquences Brouillées** », une seule fois sur tout le tournoi.

## Mes write-ups

J'ai rédigé des write-ups complets pour les challenges les plus intéressants du tournoi, dont le boss du CTF :

### Opération Blackout — le boss invaincu (1000 pts)

En haut de l'affiche, un challenge à **1000 points** signé Odyssey : une chaîne d'intrusion complète, du serveur de façade jusqu'à un contrôleur de domaine (pastiche Active Directory / Kerberos). Il a terminé le CTF **invaincu** — personne n'a atteint le système final pendant la compétition. Après la fermeture de la plateforme, j'ai repris la chaîne de bout en bout, jusqu'au flag racine.

➡️ **[Opération Blackout : reconstituer la chaîne du boss invaincu]({% post_url 2026-12-25-cpro-operation-blackout %})**

### Zazamarin — reverse .NET MAUI (400 pts)

Un APK **.NET MAUI** (Mono → Xamarin → MAUI) dont le flag n'existe nulle part en clair : il est calculé à l'exécution par du natif **anti-debug** et **anti-tamper**, avec un faux flag planté en statique pour piéger les pressés. La solution : réexécuter le vrai binaire sur Kali plutôt que de réimplémenter sa VM maison.

➡️ **[Zazamarin : capturer un flag calculé par du natif .NET MAUI]({% post_url 2026-12-11-cpro-zazamarin %})**

## Le lot

La première place, c'est :

- **100 $ de crédit AWS**
- Un **t-shirt Codeurs Pro**
- Des **formations** et des **goodies** partenaires

## Ce que j'en retiens

- **La régularité bat l'éclat.** Sur plus de trois semaines, ce n'est pas un coup d'éclat qui fait la différence, mais le fait de revenir, jour après jour, sur 355 challenges.
- **Le timing est une compétence.** Avec un scoring dynamique, savoir quand soumettre vaut parfois autant que savoir résoudre.
- **75 points.** À ce niveau, chaque épreuve compte. C'est ce qui rend la première place aussi satisfaisante.

Merci à **Joël (Odyssey)** et à toute l'équipe **Codeurs Pro** pour les challenges et l'organisation. Et bravo à fake_flag et 6yb3rach1ll3 : à 75 et quelques centaines de points, on a joué le même CTF jusqu'au bout. Rendez-vous à la prochaine édition.
