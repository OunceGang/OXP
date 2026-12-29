# OXP implementieren

[English](../../docs/implementing.md) · [Español](../es/implementing.md) · [Français](../fr/implementing.md) · [Italiano](../it/implementing.md) · **Deutsch** · [Português (Brasil)](../pt-BR/implementing.md) · [简体中文](../zh-CN/implementing.md) · [Русский](../ru/implementing.md)

> Übersetzung des [englischen Originals](../../docs/implementing.md). Bei Abweichungen gilt die englische Fassung.

Eine praktische Anleitung. Die normative Referenz ist [SPEC.md](../../SPEC.md); der jeweilige Abschnitt steht in Klammern.

## Schreiben

1. **Programme sammeln.** Das Basisspiel kommt zuerst. In einer Switch 2 Edition kommt erst A, dann B, entsprechend dem Programmindex in den Metadaten (4.1.1).
2. **Sektionen vorbereiten.** Dateien nach ihrem vollständigen UTF-8-Pfad sortieren und dabei vorzeichenlose Bytes vergleichen (8.2).
3. **Positionen berechnen.** Anzahl der Blöcke = Größe ÷ Blockgröße, aufgerundet (12.2).
4. Header und Tabellen mit Nullen **reservieren**, damit eine unfertige Datei nie gültig aussieht.
5. **Daten schreiben.** Jeden Block als unabhängigen zstd-Frame komprimieren, den SHA-256 der gespeicherten Bytes berechnen und den Eintrag ausfüllen. Gleichzeitig den Hash der unkomprimierten Sektion berechnen.
6. **Die Kopie des Index** mit den endgültigen Größen und Hashes ans Ende **schreiben**.
7. **Zum Anfang zurückkehren** und die Tabellen und den Header schreiben. Dessen Hash wird zuletzt berechnet, wobei das eigene Feld auf null gesetzt ist (6).

### Häufige Fehler

- Nach Ordner statt nach vollständigem Pfad sortieren. `a-b` kommt vor `a/b`, weil `-` kleiner ist als `/`.
- Einer leeren Datei einen Offset ungleich null geben.
- Die Signatur als `0x00` angeben, ohne sie überprüft zu haben. Wurde sie nur kopiert, ist der Status `0x02` (8.1).
- Einem DLC Code, Control oder eine Signatur hinzufügen.
- Den Sprachcode der Konsole als Rohwert verwenden. Der Rohwert ist die Position in der Titeltabelle von `control.nacp` (9.1).
- Vergessen, dass FAT32 keine Dateien über 4 GiB erlaubt.

## Lesen

Halte dich an diese Reihenfolge und brich beim ersten Fehler in den Schritten 1 bis 5 ab (10):

1. Magic-Wert und Version. Solange die Hauptversion 0 ist, nicht unterstützte Nebenversionen ablehnen.
2. Hash des Headers.
3. Grenzen und Überlappungen. Jeden Offset prüfen, **bevor** Speicher reserviert wird.
4. Hashes der Tabellen. Schlägt der Index fehl, die Kopie am Ende versuchen.
5. Referenzen. Defekte Referenzen, Zyklen und Ketten von mehr als 8 ablehnen.
6. Hash jedes Blocks, bevor er dekomprimiert wird.
7. Hash jeder Sektion.

### Sicherheit

Behandle die Datei als nicht vertrauenswürdige Daten:

- Die Ausgabe von zstd auf die erwartete Blockgröße und das Fenster auf 8 MiB begrenzen.
- Pfade ablehnen, die mit `/` beginnen oder eine Komponente `..` enthalten. Unter Windows auch auf Backslashes und Laufwerksbuchstaben prüfen.
- 64-Bit-Ganzzahlen verwenden und beim Addieren auf Überläufe achten.

### Rettungsmodus

Er ist optional und standardmäßig deaktiviert. Er ersetzt beschädigte Blöcke durch Nullen und meldet die betroffenen Dateien. Stelle sie nie als unversehrt dar (12.5).

## Die Signatur überprüfen

1. In `main.npdm` den Offset des ACID-Blocks bei `0x78` lesen.
2. Steht der Magic-Wert `ACID` innerhalb dieses Blocks bei `0x200`, ist der Schlüssel RSA-2048. Steht er bei `0x300`, ist es RSA-3072.
3. Der Modulus des Schlüssels steht direkt vor dem Magic-Wert, in Big-Endian. Der Exponent ist 65537.
4. Die Signatur am Anfang von `FsCodeInfo` mit RSA-PSS und SHA-256 über den bei `0x180` gespeicherten Hash prüfen. **Dieser Wert ist bereits der Hash**: nicht erneut hashen.

Das wurde mit einem echten Switch-2-Spiel geprüft (RSA-3072, 32 Byte Salt). RSA-2048 muss noch mit echten Daten getestet werden.

## Die eigene Implementierung testen

- Prüfe die erzeugten Dateien mit [oxp-verify](https://github.com/OunceGang/oxp-verify).
- Decke die Fälle T1 bis T11 ab (16).
- Packe denselben Inhalt mit zwei Komprimierungsstufen: Die Identität muss gleich sein (22).
