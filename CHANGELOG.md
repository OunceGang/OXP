# Changelog

While the major version is 0, two versions may be incompatible with each other. The technical detail is in [section 23 of the specification](SPEC.md#23-change-history).

## 0.6

**The format is now called OXP** (formerly NEP). The magic changes to `OXP\0` and the extension to `.oxp`. `.nep` files are not valid OXP files.

- Programs A and B are assigned by their actual index.
- DLC has no Code, Control or signature.
- Block tables go before the data and within the first 4 GiB.
- Files are always stored sorted by path.
- The identity no longer depends on the tool that created the package.
- Signature verification, references, salvage mode and separate updates are now defined.
- New test cases T8 to T11.
- The specification and its tools are released under the MIT license.
- The verifier moves to its own repository, [oxp-verify](https://github.com/OunceGang/oxp-verify).
- The README and the guides are available in Spanish, French, Italian, German, Brazilian Portuguese, Simplified Chinese and Russian.

## 0.5

- The section index hash also covers the primary index.

## 0.4

- Content of each section type, program table hash and 16-byte alignment.

## 0.3

- Program records, language table, references, signature state and content identity.

## 0.2

- Container structure, language model and first test cases.

## 0.1

- Internal draft.
