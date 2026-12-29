# Contributing

## Proposing a format change

Open an issue and explain:

1. **The problem**, with a real case if possible.
2. **The proposal**, with the bytes it affects.
3. **Compatibility**: whether existing files or readers stop working.

A change to the specification must also update:

- [`SPEC.md`](SPEC.md), including its history;
- [`CHANGELOG.md`](CHANGELOG.md);
- [oxp-verify](https://github.com/OunceGang/oxp-verify), if it changes what is valid, and then the version linked in `tools/`;
- the affected documents in `docs/`, and their translations in `i18n/` if you can.

A section type number is never reused with another meaning.

## Translations

The README and the guides are translated in `i18n/`. English is the original: if a translation differs, the English version prevails. The specification is kept only in English, so that there is a single normative text.

Corrections from native speakers are welcome. Do not translate section names, field names, code or the verifier's output.

## License of contributions

By contributing, you agree that your contribution is distributed under the repository's [MIT license](LICENSE).

## What is needed most

- **A dump of a Switch 2 Edition**, to confirm that A is Switch 1 and B is Switch 2. The `oxp-edition-program` lines of `KaiDump.log` are enough.
- **A check of the RSA-2048 signature** with real data.
- **A reader** that extracts or loads `.oxp` files.
- **Synthetic test packages** for cases T1 to T11.

## What is not accepted

Do not upload or link to games, dumps, keys, firmware, tickets or certificates, not even as attachments. To report an error, send the verifier's output or the relevant log lines, and check first that they contain no personal data.
