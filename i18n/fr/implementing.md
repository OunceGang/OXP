# Implémenter OXP

[English](../../docs/implementing.md) · [Español](../es/implementing.md) · **Français** · [Italiano](../it/implementing.md) · [Deutsch](../de/implementing.md) · [Português (Brasil)](../pt-BR/implementing.md) · [简体中文](../zh-CN/implementing.md) · [Русский](../ru/implementing.md)

> Traduction de l'[original en anglais](../../docs/implementing.md). En cas de différence, la version anglaise fait foi.

Un guide pratique. La référence normative est [SPEC.md](../../SPEC.md) ; la section concernée est indiquée entre parenthèses.

## Écriture

1. **Rassemblez les programmes.** Le jeu de base vient en premier. Dans une Switch 2 Edition, A vient d'abord, puis B, selon l'index de programme des métadonnées (4.1.1).
2. **Préparez les sections.** Triez les fichiers par leur chemin UTF-8 complet, en comparant des octets non signés (8.2).
3. **Calculez les positions.** Nombre de blocs = taille ÷ taille de bloc, arrondi à l'entier supérieur (12.2).
4. **Réservez** l'en-tête et les tables avec des zéros, afin qu'un fichier inachevé ne paraisse jamais valide.
5. **Écrivez les données.** Compressez chaque bloc comme une trame zstd indépendante, calculez le SHA-256 des octets stockés et remplissez son entrée. En même temps, calculez le hash de la section non compressée.
6. **Écrivez la copie de l'index** à la fin, avec les tailles et les hashes définitifs.
7. **Revenez au début** et écrivez les tables et l'en-tête. Son hash est calculé en dernier, avec son propre champ à zéro (6).

### Erreurs faciles à commettre

- Trier par dossier au lieu du chemin complet. `a-b` vient avant `a/b`, car `-` est inférieur à `/`.
- Donner un décalage non nul à un fichier vide.
- Déclarer la signature comme `0x00` sans l'avoir vérifiée. Si elle a seulement été copiée, l'état est `0x02` (8.1).
- Ajouter Code, Control ou une signature à un DLC.
- Utiliser le code de langue de la console comme valeur brute. Il s'agit de la position dans la table des titres de `control.nacp` (9.1).
- Oublier que FAT32 n'accepte pas les fichiers de plus de 4 Gio.

## Lecture

Suivez cet ordre et arrêtez-vous au premier échec des étapes 1 à 5 (10) :

1. Nombre magique et version. Tant que la version majeure est 0, rejetez les versions mineures que vous ne prenez pas en charge.
2. Hash de l'en-tête.
3. Limites et chevauchements. Vérifiez chaque décalage **avant** d'allouer de la mémoire.
4. Hashes des tables. Si l'index échoue, essayez la copie à la fin.
5. Références. Rejetez celles qui sont cassées, les cycles et les chaînes de plus de 8.
6. Hash de chaque bloc, avant de le décompresser.
7. Hash de chaque section.

### Sécurité

Traitez le fichier comme des données non fiables :

- Limitez la sortie de zstd à la taille de bloc attendue, et sa fenêtre à 8 Mio.
- Rejetez les chemins qui commencent par `/` ou contiennent un composant `..`. Sous Windows, vérifiez aussi les barres obliques inverses et les lettres de lecteur.
- Utilisez des entiers de 64 bits et surveillez les dépassements lors des additions.

### Mode de sauvetage

Il est facultatif et désactivé par défaut. Il remplace les blocs endommagés par des zéros et signale les fichiers touchés. Ne les présentez jamais comme intacts (12.5).

## Vérifier la signature

1. Dans `main.npdm`, lisez le décalage du bloc ACID, à `0x78`.
2. Si le nombre magique `ACID` est à `0x200` dans ce bloc, la clé est RSA-2048. S'il est à `0x300`, elle est RSA-3072.
3. Le module de la clé se trouve juste avant le nombre magique, en big-endian. L'exposant est 65537.
4. Vérifiez la signature au début de `FsCodeInfo` avec RSA-PSS et SHA-256 sur le hash stocké à `0x180`. **Cette valeur est déjà le hash** : ne la hachez pas une seconde fois.

Cela a été vérifié avec un vrai jeu Switch 2 (RSA-3072, sel de 32 octets). RSA-2048 reste à tester avec des données réelles.

## Tester votre implémentation

- Passez les fichiers que vous générez dans [oxp-verify](https://github.com/OunceGang/oxp-verify).
- Couvrez les cas T1 à T11 (16).
- Empaquetez le même contenu avec deux niveaux de compression : l'identité doit être la même (22).
