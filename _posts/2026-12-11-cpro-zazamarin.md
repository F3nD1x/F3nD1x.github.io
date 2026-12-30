---
layout: post
title: "Zazamarin : capturer un flag calculé par du natif .NET MAUI"
date: 2026-12-11 18:00:00 +0000
categories: [Writeups, CTF Codeurs Pro 2026]
tags: [ctf, codeurspro, odyssey, reverse, mobile, android, dotnet, maui, writeup]
author: josias
hidden: true
description: "Write-up de Zazamarin (CTF Codeurs Pro 2026, Reverse/Mobile, 400 pts) : un APK .NET MAUI où le flag n'existe nulle part en clair — il est calculé à l'exécution par du natif anti-debug. Solution : réexécuter le vrai binaire sur Kali."
---

> **Zazamarin** — CTF Codeurs Pro 2026, auteur **Odyssey**, catégorie **Reverse / Mobile**, 400 points.
{: .prompt-info }

**Flag :** `CodeursPro{wh0_th3_h3ll_st1ll_wr1t3s_1n_x4m4r1n}`

## 1. Énoncé & indices

Un ZIP protégé par mot de passe contient `ZaZamarin.apk`. L'énoncé évoque une app qui « promet une récompense », un « framework renommé deux fois », une « protection incassable », un emoji qui rit, et « un petit débutant ».

- *Framework renommé deux fois* → **Mono → Xamarin → .NET MAUI**
- *Protection incassable* → anti-debug + anti-tamper + flag chiffré, calculé **dynamiquement** par du code natif
- *Petit débutant / emoji qui rit* → un **faux flag** (leurre) planté en statique pour piéger les pressés

## 2. Accès initial

Mot de passe du ZIP : `hackthebox` (trouvé par dictionnaire).

```bash
unzip -P hackthebox a2b280c5-...-1788875482.zip -d zaza
unzip zaza/mobile_zazamarin/ZaZamarin.apk -d zaza/apk_out
```

Fichiers clés de l'APK :

- `lib/x86_64/libflagnative.so` — toute la logique du flag (natif)
- `lib/x86_64/libassemblies.x86_64.blob.so` — **AssemblyStore** (magic `XABA`), DLLs .NET compressées LZ4 (`XALZ`)
- `assets/vault.dat` — 4096 octets chiffrés

## 3. Le leurre (faux flag statique)

En décompilant l'IL de `AppCTF.MainPage` (DLL extraite de l'AssemblyStore) :

```text
GetFlag = Spread( (BufferSize ++ CacheExpiry ++ PrimaryColor)
                  XOR (SessionTimeout ++ DefaultPrefs ++ BundleIds) )
```

`Spread` XOR deux fois la même clé → identité. Le résultat est le **leurre** :

```text
HTB{n1c3_try_but_st4t1c_w0nt_s4v3_y0u}
```

Il ne passe pas sur la plateforme : c'est le piège. Le vrai flag n'existe nulle part en clair — il est **calculé à l'exécution**.

## 4. Le pipeline réel (orchestrateur managé)

La méthode `MoveNext` (machine à états async) enchaîne du managé et du natif :

```text
word   = ComputeBlobWord()                 // FNV-1a sur une tranche du blob
state  = SeedAndSettle(vault, len, word)   // natif, 256 o
state  = M1(state)                         // mix managé (xoshiro-like)
prog   = UnsealProgram(state)              // natif → bytecode VM (212 o)
prog2  = M2(prog, state)                   // chiffrement par flot managé
ok     = RunProgram(prog2, len, state)     // natif : exécute la VM
flag   = FinalOpen()                       // natif → flag_commit(buf, 41)
```

**Sémantique des retours (piège !) :** les checks sont en `brfalse`, donc `SeedAndSettle` / `UnsealProgram` / `RunProgram` → **0 = succès**, non-zéro = échec ; succès final = `FinalOpen() == 0`.

### Détail des primitives managées

- **ComputeBlobWord** = FNV-1a 32 bits (offset `0x811C9DC5`, prime `0x01000193`) sur `libassemblies.x86_64.blob.so[8192 : 8192+65536]` → `word = 0x8bdaee2f`. Le flag est ainsi **lié à l'intégrité du blob** (anti-tamper).
- **M1** : 5 rondes, mix type xoshiro, constante `0x85EBCA6B`.
- **AdvanceKeystreamBlock / M2** : générateur de keystream + XOR par flot, constante `0xC2B2AE3D`.

## 5. Les protections dans `libflagnative.so`

- **Anti-debug** : `/proc/self/maps` (détection frida/gum/gadget), `/proc/self/status` (TracerPid), connexions `127.0.0.1:27042/27043` (port frida).
- **Anti-tamper** : le flag dépend du FNV du blob — modifier la lib casse tout.
- **VM maison** : `RunProgram` interprète un bytecode de 212 o (15 opcodes) qui dérive la clé AES ; `FinalOpen` (fonction `0x3980`) reconstruit puis vérifie le flag avant `flag_commit`.

## 6. Résolution dynamique sur Kali

Idée : ne pas réimplémenter la VM — **exécuter directement le vrai natif** via `ctypes`, en réimplémentant seulement les 3 helpers managés (ComputeBlobWord, M1, M2). L'anti-debug passe tout seul sous un process normal (pas de tracer, pas de frida).

### Obstacle 1 — lib Android sur Linux

`libflagnative.so` déclare `NEEDED : libm.so, libdl.so, libc.so` (noms Android). On crée des **stubs vides** pour `libm`/`libdl`, et un **shim `libc.so`** qui ré-exporte les 13 symboles importés (`fopen`, `memcpy`, `socket`, `__cxa_finalize`…) **sous la version `LIBC`** (versionnage Android) en les renvoyant vers la vraie glibc.

### Obstacle 2 — capturer le flag

`FinalOpen` appelle `flag_commit(buf, 41)`. On intercepte via `LD_PRELOAD` :

```c
void flag_commit(const unsigned char *buf, int len) {
    for (int i = 0; i < len; i++) fputc(buf[i], stderr);
}
```

### Le bug qui coûtait tout

Premières exécutions : `RunProgram = 2` (échec) — la VM rejetait le programme. Cause : la constante de `AdvanceKeystreamBlock` dans l'IL est `-1028477379` = **`0xC2B2AE3D`**, et non `0xC2B2AE3B` (différence de 2 !). Le keystream M2 était corrompu → programme VM invalide. Un octet de différence sur la constante, et tout tombe en place :

```text
[FLAG CAPTURE] len=41
[FLAG] HTB{wh0_th3_h3ll_st1ll_wr1t3s_1n_x4m4r1n}
    -> Run=0 FinalOpen=0
```

## 7. Flag

```text
CodeursPro{wh0_th3_h3ll_st1ll_wr1t3s_1n_x4m4r1n}
```

## 8. Leçons

- Ne jamais soumettre le premier flag trouvé en statique — chercher le leurre.
- Pour un flag calculé par du natif protégé, **réexécuter le vrai binaire** est souvent plus fiable que tout réimplémenter : on ne réimplémente que le strict minimum (les helpers managés).
- Faire tourner une `.so` Android sur Linux : stubs + shim de symboles versionnés.
- Vérifier les constantes **au bit près** depuis l'IL (`-1028477379`, pas la valeur « qui ressemble »).
