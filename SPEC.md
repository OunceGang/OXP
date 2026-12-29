# OXP — Ounce eXtended Package

**Format specification, version 0.6 (working draft)**

Replaces NUP as a packaging format for game content.

> This document is normative. For an introduction, start with the [README](README.md) or [Inside an OXP file](docs/structure.md).

## Contents

- [0. Document status](#0-document-status)
- [1. Scope](#1-scope)
- [2. Conventions](#2-conventions)
- [3. File structure](#3-file-structure)
- [4. Data model](#4-data-model)
- [5. File regions](#5-file-regions)
- [6. Header](#6-header)
- [7. Program composition rules](#7-program-composition-rules)
- [8. Section type registry](#8-section-type-registry)
- [9. Language model](#9-language-model)
- [10. Verification order](#10-verification-order)
- [11. Signature block](#11-signature-block)
- [12. Compression, blocks and deduplication](#12-compression-blocks-and-deduplication)
- [13. Cross-references](#13-cross-references)
- [14. Conformance validator](#14-conformance-validator)
- [15. Version governance](#15-version-governance)
- [16. Test vectors](#16-test-vectors)
- [17. Security considerations](#17-security-considerations)
- [18. Compatibility with NUP](#18-compatibility-with-nup)
- [19. Extensibility](#19-extensibility)
- [20. Reference implementation](#20-reference-implementation)
- [21. License and rights](#21-license-and-rights)
- [22. Package identity](#22-package-identity)
- [23. Change history](#23-change-history)

## 0. Document status

Working draft. It defines the container structure, the program and section model, zstd block compression, deduplication, cryptographic integrity and version governance.

The key words "MUST", "MUST NOT", "REQUIRED", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in RFC 2119.

## 1. Scope

OXP is a single-file format (.oxp) that packages one or more programs (base, update, DLC) with their metadata, localized resources and integrity signatures. It does not define transport mechanisms or network encryption; it operates only on local storage or memory buffers.

## 2. Conventions

- All integer fields are little-endian unless explicitly stated otherwise.
- Offsets are absolute from the start of the file (byte 0) unless described as "relative to" something else.
- Cryptographic hashes use SHA-256.
- Compression uses zstd.
- Every region starts at an offset that is a multiple of 16 bytes; the padding in between MUST be zero. The data region MAY also contain zero padding between blocks.

## 3. File structure

An .oxp file consists of the following logical regions, which MUST appear in this physical order:

1. Header.
2. Program table.
3. Language table.
4. Primary section index.
5. Block tables.
6. Section data.
7. Duplicate section index (at the end, to allow one-pass writing).

## 4. Data model

### 4.1 Programs

A package contains one or more programs. Each program has a type (base, update, dlc, or the specific A/B types of a Switch 2 Edition), a Title ID, a version and, optionally, the Title ID of the parent it updates or extends. Section 4.1.1 defines the binary format of each record.

#### 4.1.1 Binary program record

The program table contains exactly the number of records given by header field 0x10. Each record is 0x30 (48) bytes:

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 1 | Program type (see the table of values below). |
| 0x01 | 1 | Reserved (must be zero). |
| 0x02 | 2 | Main language index (u16). 0xFFFF if the program declares no main language. The writer MUST choose the first language with a non-empty title, in the order of the control.nacp title table. |
| 0x04 | 4 | Index of the parent program in this table (u32); 0xFFFFFFFF if it has no parent or the parent is not in the package. If the parent is an A/B pair, this is 0 (program A). |
| 0x08 | 8 | Title ID (u64). |
| 0x10 | 4 | Version (u32). |
| 0x14 | 4 | Reserved (must be zero). |
| 0x18 | 8 | Parent Title ID (u64); zero if not applicable. |
| 0x20 | 4 | Minimum parent version (u32); zero if not applicable. |
| 0x24 | 12 | Reserved (must be zero). |

Program type values (field 0x00):

| Value | Meaning |
| :--- | :--- |
| 0x01 | base |
| 0x02 | update |
| 0x03 | dlc |
| 0x04 | S2E program A = program index 0 (base program). Corresponds to the Switch 1 program. |
| 0x05 | S2E program B = program index 1. Corresponds to the Switch 2 program. |

Rule: a tool MUST assign A/B from the actual program index in the content meta (index 0 → A, index 1 → B), not from heuristics or from the content.

A title with several programs that is not a Switch 2 Edition (a compilation, for example) is not represented as an A/B pair: in this version the writer packages only its program with index 0, as type base.

Note (non-normative): the mapping A = Switch 1 / B = Switch 2 matches the SeedSwap code, which identifies the Switch 2 program of a Switch 2 Edition by a program index greater than zero and a Program ID with the 0x04 prefix (e.g. 0x04…001 for index 1), while the application keeps the 0x01 prefix. It has yet to be checked against the content meta of a real dump. The normative part is the program index, which does not depend on that check.

Sections refer to their program by its index in this table (field 0x04 of the section record); no additional program identifier is needed.

Table order: in a package with a base program, index 0 MUST be the base. In an A/B pair, index 0 MUST be program A and index 1 program B, both with the same Title ID, which is that of the application (0x01 prefix) and not each program's own Program ID; the latter is recorded in its main.npdm. In an orphan package, index 0 is the update or the DLC.

### 4.2 Sections

Each program is divided into typed sections (code, data, control, language, signature, etc.). Sections contain the actual data, divided into blocks.

## 5. File regions

| Region | Description |
| :--- | :--- |
| 0 | Header. Contains the magic, the version and pointers to the other regions. |
| 1 | Program table. Its offset and size are defined in the header. |
| 2 | Language table. Its offset, size and hash are defined in the header. |
| 3 | Primary section index. Its offset, record count and hash are defined in the header. |
| 4 | Block tables. Their location is defined in each section record (field 0x28). |
| 5 | Section data. Located through the block tables. |
| 6 | Duplicate section index. Its offset, size and hash are defined in the header. Physically located at the end of the file. |

## 6. Header

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 4 | Magic: OXP\0 (0x0050584F). |
| 0x04 | 2 | Major format version. Version 0.6 writes 0. |
| 0x06 | 2 | Minor format version. Version 0.6 writes 6. |
| 0x08 | 8 | Absolute offset of the program table. |
| 0x10 | 4 | Total number of programs. |
| 0x14 | 8 | Absolute offset of the primary section index. |
| 0x1C | 4 | Total number of sections in the primary index. |
| 0x20 | 8 | Total file size in bytes. |
| 0x28 | 8 | Absolute offset of the duplicate section index (at the end of the file). |
| 0x30 | 4 | Size in bytes of the duplicate section index. |
| 0x34 | 32 | SHA-256 hash of the section index. The same for the primary and the duplicate, since they are exact copies. |
| 0x54 | 8 | Absolute offset of the language table. |
| 0x5C | 4 | Size in bytes of the language table. |
| 0x60 | 32 | SHA-256 hash of the language table. |
| 0x80 | 32 | SHA-256 hash of the program table. |
| 0xA0 | 36 | Reserved (must be zero). Padding up to 0xC4. |
| 0xC4 | 32 | Global SHA-256 hash of the header. Note: this hash is computed over all header bytes (0x00 to 0xE3), with these 32 bytes (0xC4 to 0xE3) temporarily set to zero during the computation. |

Total header size: 0xE4 (228) bytes.

### 6.1 Duplicate index

The duplicate index is an exact copy of the primary section index. It is physically located at the end of the file.

Field 0x30 MUST equal the number of sections (0x1C) × 0x70, and the duplicate index MUST end exactly at the last byte of the file (0x28 + 0x30 = 0x20, using the values of those fields).

The writer emits the regions in order (provisional header, program table, language table, primary index and block tables with their space reserved, data and, finally, the duplicate index) and streams the data in a single pass. Because the block tables precede the data but depend on it, the writer reserves their space (the number of blocks is known in advance from the size and the exponent) and fills in each entry as it compresses the block. When it is done, the writer finalizes: the block tables, the primary index records (section offsets, sizes and hashes), the duplicate index and header fields 0x20 (total size), 0x28/0x30/0x34 (duplicate index and section index), 0x60 (language table), 0x80 (program table) and 0xC4 (global hash).

The integrity of the section index is guaranteed by the hash in field 0x34, which is in turn covered by the global header hash. That hash applies equally to the primary and the duplicate, since they are identical. The reader MUST verify the primary index against 0x34. If that verification fails, it MAY use the duplicate as a recovery copy, also validating it against 0x34.

The duplicate index backs up only the section index. The program table is protected by its hash (header field 0x80) and the language table by its own (field 0x60).

### 6.2 Section record

Each entry in the section index is exactly 0x70 (112) bytes.

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 2 | Section type (u16). See section 8. |
| 0x02 | 2 | Flags (u16). Bit 0: codec (0 = plain, 1 = zstd). Bit 1: access mode (0 = random, 1 = sequential); this is an informative hint and does not change how the data is interpreted. Bits 2–15: reserved (must be zero). |
| 0x04 | 4 | Index of the program it belongs to (u32). |
| 0x08 | 4 | Section identifier (u32). Unique within the program. It is the target of cross-references (type 0x0010). |
| 0x0C | 2 | Language index in the language table (u16). 0xFFFF if the section has no language (e.g. code or signature). |
| 0x0E | 2 | Reserved (must be zero). |
| 0x10 | 8 | Absolute offset of the section data. Informative (see section 12.6). |
| 0x18 | 8 | Total uncompressed size. |
| 0x20 | 8 | Total stored size (compressed if the codec is zstd). Informative (see section 12.6). |
| 0x28 | 4 | Absolute offset of this section's block table. |
| 0x2C | 4 | Number of blocks (u32). |
| 0x30 | 1 | Block size exponent (size = 1 << exponent). Allowed range: 14 to 23 (see section 12.2). |
| 0x31 | 7 | Reserved (must be zero). |
| 0x38 | 32 | Logical SHA-256 hash of the section (computed over the concatenated uncompressed content). |
| 0x58 | 24 | Reserved (must be zero). |

Note: a section is uniquely identified by the tuple (type + program index + language index + section identifier). The extraction path is implied by the type, so no separate path table is needed; language variants are distinguished by field 0x0C.

## 7. Program composition rules

An .oxp package MUST contain exactly one base program, one Switch 2 Edition A/B pair (program A and program B, with the same Title ID and two program indices), or only update/DLC programs (orphan package). In the first two cases it MAY also contain update and DLC programs. The base + update combination is independent of the A/B pair and is expressed through the program types and the parent Title ID.

If a program declares a parent Title ID, that parent SHOULD be present in the same package or be resolvable externally.

An update already merged into its game is not an update program: it is packaged as a single base program (or A/B pair) whose version is that of the update. The update type is reserved for updates packaged separately.

In an A/B pair, both programs declare the same version, which is that of the title.

An update program packaged separately contains complete sections, not differences: each section present entirely replaces the parent's section of the same type (and, for language sections, of the same language), and absent sections are inherited from the parent.

## 8. Section type registry

| Value | Name | Cardinality | Description |
| :--- | :--- | :--- | :--- |
| 0x0001 | Code (ExeFS) | 1 in base, A and B; 0..1 in update; not applicable in DLC | Executable binaries of the program. |
| 0x0002 | Data (RomFS) | 0..1 | Data file system. Optional if the title has no base RomFS. |
| 0x0003 | Control (NACP) | 1 in base, A and B; 0..1 in update; not applicable in DLC | Control metadata and configuration of the title. |
| 0x0004 | Logo | 0..1 | Boot logo resources (e.g. NintendoLogo.png and StartupMovie.gif). The files are stored as they are, without reinterpretation, inside a file system payload (see section 8.2). A program without a 0x0004 section is interpreted as having "no logo"; no additional field is needed. The tool SHOULD notify the user of this condition. |
| 0x0005 | Manual | 0..1 | Digital documentation of the title. |
| 0x0006 | Legal | 0..1 | Legal information and licenses. |
| 0x0009 | Signature | 1 in every program with a Code section when the signature state (0x000A) is 0x00 or 0x02; absent if it is 0x01; not applicable in DLC | Content signature block: FsCodeInfo structure followed by main.npdm (see section 11). |
| 0x000A | Signature state | 1 in every program with a Code section (base, A, B and update with code); not applicable in DLC | Signature state declaration: 2 bytes, state and reason (see section 8.1). If the state is 0x00 or 0x02 (signature present), section 0x0009 MUST exist and be paired with section 0x0001 of the same program. |
| 0x000B | Language | 0..N | Language pack: title, publisher and icon for a specific language. The language is given by the language index of the section record (field 0x0C). At most one section per language and program. |
| 0x0010 | Reference | 0..N | Cross-reference to another section. Its content is 8 bytes: target program index and target section identifier (field 0x08 of the target record). See section 13. |

Governance rule: a public type is never reassigned; changing its meaning requires a new type. Adding a known type does not change the format version. Changing the binary layout does, and requires a major version increment.

DLC composition rule: a DLC consists of the Data section (0x0002) and, optionally, localized resources; it has no Code, Control or signature sections, because it has no executable program and no main.npdm.

### 8.1 Content of the Signature state section (0x000A)

The content is exactly 2 bytes:

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 1 | State: 0x00 present and verified by the writer (see section 11), 0x01 unavailable, 0x02 present but unverified. |
| 0x01 | 1 | Reason, applicable only if the state is 0x01: 0x00 none, 0x01 not provided by the source, 0x02 partial or damaged read, 0x03 unsupported by the tool, 0x04 other. If the state is not 0x01, it MUST be 0x00. |

### 8.2 File system payload

Sections whose content is a set of files (Code, Data, Logo, Manual, Legal) encode their logical content as a file system payload: a header, an entry table, a name area and a data area, in that order. All offsets are relative to the start of the payload (the uncompressed content of the section).

Header (8 bytes):

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 4 | Number of files (u32). |
| 0x04 | 4 | Reserved (zero). |

It is followed by one entry per file (24 bytes each):

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 4 | Offset of the name in the name area (u32). |
| 0x04 | 2 | Length of the name (u16). |
| 0x06 | 2 | Reserved (zero). |
| 0x08 | 8 | Offset of the file data in the payload (u64). |
| 0x10 | 8 | File size (u64). |

The entries are followed by the name area (concatenated UTF-8 paths) and then the data area (concatenated file bytes). Paths are relative to the root of the section, use "/" as the separator, do not start with "/" and do not contain ".." components. Each path MUST be unique within the payload. Empty directories are not preserved. A zero-size file has a data offset of zero.

Canonical payload order: entries MUST be in ascending path order, comparing the full UTF-8 path byte by byte, unsigned and case-sensitive; if one path is a prefix of another, the shorter one comes first. Names and data follow that same order, with no gaps, separators or terminators: the first name starts right after the entries, and the data right after the last name. The same file tree therefore always produces the same payload and the same logical hash.

This model rebuilds a working ExeFS/RomFS, but not necessarily one that is byte-for-byte identical to the original image (preserving the exact image is outside the scope of this version).

### 8.3 Content by section type

| Type | Content |
| :--- | :--- |
| 0x0001 Code | File system payload (8.2) with the ExeFS files (main, main.npdm, etc.). |
| 0x0002 Data | File system payload (8.2) with the full RomFS tree. |
| 0x0003 Control | The literal control.nacp (0x4000 bytes), without a wrapper. |
| 0x0004 Logo | File system payload (8.2) with the files of the logo partition (NintendoLogo.png, StartupMovie.gif and any other present). |
| 0x0005 Manual | File system payload (8.2) with the manual files. |
| 0x0006 Legal | File system payload (8.2) with the legal information files. |
| 0x000B Language | Own layout, defined in 8.4. |

Note on main.npdm: it appears both in the Code section payload and inside signature section 0x0009 (next to FsCodeInfo). Both copies MUST be identical. A 0x0010 reference cannot be used to avoid this copy, because it points to whole sections and not to files; storage is shared only if deduplication finds identical blocks.

### 8.4 Content of a Language section (0x000B)

The language is given by field 0x0C of the section record; only the localized resources are stored here. Layout:

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 2 | Title length (u16). |
| 0x02 | 2 | Publisher length (u16). |
| 0x04 | 4 | Icon length (u32). |
| 0x08 | n1 | Title, UTF-8. |
| 0x08+n1 | n2 | Publisher, UTF-8. |
| 0x08+n1+n2 | n3 | Icon, JPEG as stored by the console (not rescaled). |

Any of the three lengths MAY be zero if the game does not provide that resource for the language.

## 9. Language model

The language model is open. Localized resources (title, publisher, icon) are packaged in sections of type 0x000B (Language). Each language section has an associated index (field 0x0C of the section record), which the reader uses as a key to select the right language. If a section is not localizable (such as code or signatures), its language index MUST be 0xFFFF.

### 9.1 Language table

The language table is located at the offset and has the size given by header fields 0x54 and 0x5C. The SHA-256 hash of all its bytes is stored in field 0x60. Its entries are concatenated without padding; index 0x0C of each section record is the ordinal of the entry, starting at zero.

Each entry has the following structure:

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 2 | Raw language value (u16): position of the language, starting at zero, in the control.nacp title table; 0xFFFF if unknown. |
| 0x02 | 2 | Length of the UTF-8 label (u16), between 1 and 64 bytes. |
| 0x04 | n | UTF-8 label, copied byte by byte; n is the given length. |

The raw value is not the console's system language code: a reader that wants to compare them MUST convert it. The label is the name the game uses in its icon_&lt;Name>.dat files (e.g. AmericanEnglish); if it is not known, the writer uses nacp-N, where N is the raw value in decimal. The label is used for display. This way, a new language can be carried even if no tool knows it.

If no program has languages, the table is zero bytes long and field 0x60 contains the SHA-256 of empty input.

The table MUST NOT contain two entries with the same raw value and the same label. The order of the entries is free.

## 10. Verification order

The reader MUST verify integrity and structure in the following strict order:

1. Magic and header version.
2. Global header hash (with field 0xC4 set to zero for the computation).
3. Bounds and structure validation: all offsets and sizes MUST fall within the total file size; regions not expressly allowed to share data MUST NOT overlap (only deduplicated blocks may share data, see section 12.6). The bounds of the program, language, index and block tables MUST also be validated. The reader MUST check that each block table (field 0x28 + number of blocks [field 0x2C] × 0x30) ends within the first 4 GiB and before the data region.
4. Section index hash (field 0x34) applied to the primary index; program table hash (field 0x80); and language table hash (field 0x60). If the primary index does not match 0x34, the reader MAY validate the duplicate against the same field and use it; in that case it MUST repeat step 3 with the copy.
5. Cross-reference validation (type 0x0010): each target MUST exist and be resolvable. To read the target, the reader MUST first validate the hash of the single block of the reference section (see section 13). A broken reference, any cycle, or a chain of more than 8 references MUST cause rejection.
6. Hash of each individual block, computed over the block's stored bytes (compressed where applicable), before decompressing them.
7. Logical hash of each section, computed over the concatenated uncompressed content, once its blocks have been validated and decompressed.

## 11. Signature block

The section of type 0x0009 contains the signature block. Its binary structure is an FsCodeInfo header of 0x1A4 bytes immediately followed by the content of main.npdm.

Internal layout of FsCodeInfo (0x1A4 bytes):

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x000 | 0x180 | Signature area. The signature starts at 0x000: RSA-2048 takes 0x100 bytes and RSA-3072 takes 0x180. |
| 0x180 | 32 | SHA-256 hash of the signed part of the NCA header (its bytes 0x200 to 0x3FF, decrypted). |
| 0x1A0 | 1 | Signed flag (1 = signed). |
| 0x1A1 | 3 | Padding. |

The writer MUST copy the 0x1A4 bytes exactly as provided by the console, unmodified. With RSA-2048, bytes 0x100 to 0x17F are not part of the signature: the reader MUST ignore them when verifying it and MUST NOT reject the package because of their value.

The key size is determined from the main.npdm that follows FsCodeInfo, not from the content of the signature area. Field 0x78 of main.npdm (u32) gives the offset of the ACID block: if the magic "ACID" is at its byte 0x200, the key is RSA-2048; if it is at 0x300, it is RSA-3072. Anything else is an invalid main.npdm.

Verification (optional for the reader; mandatory for a writer that declares state 0x00): the signature is RSA-PSS with SHA-256 over the hash in field 0x180. The public key modulus is inside the ACID block, at offset 0x100 (RSA-2048, 0x100 bytes) or 0x180 (RSA-3072, 0x180 bytes). This check proves that FsCodeInfo and main.npdm belong together; it does not prove that the rest of the Code section is intact, which is covered by the package hashes.

Note (non-normative): this layout and this verification are the ones SeedSwap uses with games installed on the console. They have also been checked with the dump of a Switch 2 game that uses RSA-3072; RSA-2048 has yet to be checked with a real dump.

## 12. Compression, blocks and deduplication

### 12.1 Codec

Data can be stored uncompressed (codec 0) or compressed with zstd (codec 1), according to the section record flags (field 0x02, bit 0). The codec is set per section, not per block: in a zstd section, an incompressible block is stored using zstd's internal raw block mode, so no per-block flag is needed.

Each zstd block MUST be a single, complete and independent zstd frame, without a dictionary, and its uncompressed content MUST be exactly the size that corresponds to that block (see section 12.2). The compression level is free. With codec 0, the stored size MUST equal the uncompressed size.

### 12.2 Block size

The block size is uniform per section and is defined as 1 << exponent (field 0x30 of the section record).

The number of blocks is the uncompressed size divided by the block size, rounded up. All uncompressed blocks are exactly the block size, except the last one, which contains the remainder.

The exponent MUST be between 14 and 23, inclusive (16 KiB to 8 MiB). A reader MUST reject an exponent outside that range (see section 17).

If the goal is to run from the file, the exponent of sections 0x0001, 0x0002 and 0x0004 SHOULD NOT exceed 18 (256 KiB).

### 12.3 Block table

Each section points to a block table (field 0x28). Each entry defines the offset, compressed size and SHA-256 hash of the corresponding block. The SHA-256 hash of each entry is computed over the block's physical bytes as stored: over the compressed bytes if the codec is zstd, or over the uncompressed bytes if the codec is plain.

Each block table entry is exactly 0x30 (48) bytes:

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 8 | Absolute offset of the stored block (u64). It is absolute so that deduplication can point to a block of another section. |
| 0x08 | 4 | Stored size of the block (u32). |
| 0x0C | 4 | Reserved (must be zero). |
| 0x10 | 32 | SHA-256 hash of the stored bytes. |

All block tables MUST reside in the first 4 GiB of the file. The writer places them before the data region, between the section index and the data. Section data MAY be located beyond 4 GiB, since its blocks are referenced with 64-bit offsets.

Zero-size sections: they have zero blocks and a stored size of zero, and their block table pointer (field 0x28) is ignored. Their logical hash is the SHA-256 of empty input.

### 12.4 Per-block integrity

Each block is validated individually against its hash declared in the block table before it is decompressed or delivered. The hash therefore corresponds to the stored block, not to the decompressed result. Once the block has been validated and decompressed, the integrity of the logical content is covered by the section hash.

### 12.5 Salvage mode

Salvage mode allows the reader to skip individual blocks whose SHA-256 hash does not match the value declared in the block table, delivering the rest of the valid content without aborting the extraction and marking the resulting gap.

This mode is optional, MUST be off by default and tolerates only failures in steps 6 and 7 of section 10; a failure in steps 1 to 5 always causes rejection. Each skipped block is replaced with zeros of the same uncompressed size, to preserve the position of the rest, and the reader MUST report the affected sections and files and MUST NOT present them as intact.

### 12.6 Deduplication

If two blocks (even in different sections) have the same SHA-256 hash, the same stored size and the same codec, the writer MAY store the physical data only once and have both block table entries point to the same offset. The reader MUST treat them as identical copies with the same semantics. Hash equality for deduplication is determined over the block's stored bytes, including the compressed stream where applicable; blocks that share an offset MUST also share codec and physical representation.

Fields 0x10 and 0x20 of the section record are informative. The reader MUST locate the data of each section through its block table, not through field 0x10. The uncompressed size (field 0x18) is always the full logical size of the section. If the section's blocks are contiguous and in order, 0x10 is the offset of the first one and 0x20 the sum of their stored sizes, even if they share data with another section. If they are not, 0x10 and 0x20 describe only the physical range written by that section, which may be zero bytes long.

## 13. Cross-references

A section of type 0x0010 (Reference) logically links resources without physically duplicating them. Its content is exactly 8 bytes and is stored uncompressed (codec 0) in a single block:

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 4 | Target program index (u32). |
| 0x04 | 4 | Target section identifier (u32); corresponds to field 0x08 of its section record. |

A reference is equivalent to its program having the target section, with the same type, language and content, and counts as such for the cardinalities in section 8. The program MUST NOT also have its own section of the same type and language.

Field 0x0C of the reference's record MUST be 0xFFFF: the language comes from the target. The target MAY be another reference, within the limits of step 5 of section 10.

## 14. Conformance validator

Every reader implementation MUST include or support a validator that runs the verification order described in section 10 and rejects any file that breaks the mandatory rules ("MUST") of this specification, with one exception: non-zero reserved fields do not cause rejection (see section 19).

Besides accepting or rejecting, the validator returns a resolution state: complete or incomplete. A declared but absent parent Title ID does NOT cause rejection; the package is accepted with an incomplete resolution state.

## 15. Version governance

- Additive changes (new optional section types, new fields in reserved space) increment the minor version.
- Breaking changes (modifying existing structures, changing cryptographic algorithms) increment the major version.
- A reader MUST reject files with a major version higher than the one it supports. If the version is supported, it MUST ignore unknown section types without rejecting the file, and SHOULD report them.
- While the major version is 0, the format is a draft and two minor versions may be incompatible: the reader MUST reject minor versions it does not expressly support. For the same reason, the rules above on minor and major versions apply from 1.0 onwards.

## 16. Test vectors

The following synthetic packages are defined to validate implementations:

- T1: Minimal valid base package (1 program, with Code, Control and Signature state sections, the latter with state 0x01). Expected result: full acceptance.
- T2: Package with several languages (0x000B sections with different 0x0C indices). Expected result: correct resolution by language.
- T3: Package with deduplicated blocks. Expected result: identical extraction with no hash error.
- T4: Package with a corrupt block (hash mismatch). Expected result: failure in step 6 of section 10, or partial success if salvage mode is enabled (12.5).
- T5: Package with an altered header (invalid global hash). Expected result: immediate rejection in step 2 of section 10.
- T6: Orphan package (only Update/DLC, no base). Expected result: the validator MUST accept the package structurally, but report an incomplete resolution state if the declared parent is not present.
- T7: 0x0010 section pointing to a non-existent section identifier. Expected result: rejection due to a broken reference.
- T8: A/B pair with the same Title ID, accompanied by a DLC whose parent is index 0. Expected result: full acceptance and a complete resolution state.
- T9: Two 0x0010 sections pointing at each other. Expected result: rejection due to a cycle in step 5 of section 10.
- T10: File system payload with entries out of canonical order (8.2). Expected result: rejection by the validator.
- T11: The same content packaged with a different compression level, a different DLC order, and with or without a logo. Expected result: the same content identity (section 22).

## 17. Security considerations

- An offset or size read from the file MUST NOT be used to allocate memory or compute accesses without first being validated against the total file size (header field 0x20).
- zstd decompression MUST limit the output of each block to its expected uncompressed size (see section 12.2) and reject frames whose window exceeds 8 MiB, to prevent decompression bombs.
- A block exponent outside the range 14–23 MUST cause the file to be rejected (see section 12.2); this caps the block size at 8 MiB.

## 18. Compatibility with NUP

OXP replaces NUP. There is no direct binary migration path; NUP packages must be extracted and repackaged using OXP generation tools.

OXP was called NEP in earlier drafts. A file with the old magic NEP\0 is not a valid OXP and the reader MUST reject it.

## 19. Extensibility

Fields marked "Reserved" MUST be written as zeros by the generator and MUST be ignored (but not rejected if they are non-zero in future versions) by readers of this version.

## 20. Reference implementation

There is no complete reference implementation yet. There is a verifier, [oxp-verify](https://github.com/OunceGang/oxp-verify), which checks integrity and conformance but does not write or extract packages.

If the verifier and this specification disagree, the specification prevails.

## 21. License and rights

This is a public and free specification, distributed under the MIT license (see [LICENSE](LICENSE)). Anyone may implement it, for any purpose and without asking for permission.

Only files and tools that conform to this specification should be called OXP. An incompatible variant should use a different name, extension and magic. This is a request to protect interoperability, not an additional license condition.

The marks mentioned (zstd, SHA-256, RSA) belong to their respective standards and authors.

## 22. Package identity

The public identifier of a package is its content identity: the SHA-256 of the concatenation of one 112-byte record per program, in canonical order. Integers are little-endian:

| Offset | Size (bytes) | Description |
| :--- | :--- | :--- |
| 0x00 | 1 | Program type. |
| 0x01 | 3 | Zeros. |
| 0x04 | 4 | Version (u32). |
| 0x08 | 8 | Title ID (u64). |
| 0x10 | 32 | Logical hash (field 0x38) of the Code section (0x0001); zeros if absent. |
| 0x30 | 32 | Logical hash of the Data section (0x0002); zeros if absent. |
| 0x50 | 32 | Logical hash of the Control section (0x0003); zeros if absent. |

The canonical order is ascending by (program type, Title ID, version), compared as numbers, and not by table index. There MUST NOT be two programs with the same triple. If one of the three sections is expressed as a reference (0x0010), the logical hash of the final target is used.

Languages, signature, logo, manual and legal information are not part of the identity: they are optional, derived, or depend on what each tool can read, and must not make the same game look like a different one. Their integrity is still covered by the package hashes.

The content identity is a derived value; it does not need to be stored in the file. It does not change when recompressing, changing the block size, or reordering programs, languages or sections, so a library manager can recognize the same game.

No file identity is defined: integrity is covered by the hash chain header → section → block.

## 23. Change history

- v0.1: Initial internal draft.
- v0.2: Structure definition; language model and test vectors added.
- v0.3: Section record corrected (identifier and language), signature and language types restored, anchors for the duplicate index defined, deduplication corrected and orphan packages clarified. Program records and language table defined; corrections to A/B composition, bounds and reference checks, and per-block hashes. Binary formats of the block table, references, section flags, signature state and FsCodeInfo; block exponent limits; program table order; zero-size sections; content identity adopted.
- v0.4: Section content (file system payload, content by type and Language section); program table hash in header field 0x80; 16-byte region alignment; validator resolution state; tie-break of the canonical identity order by logical section hash.
- v0.5: The section index hash (0x34) also covers the primary index, with mandatory verification; the duplicate becomes a recovery copy.
- v0.6: A/B pair defined by program index (A = index 0 / Switch 1 (to be confirmed), B = index 1 / Switch 2 (to be confirmed)); absent main language = 0xFFFF; cardinality of Code, Control and signature by program type (DLC has no executable); block tables confined to the first 4 GiB; "no logo" implied by the absence of section 0x0004; regions and finalization of one-pass writing; data located through the block table; merged updates; raw language value and label defined; vector T1 corrected; key size and signature verification defined from main.npdm; canonical order of the file payload; tool-independent content identity; semantics of references and of the update program; zstd frames, salvage mode, compatibility between 0.x versions and vectors T8 to T11; the format is renamed OXP (Ounce eXtended Package, formerly NEP), with magic OXP\0 and extension .oxp.
