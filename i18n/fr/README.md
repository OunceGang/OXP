# OXP : Ounce eXtended Package

[English](../../README.md) · [Español](../es/README.md) · **Français** · [Italiano](../it/README.md) · [Deutsch](../de/README.md) · [Português (Brasil)](../pt-BR/README.md) · [简体中文](../zh-CN/README.md) · [Русский](../ru/README.md)

> Traduction de l'[original en anglais](../../README.md). En cas de différence, la version anglaise fait foi.

OXP est un format de fichier qui stocke le dump complet d'un jeu Switch ou Switch 2 dans **un seul fichier `.oxp`** : jeu, DLC, langues, logo, manuel et signature. Les données sont compressées et chaque partie peut être vérifiée.

Il remplace NUP. Les premiers brouillons s'appelaient NEP.

> **État : brouillon 0.6.** Le format peut encore changer sans rester compatible.

## Pourquoi ce format

NUP décrit un jeu comme deux dossiers, `exefs` et `romfs`, mais la console utilise davantage d'éléments. OXP décrit un jeu comme le fait la console :

| | NUP | OXP |
| :--- | :--- | :--- |
| Logo de démarrage | Aucun emplacement défini | Sa propre section |
| Manuel et informations légales | Aucun emplacement défini | Leurs propres sections |
| Signature du code | Non stockée | Stockée avec `main.npdm`, avec son état déclaré |
| Switch 2 Edition | Un seul jeu de base par fichier | Les deux programmes, A et B |
| Détection des dommages | Par fichier | Par bloc, pour savoir exactement ce qui est touché |
| Compression | Par fichier et facultative ; KaiDump ne l'utilise pas | zstd, en blocs lisibles indépendamment |
| Données répétées | Localisées par fichier | Les blocs identiques peuvent n'être stockés qu'une fois |
| Index endommagé | Pas de seconde copie | Une copie à la fin du fichier |
| Même jeu, outils différents | L'ordre des fichiers dépend de chaque outil | Ordre fixe et identité fondée sur le contenu |

NUP garde un avantage important : des outils capables de le charger existent déjà. La comparaison complète, y compris les points où NUP est meilleur, se trouve dans [Pourquoi OXP](why-oxp.md).

## Ce que contient un `.oxp`

```text
En-tête
Table des programmes      jeu, mise à jour, DLC ou paire A/B
Table des langues
Index des sections        Code, Data, Control, Logo, Manual, Legal, signature, langues
Tables des blocs          position, taille et SHA-256 de chaque bloc
Données                   blocs zstd indépendants
Copie de l'index          pour la récupération si le premier est endommagé
```

## Vérifier un fichier

Le vérificateur a son propre dépôt, [oxp-verify](https://github.com/OunceGang/oxp-verify), lié ici dans `tools/`. Il faut Node 22.15 ou une version ultérieure ; il n'a aucune autre dépendance.

```bash
git clone --recurse-submodules https://github.com/OunceGang/OXP.git
cd OXP
node tools/oxp-verify/oxp-verify.mjs game.oxp
```

Si vous avez déjà cloné ce dépôt et que `tools/oxp-verify` est vide, lancez `git submodule update --init`.

Il se termine par `VALID` (valide) ou `INVALID` (non valide) et, en cas de dommages, indique les fichiers touchés.

## Documentation

| Document | À quoi il sert |
| :--- | :--- |
| [Pourquoi OXP](why-oxp.md) | Raisons, comparaison avec NUP, choix de conception et limites |
| [L'intérieur d'un fichier OXP](structure.md) | Une visite du format, sans lire toute la spécification |
| [Implémenter OXP](implementing.md) | Un guide pour écrire ou lire des fichiers `.oxp` |
| [Spécification](../../SPEC.md) (en anglais) | La référence normative, octet par octet |
| [Journal des modifications](../../CHANGELOG.md) (en anglais) | Historique des versions |
| [Contribuer](../../CONTRIBUTING.md) (en anglais) | Proposer des changements, des tests et des dumps |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) (en anglais) | Le vérificateur : utilisation, résultats et ce qu'il ne vérifie pas |

## Prise en charge par les outils

| Outil | Écrit OXP | Lit OXP |
| :--- | :--- | :--- |
| KaiDump (version de développement) | Oui | Non |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) | Non | Oui, uniquement pour vérifier |

Un dump réel d'un jeu Switch 2 (75 238 fichiers de données) occupe 7,83 Gio, contre environ 8,56 Gio sans compression, et réussit toutes les vérifications. Il a été réalisé avant le changement de nom du format, puis converti en OXP, ce qui ne modifie que l'en-tête.

## Ce qu'OXP ne fait pas

- Ce n'est pas un format d'installation : la console ne peut pas ouvrir directement un `.oxp`.
- Il ne stocke ni tickets, ni certificats de cartouche, ni clés de console.

Ce dépôt contient uniquement de la documentation et un lien vers le vérificateur. Il ne contient ni jeux, ni clés, ni firmware, et ceux-ci n'y sont pas acceptés.

## Licence

OXP est une spécification publique et libre. Tout le contenu de ce dépôt, y compris la spécification et les guides, est sous [licence MIT](../../LICENSE) : chacun peut l'utiliser, l'implémenter, le modifier et le partager, dans n'importe quel but.

Merci de n'utiliser le nom OXP et l'extension `.oxp` que pour les fichiers et outils qui respectent la [spécification](../../SPEC.md). Si vous modifiez le format de manière incompatible, donnez-lui un autre nom et un autre nombre magique, afin que personne ne confonde l'un avec l'autre. C'est une demande, pas une condition supplémentaire de la licence.
