# OXP: Ounce eXtended Package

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
| Compression | KaiDump writes them uncompressed | zstd, in blocks |
| Repeated data | — | Can be stored only once |

The full explanation is in [Why OXP](docs/why-oxp.md).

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

You need Node 22.15 or later. There is nothing else to install.

```bash
node tools/oxp-verify.mjs game.oxp
```

It ends with `VALID` or `INVALID` and, if there is damage, lists the affected files. See [The verifier](docs/verifier.md) for details.

## Documentation

| Document | What it is for |
| :--- | :--- |
| [Why OXP](docs/why-oxp.md) | Reasons, design decisions and limits |
| [Inside an OXP file](docs/structure.md) | A tour of the format, without reading the whole specification |
| [Implementing OXP](docs/implementing.md) | A guide to writing or reading `.oxp` files |
| [The verifier](docs/verifier.md) | Usage, results and what it does not check |
| [Specification](SPEC.md) | The normative reference, byte by byte |
| [Changelog](CHANGELOG.md) | Version history |
| [Contributing](CONTRIBUTING.md) | Proposing changes, tests and dumps |

## Tool support

| Tool | Writes OXP | Reads OXP |
| :--- | :--- | :--- |
| KaiDump (development version) | Yes | No |
| `oxp-verify.mjs` | No | Yes, only to verify |

A real dump of a Switch 2 game (75,238 data files) takes 7.83 GiB, down from about 8.56 GiB uncompressed, and passes every check. It was made before the format was renamed and then converted to OXP, which only changes the header.

## What OXP does not do

- It is not an installation format: the console cannot open an `.oxp` directly.
- It does not give access to online play or prevent a ban.
- It does not store tickets, cartridge certificates or console keys.

This repository contains only documentation and tools. It does not include games, keys or firmware, and they are not accepted here.

## License

OXP is a public and free specification. Everything in this repository, including the specification, the guides and the verifier, is under the [MIT license](LICENSE): anyone can use, implement, modify and share it, for any purpose.

Please use the name OXP and the `.oxp` extension only for files and tools that follow the [specification](SPEC.md). If you change the format in an incompatible way, give it another name and another magic, so that nobody mistakes one for the other. This is a request, not an extra license condition.
