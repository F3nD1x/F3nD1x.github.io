---
layout: page
title: Projets déployés
icon: fas fa-code
order: 5
---

Une sélection de mes projets **fonctionnels** — applications web, outils de sécurité et déploiements réseau. Le code est sur [mon GitHub](https://github.com/F3nD1x).

## AgroSavoir Togo

Plateforme web nationale de **formation agropastorale** (maraîchage, élevage, pisciculture) : apprentissage interactif, contenus structurés et valorisation du savoir local.

- **Stack :** TypeScript / React, déployé sur Vercel
- **Démo en ligne :** [agro-savoir.vercel.app](https://agro-savoir.vercel.app)
- **Code :** [github.com/F3nD1x/AgroSavoir](https://github.com/F3nD1x/AgroSavoir)

## Application de Chat Chiffré

Messagerie **temps réel** en salon unique, avec **chiffrement AES-256-GCM** des messages avant l'envoi. Comptes utilisateurs (inscription / connexion), notifications d'arrivée et de départ, et deux clients interopérables.

- **Fonctionnalités :** WebSocket temps réel, chiffrement de bout en bout AES-256-GCM, gestion de comptes, client **web** et client **terminal** compatibles
- **Stack :** Python (serveur WebSocket + crypto), HTML/JS (client web)
- **Code :** [github.com/F3nD1x/Application-de-Chat-Chiffr-](https://github.com/F3nD1x/Application-de-Chat-Chiffr-)

## Déploiement Réseau VoIP Asterisk

Projet **PPE 300** : conception et déploiement d'une infrastructure réseau segmentée réunissant une **téléphonie IP Asterisk**, de la **vidéosurveillance IP** et des portiers vidéo.

- **Réalisations :** IPBX Asterisk 18 LTS sur Ubuntu Server 22.04, extensions Yealink et softphones Zoiper, passerelle FXO GXW4104, portiers DS-KIS602, **segmentation par VLAN** et QoS voix/vidéo, tests de recette documentés
- **Code & documentation :** [github.com/F3nD1x/deploiement-reseau-voip-asterisk](https://github.com/F3nD1x/deploiement-reseau-voip-asterisk)
- **Write-up :** [Déploiement d'un réseau VoIP avec Asterisk]({% post_url 2026-10-03-deploiement-reseau-voip-asterisk %})

## WireGuard VPN

Déploiement **reproductible** d'un serveur VPN **WireGuard** sur Debian/Ubuntu : installation, connexion client, routage du trafic et preuves de fonctionnement.

- **Fonctionnalités :** scripts Bash commentés (installer le serveur, ajouter et révoquer des clients), configurations d'exemple assainies, documentation complète (architecture, installation, tests)
- **Validé :** handshake client ↔ serveur, ping et traceroute à travers le tunnel (0 % de perte), révocation de client à chaud
- **Stack :** WireGuard, Bash, Linux (Debian/Kali)
- **Code :** [github.com/F3nD1x/wireguard-vpn](https://github.com/F3nD1x/wireguard-vpn)

## CyberForgeScan

Outil **Python** multi-modules : analyse de logs, gestion sécurisée de fichiers et génération de mots de passe. Pensé pour l'automatisation, la lisibilité des résultats et une base évolutive pour les investigations.

- **Stack :** Python
- **Write-up :** [CyberForgeScan : analyse de logs avec Python]({% post_url 2026-09-15-cyberforgescan %})

## Gestion des Étudiants

Application **Java** en ligne de commande pour gérer une liste d'étudiants : **CRUD** complet (créer, lire, mettre à jour, supprimer), identifiants uniques, recherche par ID. Un support concret de programmation orientée objet.

- **Stack :** Java (JDK)
- **Code :** [github.com/F3nD1x/gestion-etudiants](https://github.com/F3nD1x/gestion-etudiants)
