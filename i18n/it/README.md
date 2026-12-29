# OXP: Ounce eXtended Package

[English](../../README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · **Italiano** · [Deutsch](../de/README.md) · [Português (Brasil)](../pt-BR/README.md) · [简体中文](../zh-CN/README.md) · [Русский](../ru/README.md)

> Traduzione dell'[originale in inglese](../../README.md). In caso di differenze, prevale la versione inglese.

OXP è un formato di file che conserva il dump completo di un gioco per Switch o Switch 2 in **un solo file `.oxp`**: gioco, DLC, lingue, logo, manuale e firma. I dati sono compressi e ogni parte può essere verificata.

Sostituisce NUP. Le prime bozze si chiamavano NEP.

> **Stato: bozza 0.6.** Il formato può ancora cambiare senza restare compatibile.

## Perché esiste

NUP descrive un gioco come due cartelle, `exefs` e `romfs`, ma la console lavora con più elementi. OXP descrive un gioco come fa la console:

| | NUP | OXP |
| :--- | :--- | :--- |
| Logo di avvio | Nessun posto definito | Una sezione propria |
| Manuale e informazioni legali | Nessun posto definito | Sezioni proprie |
| Firma del codice | Non conservata | Conservata insieme a `main.npdm`, con il suo stato dichiarato |
| Switch 2 Edition | Un solo gioco base per file | Entrambi i programmi, A e B |
| Rilevamento dei danni | Per file | Per blocco, così si sa esattamente che cosa è colpito |
| Compressione | Per file e facoltativa; KaiDump non la usa | zstd, in blocchi leggibili in modo indipendente |
| Dati ripetuti | Localizzati per file | I blocchi identici possono essere salvati una sola volta |
| Indice danneggiato | Nessuna seconda copia | Una copia alla fine del file |
| Stesso gioco, strumenti diversi | L'ordine dei file dipende da ogni strumento | Ordine fisso e identità basata sul contenuto |

NUP è ancora in vantaggio in un aspetto importante: esistono già strumenti che lo caricano. Il confronto completo, compresi i punti in cui NUP è migliore, si trova in [Perché OXP](why-oxp.md).

## Che cosa contiene un `.oxp`

```text
Intestazione
Tabella dei programmi     gioco, aggiornamento, DLC o coppia A/B
Tabella delle lingue
Indice delle sezioni      Code, Data, Control, Logo, Manual, Legal, firma, lingue
Tabelle dei blocchi       posizione, dimensione e SHA-256 di ogni blocco
Dati                      blocchi zstd indipendenti
Copia dell'indice         per il recupero se il primo è danneggiato
```

## Verificare un file

Il verificatore ha un proprio repository, [oxp-verify](https://github.com/OunceGang/oxp-verify), collegato qui in `tools/`. Serve Node 22.15 o successivo; non ha altre dipendenze.

```bash
git clone --recurse-submodules https://github.com/OunceGang/OXP.git
cd OXP
node tools/oxp-verify/oxp-verify.mjs game.oxp
```

Se hai già clonato questo repository e `tools/oxp-verify` è vuota, esegui `git submodule update --init`.

Termina con `VALID` (valido) o `INVALID` (non valido) e, se ci sono danni, elenca i file colpiti.

## Documentazione

| Documento | A che cosa serve |
| :--- | :--- |
| [Perché OXP](why-oxp.md) | Motivi, confronto con NUP, scelte di progettazione e limiti |
| [Dentro un file OXP](structure.md) | Una panoramica del formato, senza leggere tutta la specifica |
| [Implementare OXP](implementing.md) | Una guida per scrivere o leggere file `.oxp` |
| [Specifica](../../SPEC.md) (in inglese) | Il riferimento normativo, byte per byte |
| [Registro delle modifiche](../../CHANGELOG.md) (in inglese) | Cronologia delle versioni |
| [Contribuire](../../CONTRIBUTING.md) (in inglese) | Proporre modifiche, test e dump |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) (in inglese) | Il verificatore: uso, risultati e che cosa non controlla |

## Supporto degli strumenti

| Strumento | Scrive OXP | Legge OXP |
| :--- | :--- | :--- |
| KaiDump (versione di sviluppo) | Sì | No |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) | No | Sì, solo per verificare |

Un dump reale di un gioco per Switch 2 (75.238 file di dati) occupa 7,83 GiB, rispetto a circa 8,56 GiB senza compressione, e supera tutti i controlli. È stato creato prima che il formato cambiasse nome e poi convertito in OXP, operazione che modifica solo l'intestazione.

## Che cosa non fa OXP

- Non è un formato di installazione: la console non può aprire direttamente un `.oxp`.
- Non conserva ticket, certificati delle cartucce né chiavi della console.

Questo repository contiene solo documentazione e un collegamento al verificatore. Non include giochi, chiavi o firmware, che qui non sono accettati.

## Licenza

OXP è una specifica pubblica e libera. Tutto il contenuto di questo repository, comprese la specifica e le guide, è distribuito con [licenza MIT](../../LICENSE): chiunque può usarlo, implementarlo, modificarlo e condividerlo, per qualsiasi scopo.

Usa il nome OXP e l'estensione `.oxp` solo per file e strumenti che rispettano la [specifica](../../SPEC.md). Se modifichi il formato in modo incompatibile, dagli un altro nome e un altro numero magico, così nessuno confonderà l'uno con l'altro. È una richiesta, non una condizione aggiuntiva della licenza.
