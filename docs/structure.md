# Inside an OXP file

**English** · [Español](../i18n/es/structure.md) · [Français](../i18n/fr/structure.md) · [Italiano](../i18n/it/structure.md) · [Deutsch](../i18n/de/structure.md) · [Português (Brasil)](../i18n/pt-BR/structure.md) · [简体中文](../i18n/zh-CN/structure.md) · [Русский](../i18n/ru/structure.md)

This document is an introduction. If anything differs from the [specification](../SPEC.md), the specification wins.

All numbers are little-endian, and every region starts at a multiple of 16 bytes.

## The regions

| Order | Region | Content |
| :--- | :--- | :--- |
| 1 | Header | 228 bytes: magic `OXP\0`, version, position and hash of the tables |
| 2 | Program table | 48 bytes per program |
| 3 | Language table | A value and a name per language |
| 4 | Section index | 112 bytes per section |
| 5 | Block tables | 48 bytes per block |
| 6 | Data | The blocks |
| 7 | Copy of the index | Identical to region 4 |

## Programs

| Type | Meaning |
| :--- | :--- |
| `0x01` | Base game |
| `0x02` | Update packaged separately |
| `0x03` | DLC |
| `0x04` | Program A of a Switch 2 Edition (index 0) |
| `0x05` | Program B of a Switch 2 Edition (index 1) |

A package holds one base game, one A/B pair, or only updates and DLC. In the first two cases it can also hold updates and DLC.

If the update is already merged into the game, the package contains a single base program with the update's version.

## Sections

| Type | Name | Content |
| :--- | :--- | :--- |
| `0x0001` | Code | ExeFS files |
| `0x0002` | Data | RomFS files |
| `0x0003` | Control | `control.nacp` |
| `0x0004` | Logo | Boot logo and animation |
| `0x0005` | Manual | Digital manual |
| `0x0006` | Legal | Legal information |
| `0x0009` | Signature | `FsCodeInfo` followed by `main.npdm` |
| `0x000A` | Signature state | State of the signature and reason |
| `0x000B` | Language | Title, publisher and icon for one language |
| `0x0010` | Reference | Points to another section |

What each program holds:

| | Base, A and B | Update | DLC |
| :--- | :--- | :--- | :--- |
| Code and Control | Required | Optional | No |
| Data | Optional | Optional | Its content |
| Signature state | Required | If it has Code | No |
| Signature | If there is a signature | If there is a signature | No |

## Files inside a section

Code, Data, Logo, Manual and Legal store a small file system:

```text
number of files
one 24-byte entry per file     name, position and size
all names, one after another
all data, one after another
```

Files are sorted by path, byte by byte, with no gaps. Empty directories are not preserved.

## Blocks

The content of each section is cut into blocks of the same size; the last one can be shorter. Each block is compressed separately, and its table entry stores its position, size and SHA-256.

If two blocks are identical, the writer can store only one and point both entries to it. That is why a reader must always use the block table and never assume that a section is one continuous range.

**Example.** With 256 KiB blocks, to read byte 1,000,000 of a section:

1. The block is `1000000 / 262144`, that is, block 3 (counting from 0).
2. Read entry 3 of its table and load those bytes.
3. Check the SHA-256 and decompress.
4. The byte you want is byte `1000000 - 3 × 262144 = 213568` of the block.

## Chain of trust

```text
header hash
├── program table hash
├── language table hash
└── section index hash
    └── hash of each section, uncompressed

block table
└── hash of each block, as stored
```

Block tables have no hash of their own. An error in one is detected because the block does not match its hash, or the section does not match its own. Reserved fields are the exception: a change in them does not affect the content and does not cause rejection.

These hashes detect damage, not forgery: whoever modifies a package can recompute them.
