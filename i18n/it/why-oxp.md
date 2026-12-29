# Perché OXP

[English](../../docs/why-oxp.md) · [Español](../es/why-oxp.md) · [Français](../fr/why-oxp.md) · **Italiano** · [Deutsch](../de/why-oxp.md) · [Português (Brasil)](../pt-BR/why-oxp.md) · [简体中文](../zh-CN/why-oxp.md) · [Русский](../ru/why-oxp.md)

> Traduzione dell'[originale in inglese](../../docs/why-oxp.md). In caso di differenze, prevale la versione inglese.

## Il problema

NUP descrive un gioco come `exefs` più `romfs`. È semplice e ha funzionato bene per caricare i giochi, ma tralascia una parte di ciò che la console usa:

1. **Il logo di avvio va perso.** NUP non ha un posto definito per `NintendoLogo.png` e `StartupMovie.gif`. Chi ricostruisce il gioco dal file resta senza quell'animazione.
2. **La firma del codice non viene conservata.** Per mettere poi il gioco nel menu HOME, uno strumento deve prendere in prestito la firma di un altro gioco installato, il «donatore», e non tutti i donatori vanno bene per tutti i giochi.
3. **Le Switch 2 Edition non ci stanno.** Hanno due programmi, ma un NUP contiene un solo gioco base. KaiDump conserva solo la versione per Switch 1, e altri dump mettono il secondo programma in una cartella per convenzione.
4. **La specifica ha delle lacune.** Gli aggiornamenti sono ambigui e la numerazione dei metadati differisce tra il documento e lo strumento di riferimento.

NUP si sarebbe potuto estendere, ma i file esistenti non contengono i dati mancanti: bisognerebbe comunque rifare i dump dei giochi. Per questo OXP è un nuovo formato.

## L'idea

**Descrivere il gioco come fa la console**, a livelli:

```text
pacchetto → programmi → sezioni → blocchi
```

Ogni parte reale del gioco ha il proprio tipo di sezione. Se in futuro ne servirà un'altra, si aggiungerà un nuovo tipo senza cambiare il resto.

## OXP a confronto con NUP

La colonna NUP descrive i file che KaiDump scrive e SeedSwap legge.

### Che cosa viene conservato

| | NUP | OXP |
| :--- | :--- | :--- |
| Codice, dati e `control.nacp` | Sì | Sì |
| Titoli e icone in tutte le lingue | Sì | Sì |
| DLC nello stesso file | Sì | Sì |
| Logo di avvio | Nessun posto definito | Sezione Logo |
| Manuale e informazioni legali | Nessun posto definito | Sezioni Manual e Legal |
| Firma del codice | Non conservata | Sezione Signature, insieme al suo `main.npdm` |
| Perché manca qualcosa | Non registrato | La firma dichiara il suo stato e il motivo |
| Entrambi i programmi di una Switch 2 Edition | Per convenzione di cartelle, se presenti | Programmi A e B, assegnati per indice |

### Integrità

| | NUP | OXP |
| :--- | :--- | :--- |
| Dati | Uno SHA-256 per file | Uno SHA-256 per blocco, più uno per sezione |
| Tabelle | SHA-256 della tabella dei file | SHA-256 di ogni tabella principale e dell'intestazione stessa |
| Un byte danneggiato in un file da 5 GiB | Tutto il file è sospetto | Lo è un solo blocco; KaiDump usa blocchi da 256 KiB |
| Indice danneggiato | Nessuna seconda copia | Una copia alla fine del file |
| Recupero parziale | Non definito | Modalità di salvataggio, che segnala i file colpiti |

### Dimensione e accesso

| | NUP | OXP |
| :--- | :--- | :--- |
| Compressione | Facoltativa, per file: zstd o LZ4. KaiDump lo scrive senza compressione | zstd a blocchi. KaiDump comprime sempre i file del gioco |
| Molti file piccoli | Ognuno viene compresso da solo | I file vicini condividono un blocco, quindi vengono compressi insieme |
| Leggere parte di un file zstd | Decomprimere dall'inizio del file | Decomprimere solo i blocchi necessari |
| Dati ripetuti | I dati sono localizzati per file | I blocchi identici possono essere salvati una sola volta, anche tra programmi e DLC |

