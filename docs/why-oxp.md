# Why OXP

**English** · [Español](../i18n/es/why-oxp.md) · [Français](../i18n/fr/why-oxp.md) · [Italiano](../i18n/it/why-oxp.md) · [Deutsch](../i18n/de/why-oxp.md) · [Português (Brasil)](../i18n/pt-BR/why-oxp.md) · [简体中文](../i18n/zh-CN/why-oxp.md) · [Русский](../i18n/ru/why-oxp.md)

## The problem

NUP describes a game as `exefs` plus `romfs`. That is simple and has worked well for loading games, but it leaves out part of what the console uses:

1. **The boot logo is lost.** NUP has no defined place for `NintendoLogo.png` and `StartupMovie.gif`. Anyone rebuilding the game from the file ends up without that animation.
2. **The code signature is not stored.** To put the game on the HOME menu later, a tool has to borrow the signature of another installed game, the "donor", and not every donor works for every game.
3. **Switch 2 Editions do not fit.** They have two programs, but a NUP holds a single base game. KaiDump stores only the Switch 1 version, and other dumps put the second program in a folder by convention.
4. **The specification has gaps.** Updates are ambiguous, and the metadata numbering differs between the document and the reference tool.

NUP could have been extended, but existing files do not contain the missing data: the games would have to be dumped again anyway. That is why OXP is a new format.

## The idea

**Describe the game the way the console does**, in layers:

```text
package → programs → sections → blocks
```

Every real part of the game has its own section type. If another one is needed later, a new type is added without changing the rest.

## OXP compared with NUP

The NUP column describes the files that KaiDump writes and SeedSwap reads.

### What gets preserved

| | NUP | OXP |
| :--- | :--- | :--- |
| Code, data and `control.nacp` | Yes | Yes |
| Titles and icons in every language | Yes | Yes |
| DLC in the same file | Yes | Yes |
| Boot logo | No defined place | Logo section |
| Manual and legal information | No defined place | Manual and Legal sections |
| Code signature | Not stored | Signature section, next to its `main.npdm` |
| Why something is missing | Not recorded | The signature declares its state and the reason |
| Both programs of a Switch 2 Edition | By folder convention, if at all | Programs A and B, assigned by index |

### Integrity

| | NUP | OXP |
| :--- | :--- | :--- |
| Data | One SHA-256 per file | One SHA-256 per block, plus one per section |
| Tables | SHA-256 of the file table | SHA-256 of each main table and of the header itself |
| A damaged byte in a 5 GiB file | The whole file is suspect | One block is; KaiDump uses blocks of 256 KiB |
| Damaged index | No second copy | A copy at the end of the file |
| Partial recovery | Not defined | Salvage mode, which reports the affected files |

### Size and access

| | NUP | OXP |
| :--- | :--- | :--- |
| Compression | Optional, per file: zstd or LZ4. KaiDump writes it uncompressed | zstd in blocks. KaiDump always compresses the game's files |
| Many small files | Each one is compressed on its own | Neighbouring files share a block, so they compress together |
| Reading part of a zstd file | Decompress from the start of the file | Decompress only the blocks needed |
| Repeated data | Data is located per file | Identical blocks can be stored once, even across programs and DLC |

### Consistency between tools

| | NUP | OXP |
| :--- | :--- | :--- |
| File order | Up to each tool | Fixed: sorted by path |
| Identifying the same game | KaiDump derives an ID from the Title ID, version and type, not from the content | An identity computed from the content |
| Telling whether a file is valid | Depends on each reader | A fixed verification order, test cases and a [verifier](https://github.com/OunceGang/oxp-verify) |

### Where NUP is still ahead

- **Support.** Tools that load `.nup` files already exist. None that we know of loads `.oxp` files yet.
- **Simplicity.** A file tree is easier to implement than sections and blocks.
- **LZ4.** It usually decompresses faster than zstd, at the cost of larger files.
- **Empty folders.** NUP can represent them; OXP does not keep them.

If you only want to play today, NUP is the practical choice. OXP is meant to preserve the complete game and to be a better base for future tools.

## Design decisions

### A single file, with direct access

Everything goes in one `.oxp`, but you don't have to decompress all of it to read one part. Each section is divided into independent blocks of 16 KiB to 8 MiB, and its table says where each one is.

### zstd compression

It decompresses quickly and is available in many languages. The savings depend on the game, because many already ship compressed data: the first real dump shrank by about 8.5%.

There is only one compression method on purpose. Every additional one is something else that every reader has to support.

### SHA-256 at every level

The header protects the main tables, each block table holds the hash of its blocks, and each section has its own. This shows **what** is damaged, not just that something failed. SHA-256 was chosen because the existing tools already use it.

### Hash before decompressing

Each block's hash is computed over the stored bytes. The reader discards a damaged block before handing it to the decompressor.

### It can be written in one pass

The console has little memory and games take many gigabytes. The number of blocks is known in advance, so the writer reserves space for the tables, writes the data and fills them in at the end.

### Tables before data

A reader can see how the package is organized by reading only the start of the file. There is a copy of the section index at the end in case the first one is damaged.

### Programs A and B by index

In a Switch 2 Edition, A is the program with index 0 and B the one with index 1, according to the game's metadata. It is not guessed from the name or the content. They are expected to be the Switch 1 and Switch 2 programs, but that still has to be confirmed with a real dump.

### Languages are open

The name the game itself uses is stored. A new language can be carried even if no tool knows it.

### The signature declares its state

The package says whether the signature is verified, present but unverified, or unavailable, and in that last case why. A missing signature never goes unnoticed.

### Same identity across tools

Two people who dump the same version of the same game should get the same identity, even if they use a different compression level or could not read the logo. To make that work:

- files are always stored sorted by path;
- the identity uses only each program's type, Title ID, version, code, data and control.

## Limits

- A valid `.oxp` is intact, but that **does not guarantee that the game will start**. It needs a tool that loads it.
- OXP rebuilds the game's files, not a byte-for-byte copy of the original partition.
- A `.nup` cannot be converted directly. It can be extracted and packaged again, but the data it never stored will still be missing.
