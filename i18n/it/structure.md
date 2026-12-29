# Dentro un file OXP

[English](../../docs/structure.md) · [Español](../es/structure.md) · [Français](../fr/structure.md) · **Italiano** · [Deutsch](../de/structure.md) · [Português (Brasil)](../pt-BR/structure.md) · [简体中文](../zh-CN/structure.md) · [Русский](../ru/structure.md)

> Traduzione dell'[originale in inglese](../../docs/structure.md). In caso di differenze, prevale la versione inglese.

Questo documento è un'introduzione. Se qualcosa differisce dalla [specifica](../../SPEC.md), prevale la specifica.

Tutti i numeri sono little-endian e ogni regione inizia a un multiplo di 16 byte.

## Le regioni

| Ordine | Regione | Contenuto |
| :--- | :--- | :--- |
| 1 | Intestazione | 228 byte: numero magico `OXP\0`, versione, posizione e hash delle tabelle |
| 2 | Tabella dei programmi | 48 byte per programma |
| 3 | Tabella delle lingue | Un valore e un nome per lingua |
| 4 | Indice delle sezioni | 112 byte per sezione |
| 5 | Tabelle dei blocchi | 48 byte per blocco |
| 6 | Dati | I blocchi |
| 7 | Copia dell'indice | Identica alla regione 4 |

## Programmi

| Tipo | Significato |
| :--- | :--- |
| `0x01` | Gioco base |
| `0x02` | Aggiornamento impacchettato separatamente |
| `0x03` | DLC |
| `0x04` | Programma A di una Switch 2 Edition (indice 0) |
| `0x05` | Programma B di una Switch 2 Edition (indice 1) |

Un pacchetto contiene un gioco base, una coppia A/B oppure solo aggiornamenti e DLC. Nei primi due casi può contenere anche aggiornamenti e DLC.

Se l'aggiornamento è già unito al gioco, il pacchetto contiene un unico programma base con la versione dell'aggiornamento.

## Sezioni

| Tipo | Nome | Contenuto |
| :--- | :--- | :--- |
| `0x0001` | Code | File dell'ExeFS |
| `0x0002` | Data | File del RomFS |
| `0x0003` | Control | `control.nacp` |
| `0x0004` | Logo | Logo e animazione di avvio |
| `0x0005` | Manual | Manuale digitale |
| `0x0006` | Legal | Informazioni legali |
| `0x0009` | Signature | `FsCodeInfo` seguito da `main.npdm` |
| `0x000A` | Signature state | Stato della firma e motivo |
| `0x000B` | Language | Titolo, editore e icona per una lingua |
| `0x0010` | Reference | Punta a un'altra sezione |

Che cosa contiene ogni programma:

| | Base, A e B | Aggiornamento | DLC |
| :--- | :--- | :--- | :--- |
| Code e Control | Obbligatorie | Facoltative | No |
| Data | Facoltativa | Facoltativa | Il suo contenuto |
| Signature state | Obbligatoria | Se contiene Code | No |
| Signature | Se c'è una firma | Se c'è una firma | No |

## File dentro una sezione

Code, Data, Logo, Manual e Legal contengono un piccolo file system:

```text
numero di file
una voce da 24 byte per file     nome, posizione e dimensione
tutti i nomi, uno dopo l'altro
tutti i dati, uno dopo l'altro
```

I file sono ordinati per percorso, byte per byte, senza spazi vuoti. Le cartelle vuote non vengono conservate.

## Blocchi

Il contenuto di ogni sezione è diviso in blocchi della stessa dimensione; l'ultimo può essere più corto. Ogni blocco è compresso separatamente e la sua voce nella tabella ne contiene posizione, dimensione e SHA-256.

Se due blocchi sono identici, chi scrive può salvarne uno solo e farvi puntare entrambe le voci. Per questo un lettore deve sempre usare la tabella dei blocchi e non presumere mai che una sezione sia un intervallo continuo.

**Esempio.** Con blocchi da 256 KiB, per leggere il byte 1.000.000 di una sezione:

1. Il blocco è `1000000 / 262144`, cioè il blocco 3 (contando da 0).
2. Leggi la voce 3 della sua tabella e carica quei byte.
3. Controlla lo SHA-256 e decomprimi.
4. Il byte cercato è il byte `1000000 - 3 × 262144 = 213568` del blocco.

## Catena di fiducia

```text
hash dell'intestazione
├── hash della tabella dei programmi
├── hash della tabella delle lingue
└── hash dell'indice delle sezioni
    └── hash di ogni sezione, decompressa

tabella dei blocchi
└── hash di ogni blocco, così com'è salvato
```

Le tabelle dei blocchi non hanno un hash proprio. Un errore in una di esse viene rilevato perché il blocco non corrisponde al suo hash, o la sezione non corrisponde al proprio. I campi riservati sono l'eccezione: una loro modifica non influisce sul contenuto e non causa il rifiuto.

Questi hash rilevano i danni, non le falsificazioni: chi modifica un pacchetto può ricalcolarli.
