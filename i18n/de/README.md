# OXP: Ounce eXtended Package

[English](../../README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Italiano](../it/README.md) · **Deutsch** · [Português (Brasil)](../pt-BR/README.md) · [简体中文](../zh-CN/README.md) · [Русский](../ru/README.md)

> Übersetzung des [englischen Originals](../../README.md). Bei Abweichungen gilt die englische Fassung.

OXP ist ein Dateiformat, das den vollständigen Dump eines Switch- oder Switch-2-Spiels in **einer einzigen `.oxp`-Datei** speichert: Spiel, DLC, Sprachen, Logo, Handbuch und Signatur. Die Daten sind komprimiert, und jeder Teil lässt sich überprüfen.

Es ersetzt NUP. Frühere Entwürfe hießen NEP.

> **Status: Entwurf 0.6.** Das Format kann sich noch ändern, ohne kompatibel zu bleiben.

## Warum es OXP gibt

NUP beschreibt ein Spiel als zwei Ordner, `exefs` und `romfs`, aber die Konsole arbeitet mit mehr als das. OXP beschreibt ein Spiel so, wie es die Konsole tut:

| | NUP | OXP |
| :--- | :--- | :--- |
| Startlogo | Kein festgelegter Platz | Eigene Sektion |
| Handbuch und rechtliche Informationen | Kein festgelegter Platz | Eigene Sektionen |
| Codesignatur | Nicht gespeichert | Zusammen mit `main.npdm` gespeichert, mit Angabe ihres Status |
| Switch 2 Edition | Ein Basisspiel pro Datei | Beide Programme, A und B |
| Erkennung von Schäden | Pro Datei | Pro Block, sodass genau bekannt ist, was betroffen ist |
| Komprimierung | Pro Datei und optional; KaiDump nutzt sie nicht | zstd, in unabhängig lesbaren Blöcken |
| Wiederholte Daten | Pro Datei lokalisiert | Identische Blöcke können nur einmal gespeichert werden |
| Beschädigter Index | Keine zweite Kopie | Eine Kopie am Dateiende |
| Gleiches Spiel, verschiedene Tools | Die Dateireihenfolge bestimmt jedes Tool selbst | Feste Reihenfolge und inhaltsbasierte Identität |

In einem wichtigen Punkt liegt NUP noch vorn: Es gibt bereits Tools, die es laden. Der vollständige Vergleich, auch mit den Punkten, in denen NUP besser ist, steht in [Warum OXP](why-oxp.md).

## Was eine `.oxp` enthält

```text
Header
Programmtabelle       Spiel, Update, DLC oder ein A/B-Paar
Sprachtabelle
Sektionsindex         Code, Data, Control, Logo, Manual, Legal, Signatur, Sprachen
Blocktabellen         Position, Größe und SHA-256 jedes Blocks
Daten                 unabhängige zstd-Blöcke
Kopie des Index       zur Wiederherstellung, falls der erste beschädigt ist
```

## Eine Datei überprüfen

Das Prüfprogramm hat ein eigenes Repository, [oxp-verify](https://github.com/OunceGang/oxp-verify), das hier unter `tools/` verlinkt ist. Benötigt wird Node 22.15 oder neuer; weitere Abhängigkeiten gibt es nicht.

```bash
git clone --recurse-submodules https://github.com/OunceGang/OXP.git
cd OXP
node tools/oxp-verify/oxp-verify.mjs game.oxp
```

Wenn du dieses Repository bereits geklont hast und `tools/oxp-verify` leer ist, führe `git submodule update --init` aus.

Am Ende steht `VALID` (gültig) oder `INVALID` (ungültig); bei Schäden werden die betroffenen Dateien aufgelistet.

## Dokumentation

| Dokument | Wofür es gedacht ist |
| :--- | :--- |
| [Warum OXP](why-oxp.md) | Gründe, Vergleich mit NUP, Designentscheidungen und Grenzen |
| [Das Innere einer OXP-Datei](structure.md) | Ein Rundgang durch das Format, ohne die ganze Spezifikation zu lesen |
| [OXP implementieren](implementing.md) | Eine Anleitung zum Schreiben oder Lesen von `.oxp`-Dateien |
| [Spezifikation](../../SPEC.md) (auf Englisch) | Die normative Referenz, Byte für Byte |
| [Änderungsprotokoll](../../CHANGELOG.md) (auf Englisch) | Versionsverlauf |
| [Mitwirken](../../CONTRIBUTING.md) (auf Englisch) | Änderungen, Tests und Dumps vorschlagen |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) (auf Englisch) | Das Prüfprogramm: Verwendung, Ergebnisse und was es nicht prüft |

## Unterstützung durch Tools

| Tool | Schreibt OXP | Liest OXP |
| :--- | :--- | :--- |
| KaiDump (Entwicklungsversion) | Ja | Nein |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) | Nein | Ja, nur zur Überprüfung |

Ein echter Dump eines Switch-2-Spiels (75.238 Datendateien) belegt 7,83 GiB statt rund 8,56 GiB unkomprimiert und besteht alle Prüfungen. Er wurde vor der Umbenennung des Formats erstellt und danach in OXP umgewandelt, wobei sich nur der Header ändert.

## Was OXP nicht leistet

- Es ist kein Installationsformat: Die Konsole kann eine `.oxp` nicht direkt öffnen.
- Es speichert keine Tickets, Modulzertifikate oder Konsolenschlüssel.

Dieses Repository enthält nur Dokumentation und einen Link zum Prüfprogramm. Es enthält keine Spiele, Schlüssel oder Firmware, und diese werden hier auch nicht angenommen.

## Lizenz

OXP ist eine öffentliche und freie Spezifikation. Alles in diesem Repository, einschließlich der Spezifikation und der Anleitungen, steht unter der [MIT-Lizenz](../../LICENSE): Jeder darf es für jeden Zweck verwenden, implementieren, ändern und weitergeben.

Bitte verwende den Namen OXP und die Endung `.oxp` nur für Dateien und Tools, die der [Spezifikation](../../SPEC.md) folgen. Wenn du das Format auf inkompatible Weise änderst, gib ihm einen anderen Namen und einen anderen Magic-Wert, damit niemand beide verwechselt. Das ist eine Bitte, keine zusätzliche Lizenzbedingung.
