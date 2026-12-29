# Pourquoi OXP

[English](../../docs/why-oxp.md) · [Español](../es/why-oxp.md) · **Français** · [Italiano](../it/why-oxp.md) · [Deutsch](../de/why-oxp.md) · [Português (Brasil)](../pt-BR/why-oxp.md) · [简体中文](../zh-CN/why-oxp.md) · [Русский](../ru/why-oxp.md)

> Traduction de l'[original en anglais](../../docs/why-oxp.md). En cas de différence, la version anglaise fait foi.

## Le problème

NUP décrit un jeu comme `exefs` plus `romfs`. C'est simple et cela a bien fonctionné pour charger des jeux, mais une partie de ce que la console utilise est laissée de côté :

1. **Le logo de démarrage est perdu.** NUP n'a pas d'emplacement défini pour `NintendoLogo.png` et `StartupMovie.gif`. Quiconque reconstruit le jeu à partir du fichier se retrouve sans cette animation.
2. **La signature du code n'est pas stockée.** Pour placer ensuite le jeu dans le menu HOME, un outil doit emprunter la signature d'un autre jeu installé, le « donneur », et tous les donneurs ne conviennent pas à tous les jeux.
3. **Les Switch 2 Editions n'y entrent pas.** Elles ont deux programmes, mais un NUP contient un seul jeu de base. KaiDump ne stocke que la version Switch 1, et d'autres dumps placent le second programme dans un dossier par convention.
4. **La spécification a des lacunes.** Les mises à jour sont ambiguës, et la numérotation des métadonnées diffère entre le document et l'outil de référence.

NUP aurait pu être étendu, mais les fichiers existants ne contiennent pas les données manquantes : il faudrait de toute façon refaire les dumps. C'est pourquoi OXP est un nouveau format.

## L'idée

**Décrire le jeu comme le fait la console**, en couches :

```text
paquet → programmes → sections → blocs
```

Chaque partie réelle du jeu a son propre type de section. S'il en faut une autre plus tard, on ajoute un nouveau type sans changer le reste.

## OXP comparé à NUP

La colonne NUP décrit les fichiers que KaiDump écrit et que SeedSwap lit.

### Ce qui est conservé

| | NUP | OXP |
| :--- | :--- | :--- |
| Code, données et `control.nacp` | Oui | Oui |
| Titres et icônes dans toutes les langues | Oui | Oui |
| DLC dans le même fichier | Oui | Oui |
| Logo de démarrage | Aucun emplacement défini | Section Logo |
| Manuel et informations légales | Aucun emplacement défini | Sections Manual et Legal |
| Signature du code | Non stockée | Section Signature, avec son `main.npdm` |
| Pourquoi un élément manque | Non enregistré | La signature déclare son état et la raison |
| Les deux programmes d'une Switch 2 Edition | Par convention de dossiers, s'ils y sont | Programmes A et B, attribués par index |

### Intégrité

| | NUP | OXP |
| :--- | :--- | :--- |
| Données | Un SHA-256 par fichier | Un SHA-256 par bloc, plus un par section |
| Tables | SHA-256 de la table des fichiers | SHA-256 de chaque table principale et de l'en-tête lui-même |
| Un octet endommagé dans un fichier de 5 Gio | Tout le fichier est suspect | Un seul bloc l'est ; KaiDump utilise des blocs de 256 Kio |
| Index endommagé | Pas de seconde copie | Une copie à la fin du fichier |
| Récupération partielle | Non définie | Mode de sauvetage, qui signale les fichiers touchés |

### Taille et accès

| | NUP | OXP |
| :--- | :--- | :--- |
| Compression | Facultative, par fichier : zstd ou LZ4. KaiDump l'écrit sans compression | zstd par blocs. KaiDump compresse toujours les fichiers du jeu |
| Beaucoup de petits fichiers | Chacun est compressé séparément | Les fichiers voisins partagent un bloc et sont donc compressés ensemble |
| Lire une partie d'un fichier zstd | Décompresser depuis le début du fichier | Décompresser seulement les blocs nécessaires |
| Données répétées | Les données sont localisées par fichier | Les blocs identiques peuvent n'être stockés qu'une fois, même entre programmes et DLC |

### Cohérence entre les outils

