# OXP: Ounce eXtended Package

**English** · [Español](i18n/es/README.md) · [Français](i18n/fr/README.md) · [Italiano](i18n/it/README.md) · [Deutsch](i18n/de/README.md) · [Português (Brasil)](i18n/pt-BR/README.md) · [简体中文](i18n/zh-CN/README.md) · [Русский](i18n/ru/README.md)

OXP is a file format that stores a complete dump of a Switch or Switch 2 game in **a single `.oxp` file**: game, DLC, languages, logo, manual and signature. The data is compressed, and every part of it can be verified.

It replaces NUP. Earlier drafts were called NEP.

> **Status: 0.6 draft.** The format can still change without staying compatible.

## Why it exists

NUP describes a game as two folders, `exefs` and `romfs`, but the console works with more than that. OXP describes a game the way the console does:

| | NUP | OXP |
| :--- | :--- | :--- |
| Boot logo | No defined place | Its own section |
| Manual and legal information | No defined place | Their own sections |
| Code signature | Not stored | Stored next to `main.npdm`, with its state declared |
| Switch 2 Edition | One base game per file | Both programs, A and B |
| Damage detection | Per file | Per block, so you know exactly what is affected |
| Compression | Per file and optional; KaiDump does not use it | zstd, in blocks that can be read independently |
| Repeated data | Located per file | Identical blocks can be stored only once |
| Damaged index | No second copy | A copy at the end of the file |
| Same game, different tools | File order is up to each tool | Fixed order and a content-based identity |

NUP is still ahead in one important way: tools that load it already exist. The full comparison, including where NUP is better, is in [Why OXP](docs/why-oxp.md).

## What is inside an `.oxp`

```text
Header
Program table         game, update, DLC, or an A/B pair
Language table
Section index         Code, Data, Control, Logo, Manual, Legal, signature, languages
Block tables          position, size and SHA-256 of every block
Data                  independent zstd blocks
Copy of the index     for recovery if the first one is damaged
```

## Verify a file

The verifier has its own repository, [oxp-verify](https://github.com/OunceGang/oxp-verify), linked here under `tools/`. You need Node 22.15 or later; it has no other dependencies.

```bash
git clone --recurse-submodules https://github.com/OunceGang/OXP.git
cd OXP
node tools/oxp-verify/oxp-verify.mjs game.oxp
```

If you already cloned this repository and `tools/oxp-verify` is empty, run `git submodule update --init`.

It ends with `VALID` or `INVALID` and, if there is damage, lists the affected files.

## Documentation

| Document | What it is for |
| :--- | :--- |
| [Why OXP](docs/why-oxp.md) | Reasons, comparison with NUP, design decisions and limits |
| [Inside an OXP file](docs/structure.md) | A tour of the format, without reading the whole specification |
| [Implementing OXP](docs/implementing.md) | A guide to writing or reading `.oxp` files |
| [Specification](SPEC.md) | The normative reference, byte by byte |
| [Changelog](CHANGELOG.md) | Version history |
| [Contributing](CONTRIBUTING.md) | Proposing changes, tests and dumps |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) | The verifier: usage, results and what it does not check |

## Tool support

| Tool | Writes OXP | Reads OXP |
| :--- | :--- | :--- |
| KaiDump (development version) | Yes | No |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) | No | Yes, only to verify |

A real dump of a Switch 2 game (75,238 data files) takes 7.83 GiB, down from about 8.56 GiB uncompressed, and passes every check. It was made before the format was renamed and then converted to OXP, which only changes the header.

## What OXP does not do

- It is not an installation format: the console cannot open an `.oxp` directly.
- It does not store tickets, cartridge certificates or console keys.

This repository contains only documentation and a link to the verifier. It does not include games, keys or firmware, and they are not accepted here.

## License

OXP is a public and free specification. Everything in this repository, including the specification and the guides, is under the [MIT license](LICENSE): anyone can use, implement, modify and share it, for any purpose.

Please use the name OXP and the `.oxp` extension only for files and tools that follow the [specification](SPEC.md). If you change the format in an incompatible way, give it another name and another magic, so that nobody mistakes one for the other. This is a request, not an extra license condition.
