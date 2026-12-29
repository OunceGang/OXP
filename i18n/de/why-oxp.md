# Warum OXP

[English](../../docs/why-oxp.md) · [Español](../es/why-oxp.md) · [Français](../fr/why-oxp.md) · [Italiano](../it/why-oxp.md) · **Deutsch** · [Português (Brasil)](../pt-BR/why-oxp.md) · [简体中文](../zh-CN/why-oxp.md) · [Русский](../ru/why-oxp.md)

> Übersetzung des [englischen Originals](../../docs/why-oxp.md). Bei Abweichungen gilt die englische Fassung.

## Das Problem

NUP beschreibt ein Spiel als `exefs` plus `romfs`. Das ist einfach und hat sich zum Laden von Spielen bewährt, lässt aber einen Teil dessen weg, was die Konsole verwendet:

1. **Das Startlogo geht verloren.** NUP hat keinen festgelegten Platz für `NintendoLogo.png` und `StartupMovie.gif`. Wer das Spiel aus der Datei wiederherstellt, hat diese Animation nicht.
2. **Die Codesignatur wird nicht gespeichert.** Um das Spiel später ins HOME-Menü zu bringen, muss ein Tool die Signatur eines anderen installierten Spiels ausleihen, des „Spenders“, und nicht jeder Spender eignet sich für jedes Spiel.
3. **Switch 2 Editions passen nicht hinein.** Sie haben zwei Programme, eine NUP enthält aber nur ein Basisspiel. KaiDump speichert nur die Switch-1-Version, und andere Dumps legen das zweite Programm per Konvention in einen Ordner.
4. **Die Spezifikation hat Lücken.** Updates sind mehrdeutig, und die Nummerierung der Metadaten unterscheidet sich zwischen dem Dokument und dem Referenztool.

NUP hätte erweitert werden können, aber die vorhandenen Dateien enthalten die fehlenden Daten nicht: Die Spiele müssten ohnehin neu gedumpt werden. Deshalb ist OXP ein neues Format.

## Die Idee

**Das Spiel so beschreiben, wie es die Konsole tut**, in Schichten:

```text
Paket → Programme → Sektionen → Blöcke
```

Jeder tatsächliche Teil des Spiels hat seinen eigenen Sektionstyp. Wird später ein weiterer benötigt, kommt ein neuer Typ hinzu, ohne den Rest zu ändern.

## OXP im Vergleich mit NUP

Die NUP-Spalte beschreibt die Dateien, die KaiDump schreibt und SeedSwap liest.

### Was erhalten bleibt

| | NUP | OXP |
| :--- | :--- | :--- |
| Code, Daten und `control.nacp` | Ja | Ja |
| Titel und Symbole in allen Sprachen | Ja | Ja |
| DLC in derselben Datei | Ja | Ja |
| Startlogo | Kein festgelegter Platz | Sektion Logo |
| Handbuch und rechtliche Informationen | Kein festgelegter Platz | Sektionen Manual und Legal |
| Codesignatur | Nicht gespeichert | Sektion Signature, zusammen mit ihrer `main.npdm` |
| Warum etwas fehlt | Nicht vermerkt | Die Signatur gibt ihren Status und den Grund an |
| Beide Programme einer Switch 2 Edition | Per Ordnerkonvention, falls vorhanden | Programme A und B, nach Index zugewiesen |

### Integrität

| | NUP | OXP |
| :--- | :--- | :--- |
| Daten | Ein SHA-256 pro Datei | Ein SHA-256 pro Block und einer pro Sektion |
| Tabellen | SHA-256 der Dateitabelle | SHA-256 jeder Haupttabelle und des Headers selbst |
| Ein beschädigtes Byte in einer 5-GiB-Datei | Die ganze Datei ist verdächtig | Nur ein Block; KaiDump verwendet Blöcke von 256 KiB |
| Beschädigter Index | Keine zweite Kopie | Eine Kopie am Dateiende |
| Teilweise Wiederherstellung | Nicht definiert | Rettungsmodus, der die betroffenen Dateien meldet |

### Größe und Zugriff

| | NUP | OXP |
| :--- | :--- | :--- |
| Komprimierung | Optional, pro Datei: zstd oder LZ4. KaiDump schreibt unkomprimiert | zstd in Blöcken. KaiDump komprimiert die Spieldateien immer |
| Viele kleine Dateien | Jede wird einzeln komprimiert | Benachbarte Dateien teilen sich einen Block und werden daher gemeinsam komprimiert |
| Einen Teil einer zstd-Datei lesen | Ab dem Dateianfang dekomprimieren | Nur die benötigten Blöcke dekomprimieren |
| Wiederholte Daten | Daten werden pro Datei lokalisiert | Identische Blöcke können nur einmal gespeichert werden, auch über Programme und DLC hinweg |

### Einheitlichkeit zwischen Tools

