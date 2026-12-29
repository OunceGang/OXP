# Implementare OXP

[English](../../docs/implementing.md) · [Español](../es/implementing.md) · [Français](../fr/implementing.md) · **Italiano** · [Deutsch](../de/implementing.md) · [Português (Brasil)](../pt-BR/implementing.md) · [简体中文](../zh-CN/implementing.md) · [Русский](../ru/implementing.md)

> Traduzione dell'[originale in inglese](../../docs/implementing.md). In caso di differenze, prevale la versione inglese.

Una guida pratica. Il riferimento normativo è [SPEC.md](../../SPEC.md); la sezione corrispondente è indicata tra parentesi.

## Scrittura

1. **Raccogli i programmi.** Il gioco base va per primo. In una Switch 2 Edition va prima A e poi B, secondo l'indice del programma nei metadati (4.1.1).
2. **Prepara le sezioni.** Ordina i file per percorso UTF-8 completo, confrontando byte senza segno (8.2).
3. **Calcola le posizioni.** Numero di blocchi = dimensione ÷ dimensione del blocco, arrotondato per eccesso (12.2).
4. **Riserva** l'intestazione e le tabelle con zeri, così un file incompleto non sembrerà mai valido.
5. **Scrivi i dati.** Comprimi ogni blocco come frame zstd indipendente, calcola lo SHA-256 dei byte salvati e compila la sua voce. Nello stesso tempo calcola l'hash della sezione non compressa.
6. **Scrivi la copia dell'indice** alla fine, con le dimensioni e gli hash definitivi.
7. **Torna all'inizio** e scrivi le tabelle e l'intestazione. Il suo hash si calcola per ultimo, con il proprio campo a zero (6).

### Errori facili da commettere

- Ordinare per cartella invece che per percorso completo. `a-b` va prima di `a/b`, perché `-` è minore di `/`.
- Assegnare un offset diverso da zero a un file vuoto.
- Dichiarare la firma come `0x00` senza averla verificata. Se è stata solo copiata, lo stato è `0x02` (8.1).
- Aggiungere Code, Control o una firma a un DLC.
- Usare il codice lingua della console come valore grezzo. È la posizione nella tabella dei titoli di `control.nacp` (9.1).
- Dimenticare che FAT32 non ammette file oltre i 4 GiB.

## Lettura

Segui questo ordine e fermati al primo errore nei passaggi da 1 a 5 (10):

1. Numero magico e versione. Finché la versione principale è 0, rifiuta le versioni secondarie che non supporti.
2. Hash dell'intestazione.
3. Limiti e sovrapposizioni. Controlla ogni offset **prima** di allocare memoria.
4. Hash delle tabelle. Se l'indice non è valido, prova la copia alla fine.
5. Riferimenti. Rifiuta quelli non validi, i cicli e le catene di oltre 8.
6. Hash di ogni blocco, prima di decomprimerlo.
7. Hash di ogni sezione.

### Sicurezza

Tratta il file come dati non attendibili:

- Limita l'output di zstd alla dimensione prevista del blocco e la sua finestra a 8 MiB.
- Rifiuta i percorsi che iniziano con `/` o contengono un componente `..`. Su Windows controlla anche le barre rovesciate e le lettere di unità.
- Usa interi a 64 bit e fai attenzione agli overflow nelle somme.

### Modalità di salvataggio

È facoltativa e disattivata per impostazione predefinita. Sostituisce i blocchi danneggiati con zeri e segnala i file colpiti. Non presentarli mai come integri (12.5).

## Verificare la firma

1. In `main.npdm`, leggi l'offset del blocco ACID, a `0x78`.
2. Se il numero magico `ACID` si trova a `0x200` dentro quel blocco, la chiave è RSA-2048. Se si trova a `0x300`, è RSA-3072.
3. Il modulo della chiave si trova subito prima del numero magico, in big-endian. L'esponente è 65537.
4. Controlla la firma all'inizio di `FsCodeInfo` con RSA-PSS e SHA-256 sull'hash salvato a `0x180`. **Quel valore è già l'hash**: non calcolarlo di nuovo.

È stato verificato con un vero gioco per Switch 2 (RSA-3072, salt di 32 byte). RSA-2048 deve ancora essere provato con dati reali.

## Testare la tua implementazione

- Controlla i file che generi con [oxp-verify](https://github.com/OunceGang/oxp-verify).
- Copri i casi da T1 a T11 (16).
- Impacchetta lo stesso contenuto con due livelli di compressione: l'identità deve essere la stessa (22).