| | NUP | OXP |
| :--- | :--- | :--- |
| Ordre des fichiers | Au choix de chaque outil | Fixe : triés par chemin |
| Identifier le même jeu | KaiDump dérive un ID du Title ID, de la version et du type, pas du contenu | Une identité calculée à partir du contenu |
| Savoir si un fichier est valide | Dépend de chaque lecteur | Un ordre de vérification fixe, des cas de test et un [vérificateur](https://github.com/OunceGang/oxp-verify) |

### Là où NUP garde l'avantage

- **Prise en charge.** Des outils qui chargent les fichiers `.nup` existent déjà. À notre connaissance, aucun ne charge encore les fichiers `.oxp`.
- **Simplicité.** Une arborescence de fichiers est plus facile à implémenter que des sections et des blocs.
- **LZ4.** Il se décompresse généralement plus vite que zstd, au prix de fichiers plus gros.
- **Dossiers vides.** NUP peut les représenter ; OXP ne les conserve pas.

Si vous voulez seulement jouer aujourd'hui, NUP est le choix pratique. OXP est conçu pour préserver le jeu complet et offrir une meilleure base aux futurs outils.

## Choix de conception

### Un seul fichier, avec accès direct

Tout se trouve dans un seul `.oxp`, mais il n'est pas nécessaire de tout décompresser pour lire une partie. Chaque section est divisée en blocs indépendants de 16 Kio à 8 Mio, et sa table indique où se trouve chacun d'eux.

### Compression zstd

Il se décompresse rapidement et est disponible dans de nombreux langages. Le gain dépend du jeu, car beaucoup sont déjà livrés avec des données compressées : le premier dump réel a été réduit d'environ 8,5 %.

Il n'y a volontairement qu'une seule méthode de compression. Chaque méthode supplémentaire est une chose de plus que tous les lecteurs doivent prendre en charge.

### SHA-256 à tous les niveaux

L'en-tête protège les tables principales, chaque table de blocs contient le hash de ses blocs, et chaque section a le sien. On sait ainsi **ce qui** est endommagé, et pas seulement que quelque chose a échoué. SHA-256 a été choisi parce que les outils existants l'utilisent déjà.

### Hash avant décompression

Le hash de chaque bloc est calculé sur les octets stockés. Le lecteur écarte un bloc endommagé avant de le transmettre au décompresseur.

### Écriture possible en une seule passe

La console a peu de mémoire et les jeux occupent de nombreux gigaoctets. Le nombre de blocs est connu à l'avance : l'outil d'écriture réserve donc la place des tables, écrit les données et remplit les tables à la fin.

### Les tables avant les données

Un lecteur peut voir comment le paquet est organisé en lisant seulement le début du fichier. Une copie de l'index des sections se trouve à la fin, au cas où le premier serait endommagé.

### Programmes A et B par index

Dans une Switch 2 Edition, A est le programme d'index 0 et B celui d'index 1, selon les métadonnées du jeu. Ce n'est pas deviné d'après le nom ou le contenu. Ils devraient correspondre aux programmes Switch 1 et Switch 2, mais cela reste à confirmer avec un dump réel.

### Les langues sont ouvertes

Le nom utilisé par le jeu lui-même est stocké. Une nouvelle langue peut être transportée même si aucun outil ne la connaît.

### La signature déclare son état

Le paquet indique si la signature est vérifiée, présente mais non vérifiée, ou indisponible, et dans ce dernier cas pourquoi. Une signature manquante ne passe jamais inaperçue.

### Même identité entre les outils

Deux personnes qui font le dump de la même version du même jeu doivent obtenir la même identité, même si elles utilisent un niveau de compression différent ou n'ont pas pu lire le logo. Pour y parvenir :

- les fichiers sont toujours stockés triés par chemin ;
- l'identité n'utilise que le type, le Title ID, la version, le code, les données et le contrôle de chaque programme.

## Limites

- Un `.oxp` valide est intact, mais cela **ne garantit pas que le jeu démarrera**. Il faut un outil qui le charge.
- OXP reconstruit les fichiers du jeu, pas une copie octet par octet de la partition d'origine.
- Un `.nup` ne peut pas être converti directement. Il peut être extrait puis empaqueté de nouveau, mais les données qu'il n'a jamais stockées manqueront toujours.
