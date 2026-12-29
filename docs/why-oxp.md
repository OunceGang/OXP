# Why OXP

## The problem

NUP describes a game as `exefs` plus `romfs`. That is simple, but it leaves out part of what the console uses:

1. **The boot logo is lost.** NUP has no defined place for `NintendoLogo.png` and `StartupMovie.gif`. Anyone rebuilding the game from the file ends up without that animation.
2. **The code signature is not stored.** To use the game later, you have to borrow the signature of another installed game, the "donor".
3. **Switch 2 Editions do not fit.** They have two programs, and a NUP allows a single base game. KaiDump stores only the Switch 1 version.
4. **The specification has gaps.** Updates are ambiguous, and the metadata numbering differs between the document and the reference tool.

NUP could have been extended, but existing files do not contain the missing data: the games would have to be dumped again anyway. That is why OXP is a new format.

## The idea

**Describe the game the way the console does**, in layers:

```text
package → programs → sections → blocks
```

Every real part of the game has its own section type. If another one is needed later, a new type is added without changing the rest.

## Design decisions

### A single file, with direct access

Everything goes in one `.oxp`, but you don't have to decompress all of it to read one part. Each section is divided into independent blocks of 16 KiB to 8 MiB, and its table says where each one is.

### zstd compression

It decompresses quickly and is available in many languages. The savings depend on the game, because many already ship compressed data: the first real dump shrank by about 8.5%.

### SHA-256 at every level

The header protects the tables, each block table holds the hash of its blocks, and each section has its own. This shows **what** is damaged, not just that something failed. SHA-256 was chosen because the existing tools already use it, so it adds no dependencies.

### Hash before decompressing

Each block's hash is computed over the stored bytes. The reader discards a damaged block before handing it to the decompressor.

### It can be written in one pass

The console has little memory and games take many gigabytes. The number of blocks is known in advance, so the writer reserves space for the tables, writes the data and fills them in at the end.

### Tables before data

A reader learns the full contents by reading only the start of the file. There is a copy of the index at the end in case the first one is damaged.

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

## What does not change

- Storing the signature does **not** give access to online play or prevent a ban.
- A valid `.oxp` is intact, but that **does not guarantee that the game will start**. It needs a tool that loads it, and today none that we know of reads OXP.
- OXP rebuilds the game's files, not a byte-for-byte copy of the original partition.
- A `.nup` cannot be converted directly. It can be extracted and packaged again, but the data it never stored will still be missing.