### Coerenza tra strumenti

| | NUP | OXP |
| :--- | :--- | :--- |
| Ordine dei file | A scelta di ogni strumento | Fisso: ordinati per percorso |
| Identificare lo stesso gioco | KaiDump ricava un ID da Title ID, versione e tipo, non dal contenuto | Un'identità calcolata dal contenuto |
| Sapere se un file è valido | Dipende da ogni lettore | Un ordine di verifica fisso, casi di test e un [verificatore](https://github.com/OunceGang/oxp-verify) |

### Dove NUP è ancora in vantaggio

- **Supporto.** Esistono già strumenti che caricano i file `.nup`. Per quanto ne sappiamo, nessuno carica ancora i file `.oxp`.
- **Semplicità.** Un albero di file è più facile da implementare di sezioni e blocchi.
- **LZ4.** Di solito si decomprime più velocemente di zstd, a costo di file più grandi.
- **Cartelle vuote.** NUP può rappresentarle; OXP non le conserva.

Se oggi vuoi soltanto giocare, NUP è la scelta pratica. OXP è pensato per conservare il gioco completo ed essere una base migliore per gli strumenti futuri.

## Scelte di progettazione

### Un solo file, con accesso diretto

Tutto sta in un unico `.oxp`, ma non serve decomprimerlo per intero per leggerne una parte. Ogni sezione è divisa in blocchi indipendenti da 16 KiB a 8 MiB, e la sua tabella indica dove si trova ciascuno.

### Compressione zstd

Si decomprime velocemente ed è disponibile in molti linguaggi. Il risparmio dipende dal gioco, perché molti contengono già dati compressi: il primo dump reale si è ridotto di circa l'8,5%.

C'è volutamente un solo metodo di compressione. Ogni metodo in più è qualcos'altro che tutti i lettori devono supportare.

### SHA-256 a ogni livello

L'intestazione protegge le tabelle principali, ogni tabella dei blocchi contiene l'hash dei suoi blocchi e ogni sezione ha il proprio. Così si sa **che cosa** è danneggiato, non solo che qualcosa non va. SHA-256 è stato scelto perché gli strumenti esistenti lo usano già.

### Hash prima della decompressione

L'hash di ogni blocco è calcolato sui byte salvati. Il lettore scarta un blocco danneggiato prima di passarlo al decompressore.

### Si può scrivere in un solo passaggio

La console ha poca memoria e i giochi occupano molti gigabyte. Il numero di blocchi è noto in anticipo, quindi chi scrive riserva lo spazio per le tabelle, scrive i dati e le compila alla fine.

### Le tabelle prima dei dati

Un lettore può vedere com'è organizzato il pacchetto leggendo solo l'inizio del file. Alla fine c'è una copia dell'indice delle sezioni, nel caso in cui il primo sia danneggiato.

### Programmi A e B per indice

In una Switch 2 Edition, A è il programma con indice 0 e B quello con indice 1, secondo i metadati del gioco. Non lo si deduce dal nome o dal contenuto. Ci si aspetta che siano i programmi per Switch 1 e Switch 2, ma va ancora confermato con un dump reale.

### Le lingue sono aperte

Viene salvato il nome usato dal gioco stesso. Una nuova lingua può essere inclusa anche se nessuno strumento la conosce.

### La firma dichiara il suo stato

Il pacchetto indica se la firma è verificata, presente ma non verificata oppure non disponibile, e in quest'ultimo caso perché. Una firma mancante non passa mai inosservata.

### Stessa identità tra strumenti

Due persone che fanno il dump della stessa versione dello stesso gioco dovrebbero ottenere la stessa identità, anche se usano un livello di compressione diverso o non sono riuscite a leggere il logo. Per ottenerlo:

- i file sono sempre salvati in ordine di percorso;
- l'identità usa solo tipo, Title ID, versione, codice, dati e controllo di ogni programma.

## Limiti

- Un `.oxp` valido è integro, ma questo **non garantisce che il gioco si avvii**. Serve uno strumento che lo carichi.
- OXP ricostruisce i file del gioco, non una copia byte per byte della partizione originale.
- Un `.nup` non può essere convertito direttamente. Si può estrarre e impacchettare di nuovo, ma i dati che non ha mai conservato continueranno a mancare.
