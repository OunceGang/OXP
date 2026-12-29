# L'intérieur d'un fichier OXP

[English](../../docs/structure.md) · [Español](../es/structure.md) · **Français** · [Italiano](../it/structure.md) · [Deutsch](../de/structure.md) · [Português (Brasil)](../pt-BR/structure.md) · [简体中文](../zh-CN/structure.md) · [Русский](../ru/structure.md)

> Traduction de l'[original en anglais](../../docs/structure.md). En cas de différence, la version anglaise fait foi.

Ce document est une introduction. Si quelque chose diffère de la [spécification](../../SPEC.md), la spécification l'emporte.

Tous les nombres sont en little-endian et chaque région commence à un multiple de 16 octets.

## Les régions

| Ordre | Région | Contenu |
| :--- | :--- | :--- |
| 1 | En-tête | 228 octets : nombre magique `OXP\0`, version, position et hash des tables |
| 2 | Table des programmes | 48 octets par programme |
| 3 | Table des langues | Une valeur et un nom par langue |
| 4 | Index des sections | 112 octets par section |
| 5 | Tables des blocs | 48 octets par bloc |
| 6 | Données | Les blocs |
| 7 | Copie de l'index | Identique à la région 4 |

## Programmes

| Type | Signification |
| :--- | :--- |
| `0x01` | Jeu de base |
| `0x02` | Mise à jour empaquetée séparément |
| `0x03` | DLC |
| `0x04` | Programme A d'une Switch 2 Edition (index 0) |
| `0x05` | Programme B d'une Switch 2 Edition (index 1) |

Un paquet contient un jeu de base, une paire A/B, ou seulement des mises à jour et des DLC. Dans les deux premiers cas, il peut aussi contenir des mises à jour et des DLC.

Si la mise à jour est déjà fusionnée avec le jeu, le paquet contient un seul programme de base avec la version de la mise à jour.

## Sections

| Type | Nom | Contenu |
| :--- | :--- | :--- |
| `0x0001` | Code | Fichiers de l'ExeFS |
| `0x0002` | Data | Fichiers du RomFS |
| `0x0003` | Control | `control.nacp` |
| `0x0004` | Logo | Logo et animation de démarrage |
| `0x0005` | Manual | Manuel numérique |
| `0x0006` | Legal | Informations légales |
| `0x0009` | Signature | `FsCodeInfo` suivi de `main.npdm` |
| `0x000A` | Signature state | État de la signature et raison |
| `0x000B` | Language | Titre, éditeur et icône pour une langue |
| `0x0010` | Reference | Pointe vers une autre section |

Ce que contient chaque programme :

| | Base, A et B | Mise à jour | DLC |
| :--- | :--- | :--- | :--- |
| Code et Control | Obligatoires | Facultatives | Non |
| Data | Facultative | Facultative | Son contenu |
| Signature state | Obligatoire | S'il y a une section Code | Non |
| Signature | S'il y a une signature | S'il y a une signature | Non |

## Fichiers dans une section

Code, Data, Logo, Manual et Legal stockent un petit système de fichiers :

```text
nombre de fichiers
une entrée de 24 octets par fichier     nom, position et taille
tous les noms, à la suite
toutes les données, à la suite
```

Les fichiers sont triés par chemin, octet par octet, sans espace entre eux. Les dossiers vides ne sont pas conservés.

## Blocs

Le contenu de chaque section est découpé en blocs de même taille ; le dernier peut être plus court. Chaque bloc est compressé séparément, et son entrée dans la table stocke sa position, sa taille et son SHA-256.

Si deux blocs sont identiques, l'outil d'écriture peut n'en stocker qu'un et faire pointer les deux entrées vers lui. C'est pourquoi un lecteur doit toujours utiliser la table des blocs et ne jamais supposer qu'une section est une plage continue.

**Exemple.** Avec des blocs de 256 Kio, pour lire l'octet 1 000 000 d'une section :

1. Le bloc est `1000000 / 262144`, c'est-à-dire le bloc 3 (en comptant à partir de 0).
2. Lisez l'entrée 3 de sa table et chargez ces octets.
3. Vérifiez le SHA-256 et décompressez.
4. L'octet recherché est l'octet `1000000 - 3 × 262144 = 213568` du bloc.

## Chaîne de confiance

```text
hash de l'en-tête
├── hash de la table des programmes
├── hash de la table des langues
└── hash de l'index des sections
    └── hash de chaque section, décompressée

table des blocs
└── hash de chaque bloc, tel qu'il est stocké
```

Les tables des blocs n'ont pas de hash propre. Une erreur dans l'une d'elles est détectée parce que le bloc ne correspond pas à son hash, ou la section au sien. Les champs réservés sont l'exception : une modification de ces champs n'affecte pas le contenu et n'entraîne pas de rejet.

Ces hashes détectent les dommages, pas la falsification : quiconque modifie un paquet peut les recalculer.
