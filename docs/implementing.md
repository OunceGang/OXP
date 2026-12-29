# Implementing OXP

**English** · [Español](../i18n/es/implementing.md) · [Français](../i18n/fr/implementing.md) · [Italiano](../i18n/it/implementing.md) · [Deutsch](../i18n/de/implementing.md) · [Português (Brasil)](../i18n/pt-BR/implementing.md) · [简体中文](../i18n/zh-CN/implementing.md) · [Русский](../i18n/ru/implementing.md)

A practical guide. The normative reference is [SPEC.md](../SPEC.md); the relevant section is given in parentheses.

## Writing

1. **Gather the programs.** The base goes first. In a Switch 2 Edition, A goes first and then B, according to the program index in the metadata (4.1.1).
2. **Prepare the sections.** Sort files by their full UTF-8 path, comparing unsigned bytes (8.2).
3. **Compute the positions.** Number of blocks = size ÷ block size, rounded up (12.2).
4. **Reserve** the header and the tables with zeros, so that an unfinished file never looks valid.
5. **Write the data.** Compress each block as an independent zstd frame, compute the SHA-256 of the stored bytes and fill in its entry. At the same time, compute the hash of the uncompressed section.
6. **Write the copy of the index** at the end, with the final sizes and hashes.
7. **Go back to the start** and write the tables and the header. Its hash is computed last, with its own field set to zero (6).

### Easy mistakes

- Sorting by folder instead of by full path. `a-b` goes before `a/b`, because `-` is lower than `/`.
- Giving an empty file a non-zero offset.
- Declaring the signature as `0x00` without verifying it. If it was only copied, the state is `0x02` (8.1).
- Adding Code, Control or a signature to a DLC.
- Using the console's language code as the raw value. It is the position in the `control.nacp` title table (9.1).
- Forgetting that FAT32 does not allow files over 4 GiB.

## Reading

Follow this order and stop at the first failure in steps 1 to 5 (10):

1. Magic and version. While the major version is 0, reject minor versions you do not support.
2. Header hash.
3. Bounds and overlaps. Check every offset **before** allocating memory.
4. Table hashes. If the index fails, try the copy at the end.
5. References. Reject broken ones, cycles and chains of more than 8.
6. Hash of each block, before decompressing it.
7. Hash of each section.

### Security

Treat the file as untrusted data:

- Limit zstd's output to the expected block size, and its window to 8 MiB.
- Reject paths that start with `/` or contain a `..` component. On Windows, also check for backslashes and drive letters.
- Use 64-bit integers and watch for overflow when adding.

### Salvage mode

It is optional and off by default. It replaces damaged blocks with zeros and reports the affected files. Never present them as intact (12.5).

## Verifying the signature

1. In `main.npdm`, read the offset of the ACID block, at `0x78`.
2. If the magic `ACID` is at `0x200` inside that block, the key is RSA-2048. If it is at `0x300`, it is RSA-3072.
3. The key modulus is right before the magic, in big-endian. The exponent is 65537.
4. Check the signature at the start of `FsCodeInfo` with RSA-PSS and SHA-256 over the hash stored at `0x180`. **That value is already the hash**: do not hash it again.

This has been checked with a real Switch 2 game (RSA-3072, 32-byte salt). RSA-2048 has yet to be tested with real data.

## Testing your implementation

- Run the files you generate through [oxp-verify](https://github.com/OunceGang/oxp-verify).
- Cover cases T1 to T11 (16).
- Package the same content with two compression levels: the identity must be the same (22).