| | NUP | OXP |
| :--- | :--- | :--- |
| Dateireihenfolge | Jedem Tool überlassen | Fest: nach Pfad sortiert |
| Dasselbe Spiel erkennen | KaiDump leitet eine ID aus Title ID, Version und Typ ab, nicht aus dem Inhalt | Eine aus dem Inhalt berechnete Identität |
| Feststellen, ob eine Datei gültig ist | Hängt vom jeweiligen Leser ab | Feste Prüfreihenfolge, Testfälle und ein [Prüfprogramm](https://github.com/OunceGang/oxp-verify) |

### Wo NUP noch vorn liegt

- **Unterstützung.** Es gibt bereits Tools, die `.nup`-Dateien laden. Unseres Wissens lädt noch keines `.oxp`-Dateien.
- **Einfachheit.** Ein Dateibaum ist leichter zu implementieren als Sektionen und Blöcke.
- **LZ4.** Es dekomprimiert meist schneller als zstd, erzeugt dafür aber größere Dateien.
- **Leere Ordner.** NUP kann sie darstellen; OXP behält sie nicht.

Wenn du heute einfach nur spielen willst, ist NUP die praktische Wahl. OXP soll das vollständige Spiel bewahren und eine bessere Grundlage für künftige Tools sein.

## Designentscheidungen

### Eine einzige Datei mit direktem Zugriff

Alles steckt in einer `.oxp`, aber man muss sie nicht ganz dekomprimieren, um einen Teil zu lesen. Jede Sektion ist in unabhängige Blöcke von 16 KiB bis 8 MiB unterteilt, und ihre Tabelle gibt an, wo jeder liegt.

### zstd-Komprimierung

Sie lässt sich schnell dekomprimieren und ist in vielen Sprachen verfügbar. Die Ersparnis hängt vom Spiel ab, da viele bereits komprimierte Daten mitbringen: Der erste echte Dump schrumpfte um etwa 8,5 %.

Es gibt absichtlich nur ein Komprimierungsverfahren. Jedes weitere müsste von allen Lesern unterstützt werden.

### SHA-256 auf jeder Ebene

Der Header schützt die Haupttabellen, jede Blocktabelle enthält die Hashes ihrer Blöcke, und jede Sektion hat ihren eigenen. So zeigt sich, **was** beschädigt ist, und nicht nur, dass etwas fehlgeschlagen ist. SHA-256 wurde gewählt, weil die vorhandenen Tools es bereits verwenden.

### Hash vor dem Dekomprimieren

Der Hash jedes Blocks wird über die gespeicherten Bytes berechnet. Der Leser verwirft einen beschädigten Block, bevor er ihn an den Dekomprimierer übergibt.

### In einem Durchgang schreibbar

Die Konsole hat wenig Speicher, und Spiele belegen viele Gigabyte. Die Anzahl der Blöcke ist im Voraus bekannt, daher reserviert der Schreiber Platz für die Tabellen, schreibt die Daten und füllt die Tabellen am Ende aus.

### Tabellen vor den Daten

Ein Leser kann den Aufbau des Pakets erkennen, indem er nur den Dateianfang liest. Am Ende steht eine Kopie des Sektionsindex, falls der erste beschädigt ist.

### Programme A und B nach Index

In einer Switch 2 Edition ist A das Programm mit Index 0 und B das mit Index 1, gemäß den Metadaten des Spiels. Es wird nicht aus dem Namen oder dem Inhalt erraten. Erwartet wird, dass es sich um das Switch-1- und das Switch-2-Programm handelt, aber das muss noch mit einem echten Dump bestätigt werden.

### Sprachen sind offen

Gespeichert wird der Name, den das Spiel selbst verwendet. Eine neue Sprache kann mitgeführt werden, auch wenn kein Tool sie kennt.

### Die Signatur gibt ihren Status an

Das Paket gibt an, ob die Signatur überprüft, vorhanden, aber nicht überprüft, oder nicht verfügbar ist, und im letzten Fall auch warum. Eine fehlende Signatur bleibt nie unbemerkt.

### Gleiche Identität in allen Tools

Zwei Personen, die dieselbe Version desselben Spiels dumpen, sollten dieselbe Identität erhalten, auch wenn sie eine andere Komprimierungsstufe verwenden oder das Logo nicht lesen konnten. Dafür gilt:

- Dateien werden immer nach Pfad sortiert gespeichert;
- die Identität verwendet nur Typ, Title ID, Version, Code, Daten und Control jedes Programms.

## Grenzen

- Eine gültige `.oxp` ist unversehrt, aber das **garantiert nicht, dass das Spiel startet**. Dafür braucht es ein Tool, das sie lädt.
- OXP stellt die Dateien des Spiels wieder her, keine bytegenaue Kopie der ursprünglichen Partition.
- Eine `.nup` lässt sich nicht direkt umwandeln. Sie kann entpackt und neu gepackt werden, aber die Daten, die sie nie gespeichert hat, fehlen weiterhin.
