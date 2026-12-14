---
title: "Importare un file CSV"
navTitle: "Import CSV"
description: "La struttura del file CSV di Sossoldi, un modello da cui partire e il significato di ogni codice di errore dell'import."
lead: "La struttura del file CSV di Sossoldi, un modello da cui partire e il significato di ogni codice di errore dell'import."
order: 35
updated: "2026-12-14"
source_hash: "3d7ecf6221ba374575d319a26e75bd3aae306eca4f9bfecc28c17e834f1a7aa0"
---

Sossoldi può importare un file CSV da **Impostazioni → Importa/Esporta → Importa dati → Da CSV di Sossoldi**. Il file è un backup completo dei tuoi dati, con una riga per ogni record: conti, categorie, transazioni, transazioni ricorrenti, budget e valute stanno tutti nello stesso file.

Prima di scrivere qualsiasi cosa, Sossoldi controlla l'intero file. Se qualcosa non va, **non viene importato nulla**: l'app elenca ogni problema con la riga, la colonna e un codice di errore. Ogni codice è spiegato più sotto, in [Codici di errore](#codici-di-errore).

## Prima di iniziare

- **Parti da un export.** Il modo più semplice per avere un file valido è esportare i tuoi dati (**Impostazioni → Importa/Esporta → Esporta dati → CSV di Sossoldi**), modificarli e importarli di nuovo. Se parti da zero, scarica il [modello](#modello).
- **L'import sostituisce tutti i tuoi dati.** Tutti i conti, le categorie, le transazioni, le transazioni ricorrenti e i budget presenti nell'app vengono cancellati e sostituiti dalle righe del file. Le valute sono l'unica eccezione: se il file non ha righe `currency`, restano quelle già presenti nell'app.
- **Modifica il file con un editor di testo.** Quando salvano, i fogli di calcolo spesso riscrivono le date nel formato locale (per esempio `11/27/26 13:24`), e queste date vengono rifiutate con [CSV-DATE-INVALID](#csv-date-invalid). Se usi un foglio di calcolo, controlla le colonne con le date prima di importare.

## Struttura del file

- **Prima riga:** i nomi delle colonne. Uno di questi deve essere `table_name`.
- **Ogni altra riga:** un record. La cella `table_name` dice a quale tabella appartiene, e si compilano solo le colonne di quella tabella; le altre restano vuote.
- **Separatore:** virgola (`,`), punto e virgola (`;`) o tabulazione. Sossoldi usa quello che trova nella prima riga.
- **Codifica:** UTF-8 (con o senza BOM) oppure Latin-1. Sono accettati sia i fine riga Windows (`CRLF`) sia quelli Unix (`LF`).

## Formato dei valori

| Tipo | Formato |
|---|---|
| Date | `AAAA-MM-GG`, eventualmente seguito dall'ora: `2026-01-31`, `2026-01-31 12:00:00`, `2026-01-31T12:00:00.000` |
| Numeri | punto come separatore decimale, nessun separatore delle migliaia: `1250.50` |
| Importi | sempre positivi: la direzione la dà il tipo |
| Tipo di transazione | `OUT` (uscita), `IN` (entrata), `TRSF` (trasferimento) |
| Tipo di categoria | `OUT` (uscita), `IN` (entrata) |
| Ricorrenza | `DAILY`, `WEEKLY`, `MONTHLY`, `BIMONTHLY`, `QUARTERLY`, `SEMESTER`, `ANNUAL` |
| Colonne sì/no | `1` (sì) o `0` (no): `active`, `mainAccount`, `countNetWorth`, `recurring`, `mainCurrency` |
| Id | numeri interi maggiori di 0, unici all'interno di ogni tabella |
| Cella vuota | nessun valore |

### Collegamenti tra tabelle

Le righe si richiamano tra loro tramite l'id, e la riga richiamata deve trovarsi nello stesso file:

- `idBankAccount` e `idBankAccountTransfer` usano l'`id` di una riga `bankAccount`;
- `idCategory` e `parent` usano l'`id` di una riga `categoryTransaction`.

Un trasferimento (`TRSF`) ha bisogno di entrambi i conti: `idBankAccount` è il conto da cui escono i soldi, `idBankAccountTransfer` quello in cui entrano. Entrate e uscite lasciano vuoto `idBankAccountTransfer`.

## Tabelle e colonne

Le colonne segnate con **\*** sono obbligatorie: una riga di quella tabella non può lasciarle vuote, e la colonna deve essere presente nella prima riga. Le altre possono restare vuote.

| Tabella | Colonne |
|---|---|
| `bankAccount` | `id`, `name`\*, `symbol`\*, `color`\*, `startingValue`\*, `active`\*, `mainAccount`\*, `countNetWorth`, `position`, `createdAt`\*, `updatedAt`\*, `deletedAt` |
| `categoryTransaction` | `id`, `name`\*, `type`\*, `symbol`\*, `color`\*, `note`, `parent`, `position`, `createdAt`\*, `updatedAt`\*, `deletedAt` |
| `transaction` | `id`, `date`\*, `amount`\*, `type`\*, `note`, `idCategory`, `idBankAccount`\*, `idBankAccountTransfer`, `recurring`\*, `idRecurringTransaction`, `createdAt`\*, `updatedAt`\* |
| `recurringTransaction` | `id`, `fromDate`\*, `toDate`, `amount`\*, `type`, `note`\*, `recurrency`\*, `idCategory`\*, `idBankAccount`\*, `lastInsertion`, `createdAt`\*, `updatedAt`\* |
| `budget` | `id`, `idCategory`\*, `name`\*, `amountLimit`\*, `active`\*, `createdAt`\*, `updatedAt`\* |
| `currency` | `id`, `symbol`\*, `code`\*, `name`\*, `mainCurrency`\* |

Un export contiene anche colonne e tabelle usate dalla sincronizzazione bancaria (`ebAccountUid`, `iban`, `lastSyncAt`, `bankConnection`, …). Lasciale come sono state esportate, oppure vuote in un file scritto da te.

## Modello

[Scarica il modello](/assets/docs/csv-import/sossoldi_template.csv) (`sossoldi_template.csv`). Contiene un conto, una categoria di uscita e una spesa di 25.50 in quella categoria, con le stesse colonne di un export, e si importa senza errori. Sostituisci le righe di esempio con le tue e aggiungi tutte le righe che ti servono.

## Codici di errore

Ogni problema trovato nel file viene segnalato con un codice. Quando lo stesso problema si ripete nella stessa colonna, le righe vengono raggruppate: `Rows 6, 7, 8 and 2 more (transaction), column "date"` (la posizione e il messaggio di ogni errore sono in inglese, in qualsiasi lingua sia l'app). L'app mostra i primi cinque problemi: correggili e importa di nuovo per vedere i successivi.

### CSV-FILE-EMPTY

Il file è vuoto, oppure ha la prima riga ma nessun record. Controlla di aver scelto il file giusto.

### CSV-HEADER-TABLE-MISSING

La prima riga non ha la colonna `table_name`, oppure la prima riga non è l'elenco dei nomi delle colonne. Copia la prima riga da un export o dal [modello](#modello).

### CSV-HEADER-DUPLICATE

Lo stesso nome di colonna compare due volte nella prima riga. Togli una delle due colonne.

### CSV-ROW-LENGTH

La riga ha più o meno valori delle colonne presenti nella prima riga. Di solito significa un separatore in più o in meno, oppure una nota che contiene una virgola senza essere racchiusa tra virgolette doppie (`"Cena, bevande"`).

### CSV-TABLE-UNKNOWN

La cella `table_name` è vuota o non è una delle tabelle di Sossoldi. I nomi distinguono maiuscole e minuscole: `bankAccount`, `categoryTransaction`, `transaction`, `recurringTransaction`, `budget`, `currency`.

### CSV-COLUMN-UNKNOWN

La riga ha un valore in una colonna che la sua tabella non ha, per esempio un `amount` in una riga `bankAccount`. Lascia vuota quella cella. Vedi [Tabelle e colonne](#tabelle-e-colonne).

### CSV-COLUMN-MISSING

Nella prima riga manca una colonna obbligatoria per una tabella presente nel file. Viene segnalata una volta per tabella: aggiungi la colonna alla prima riga e compilala nelle righe di quella tabella.

### CSV-VALUE-MISSING

Una colonna obbligatoria è presente nella prima riga, ma in questa riga la cella è vuota. Compilala.

### CSV-NUMBER-INVALID

La cella deve contenere un numero. Usa il punto come separatore decimale e nessun separatore delle migliaia: `1250.50`, non `1.250,50`.

### CSV-INTEGER-INVALID

La cella deve contenere un numero intero, come un colore, una posizione o l'id di un'altra riga.

### CSV-BOOLEAN-INVALID

Le colonne sì/no accettano solo `1` (sì) e `0` (no).

### CSV-DATE-INVALID

La data non è nel formato `AAAA-MM-GG`, oppure non esiste (per esempio `2026-02-30`). Rientrano in questo caso anche le date riscritte da un foglio di calcolo, come `11/27/26 13:24`: riportale nella forma `2026-11-27 13:24:00`.

### CSV-VALUE-NOT-ALLOWED

La colonna accetta solo un elenco fisso di codici, come il tipo di transazione (`OUT`, `IN`, `TRSF`) o la ricorrenza. Il messaggio elenca i codici ammessi, che distinguono maiuscole e minuscole.

### CSV-ID-DUPLICATE

Due righe della stessa tabella hanno lo stesso `id`. Ogni id deve essere unico all'interno della sua tabella; righe di tabelle diverse possono avere lo stesso id.

### CSV-ID-INVALID

L'`id` è zero o negativo. Usa un numero intero maggiore di 0.

### CSV-AMOUNT-NEGATIVE

L'importo di una transazione o di una transazione ricorrente è negativo. Scrivi l'importo senza segno e usa il tipo per la direzione: `OUT` per un'uscita, `IN` per un'entrata.

### CSV-ACCOUNT-NOT-FOUND

La riga richiama un id di conto che non è tra le righe `bankAccount` del file. Dato che l'import sostituisce tutti i tuoi dati, anche il conto deve essere nel file: aggiungi la sua riga o correggi l'id.

### CSV-CATEGORY-NOT-FOUND

La riga richiama un id di categoria che non è tra le righe `categoryTransaction` del file. Aggiungi la categoria o correggi l'id.

### CSV-CATEGORY-PARENT-LOOP

Una categoria è genitore di se stessa, direttamente o attraverso altre categorie (A dentro B, B dentro A). Svuota la cella `parent` di una delle due.

### CSV-TRANSFER-DESTINATION-MISSING

Un trasferimento (`TRSF`) non ha il conto di destinazione. Compila `idBankAccountTransfer` con l'id del conto che riceve i soldi.

### CSV-TRANSFER-DESTINATION-UNEXPECTED

Un'entrata o un'uscita ha un conto di destinazione. Ce l'hanno solo i trasferimenti: svuota `idBankAccountTransfer`, oppure cambia il tipo in `TRSF`.

### CSV-MAIN-ACCOUNT-MULTIPLE

Più di un conto ha `mainAccount` a `1`. Lascia `1` su un solo conto e metti gli altri a `0`.

### CSV-MAIN-CURRENCY-MULTIPLE

Più di una valuta ha `mainCurrency` a `1`. Lascia `1` su una sola valuta e metti le altre a `0`.

### CSV-DATABASE-REJECTED

La riga ha superato tutti i controlli precedenti, ma il database l'ha rifiutata. Il messaggio contiene l'errore del database. Se il file non è stato modificato a mano, [apri una issue](https://github.com/RIP-Comm/sossoldi/issues) e allega il messaggio.
