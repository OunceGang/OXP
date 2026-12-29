# Das Innere einer OXP-Datei

[English](../../docs/structure.md) · [Español](../es/structure.md) · [Français](../fr/structure.md) · [Italiano](../it/structure.md) · **Deutsch** · [Português (Brasil)](../pt-BR/structure.md) · [简体中文](../zh-CN/structure.md) · [Русский](../ru/structure.md)

> Übersetzung des [englischen Originals](../../docs/structure.md). Bei Abweichungen gilt die englische Fassung.

Dieses Dokument ist eine Einführung. Weicht etwas von der [Spezifikation](../../SPEC.md) ab, gilt die Spezifikation.

Alle Zahlen sind Little-Endian, und jede Region beginnt bei einem Vielfachen von 16 Byte.

## Die Regionen

| Reihenfolge | Region | Inhalt |
| :--- | :--- | :--- |
| 1 | Header | 228 Byte: Magic-Wert `OXP\0`, Version, Position und Hash der Tabellen |
| 2 | Programmtabelle | 48 Byte pro Programm |
| 3 | Sprachtabelle | Ein Wert und ein Name pro Sprache |
| 4 | Sektionsindex | 112 Byte pro Sektion |
| 5 | Blocktabellen | 48 Byte pro Block |
| 6 | Daten | Die Blöcke |
| 7 | Kopie des Index | Identisch mit Region 4 |

## Programme

| Typ | Bedeutung |
| :--- | :--- |
| `0x01` | Basisspiel |
| `0x02` | Separat verpacktes Update |
| `0x03` | DLC |
| `0x04` | Programm A einer Switch 2 Edition (Index 0) |
| `0x05` | Programm B einer Switch 2 Edition (Index 1) |

Ein Paket enthält ein Basisspiel, ein A/B-Paar oder nur Updates und DLC. In den ersten beiden Fällen kann es zusätzlich Updates und DLC enthalten.

Ist das Update bereits mit dem Spiel zusammengeführt, enthält das Paket ein einziges Basisprogramm mit der Version des Updates.

## Sektionen

| Typ | Name | Inhalt |
| :--- | :--- | :--- |
| `0x0001` | Code | ExeFS-Dateien |
| `0x0002` | Data | RomFS-Dateien |
| `0x0003` | Control | `control.nacp` |
| `0x0004` | Logo | Startlogo und Startanimation |
| `0x0005` | Manual | Digitales Handbuch |
| `0x0006` | Legal | Rechtliche Informationen |
| `0x0009` | Signature | `FsCodeInfo`, gefolgt von `main.npdm` |
| `0x000A` | Signature state | Status der Signatur und Grund |
| `0x000B` | Language | Titel, Herausgeber und Symbol für eine Sprache |
| `0x0010` | Reference | Verweist auf eine andere Sektion |

Was jedes Programm enthält:

| | Basis, A und B | Update | DLC |
| :--- | :--- | :--- | :--- |
| Code und Control | Erforderlich | Optional | Nein |
| Data | Optional | Optional | Sein Inhalt |
| Signature state | Erforderlich | Falls Code vorhanden ist | Nein |
| Signature | Falls es eine Signatur gibt | Falls es eine Signatur gibt | Nein |

## Dateien innerhalb einer Sektion

Code, Data, Logo, Manual und Legal speichern ein kleines Dateisystem:

```text
Anzahl der Dateien
ein 24-Byte-Eintrag pro Datei     Name, Position und Größe
alle Namen hintereinander
alle Daten hintereinander
```

Die Dateien sind byteweise nach Pfad sortiert, ohne Lücken. Leere Verzeichnisse bleiben nicht erhalten.

## Blöcke

Der Inhalt jeder Sektion wird in gleich große Blöcke geteilt; der letzte kann kürzer sein. Jeder Block wird einzeln komprimiert, und sein Tabelleneintrag speichert Position, Größe und SHA-256.

Sind zwei Blöcke identisch, kann der Schreiber nur einen speichern und beide Einträge darauf verweisen lassen. Deshalb muss ein Leser immer die Blocktabelle verwenden und darf nie annehmen, dass eine Sektion ein zusammenhängender Bereich ist.

**Beispiel.** So liest man bei Blöcken von 256 KiB das Byte 1.000.000 einer Sektion:

1. Der Block ist `1000000 / 262144`, also Block 3 (ab 0 gezählt).
2. Eintrag 3 der zugehörigen Tabelle lesen und diese Bytes laden.
3. SHA-256 prüfen und dekomprimieren.
4. Das gesuchte Byte ist Byte `1000000 - 3 × 262144 = 213568` des Blocks.

## Vertrauenskette

```text
Hash des Headers
├── Hash der Programmtabelle
├── Hash der Sprachtabelle
└── Hash des Sektionsindex
    └── Hash jeder Sektion, unkomprimiert

Blocktabelle
└── Hash jedes Blocks, wie gespeichert
```

Blocktabellen haben keinen eigenen Hash. Ein Fehler darin wird erkannt, weil der Block nicht zu seinem Hash passt oder die Sektion nicht zu ihrem. Reservierte Felder sind die Ausnahme: Eine Änderung daran betrifft den Inhalt nicht und führt nicht zur Ablehnung.

Diese Hashes erkennen Schäden, keine Fälschungen: Wer ein Paket ändert, kann sie neu berechnen.
