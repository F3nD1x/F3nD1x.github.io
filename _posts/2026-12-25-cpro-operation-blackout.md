---
layout: post
title: "Opération Blackout : reconstituer la chaîne du boss invaincu"
date: 2026-12-25 18:00:00 +0000
categories: [Writeups, CTF Codeurs Pro 2026]
tags: [ctf, codeurspro, odyssey, active-directory, kerberos, reverse, web, writeup]
author: josias
hidden: true
description: "Write-up d'Opération Blackout (CTF Codeurs Pro 2026, 1000 pts, signé Odyssey) : le challenge resté invaincu, dont j'ai reconstitué toute la chaîne — jusqu'au flag racine — après la fermeture de la plateforme."
---

> **Opération Blackout** (auteur : Odyssey, 1000 points) a terminé le CTF Codeurs Pro 2026 **invaincu** : personne n'a atteint le système final pendant la compétition. Ce write-up est l'analyse que j'ai menée **après la fermeture de la plateforme**, pour comprendre la chaîne de bout en bout. Le flag n'a donc pas été soumis en course — il est reconstitué ici.
{: .prompt-warning }

## Le challenge

Opération Blackout n'était pas une épreuve, mais une **chaîne d'intrusion complète** : plusieurs machines reliées entre elles, d'un serveur de façade jusqu'au cœur d'un domaine. On avançait de nœud en nœud, chaque accès en débloquant un autre.

La structure comptait deux types de preuves :

- **10 flags de progression internes** — des jalons qui prouvent qu'on a bien pris chaque nœud, mais qui ne se soumettent pas sur la plateforme.
- **1 seul flag final**, rendu par le « système de validation final » au bout de la chaîne : le seul à soumettre pour les 1000 points.

## La carte de la chaîne

| Nœud | Rôle | Jalons |
| --- | --- | --- |
| FRONT-01 | Serveur de façade, point d'entrée | `FR0NT_1N1T`, `FR0NT_C0NTR0L` |
| INTEL-02 | Accès au renseignement interne | `1NT3L_4CC3SS` |
| PIVOT-03 | Pivot réseau vers le segment opérationnel | `0PS_N3TW0RK`, `T4CT1C4L_4CC3SS`, `P1V0T_M4ST3R` |
| TELEMETRY-04 | Télémétrie et supervision (SOC) | `T3L3M3TRY_1N`, `S1GN4L_4N0M4LY`, `S0C_C0NTR0L` |
| LOGISTICS-05 | Logistique interne | `L0G1ST1CS_1N` |
| IDENTITY-06 (CORE) | Cœur d'identité du domaine | **flag final** |

Chaque nœud suit la même logique : on prend pied, on récupère de quoi atteindre le suivant, on recommence. Le vrai verrou — celui qui a tenu tout le CTF — est le dernier : **IDENTITY-06**.

## Le cœur : un pastiche d'Active Directory / Kerberos

IDENTITY-06 n'est pas un service web classique : c'est une maquette d'**Active Directory façon Kerberos**, avec deux royaumes (*realms*) — **OPS** et **COMMS** — et un mécanisme de **confiance inter-royaume** (l'équivalent d'un *cross-realm trust*). On ne casse pas ça au hasard : il faut comprendre le modèle.

Tout le monde s'arrête ici parce que l'étape ressemble à un mur. En réalité, elle est **entièrement déterministe** une fois qu'on a lu le bon binaire.

### 1. Reverse du client d'identité

Le nœud fournit un binaire, `idclient`, qui parle au royaume COMMS. En le désassemblant, on récupère la **clé du royaume COMMS**, obscurcie par un simple **XOR 0x5a** :

```
Clé COMMS (après XOR 0x5a) : N1ghtfall-Tru5t-Br0k3r-2026
```

### 2. Forger un ticket COMMS

Avec cette clé, on peut **forger un ticket valide** côté COMMS : on contrôle les champs `user` et `groups` du ticket.

### 3. Abuser de la confiance inter-royaume

C'est la clé de voûte. L'endpoint :

```
POST /trust/exchange
```

prend un ticket **COMMS** et le **re-signe avec la clé du royaume OPS**, en **préservant tels quels** les champs `user` et `groups`. Autrement dit, la relation de confiance transporte vers OPS des attributs que l'attaquant a fixés côté COMMS. C'est exactement le défaut d'un *cross-realm trust* mal cloisonné.

### 4. Deviner le bon groupe — sans brute force

Quel groupe demander ? Le piège serait de brute-forcer. Mais le thème **Active Directory** donne la réponse : le groupe d'administration conventionnel d'un domaine AD, c'est **Domain Admins**. On forge donc le ticket avec :

```json
{ "user": "...", "groups": ["domain-admins"] }
```

> Le groupe attendu était **devinable par le thème**, pas par la force. Reconnaître la convention AD (« Domain Admins ») était la vraie énigme de la dernière marche.
{: .prompt-tip }

### 5. Le système de validation final

Avec un ticket OPS portant `groups: ["domain-admins"]`, l'endpoint d'administration répond :

```
GET /admin/export
→ { "access": "ADMIN", "root_flag": "CodeursPro{1D3NT1TY_M4ST3R}" }
```

## Le leurre

La chaîne plaçait un **faux flag** sur le chemin, pour piéger ceux qui soumettent le premier `CodeursPro{...}` croisé :

```
Leurre (NE PAS soumettre) : CodeursPro{N1GHTF4LL_D0SS13R}
```

Seul le `root_flag` rendu par `/admin/export` est le bon.

## Flag

```
CodeursPro{1D3NT1TY_M4ST3R}
```

## Ce que j'en retiens

- **Un boss, ce n'est pas un mur, c'est une convention à reconnaître.** La dernière étape semblait imprenable ; elle était déterministe dès qu'on lisait `idclient` et qu'on pensait « Domain Admins ».
- **La confiance inter-royaume est un vecteur.** Re-signer un ticket en préservant les attributs de l'attaquant, c'est le cœur des abus de *cross-realm trust* dans le vrai monde AD/Kerberos.
- **Méfiez-vous du premier flag.** Le leurre `N1GHTF4LL_D0SS13R` coûtait une tentative à qui allait trop vite.

Chapeau à **Odyssey** pour un challenge qui a tenu tête à tout le tournoi. Qu'il finisse invaincu dit assez sa qualité.
