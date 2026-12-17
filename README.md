# Allerta Consumatori — dati aperti dei richiami alimentari

[English below](#english)

Tutti gli avvisi di **richiamo di prodotti alimentari** pubblicati dal Ministero della Salute, in due file:

- [`richiami.json`](richiami.json): un oggetto con `source`, `license`, `disclaimer`, `fields` e l'elenco `recalls`;
- [`richiami.csv`](richiami.csv): le stesse colonne, UTF-8 con BOM (si apre bene in Excel), gli elenchi uniti con ` | `.

I file si aggiornano da soli ogni ora, dallo stesso giro che pubblica il canale Telegram
[t.me/allertaconsumatori](https://t.me/allertaconsumatori). Si fa un commit solo quando i dati cambiano: la storia del
repository è il registro delle modifiche.

## Cosa c'è

Una riga per **avviso del Ministero**, ordinate per data e id, revoche comprese. Lo storico è completo: ci sono tutti
gli avvisi dell'archivio, anche quelli che non abbiamo letto.

| Campo | Significato |
|---|---|
| `id` | id dell'avviso sul sito del Ministero (stabile) |
| `published` | data di pubblicazione, `AAAA-MM-GG` |
| `title` | titolo dell'avviso sul sito |
| `brand` | marca, come la mostra il canale; per gli avvisi non letti è quella scritta dal Ministero, ripulita |
| `reason_category` | categoria del motivo secondo il Ministero (microbiologico, chimico, allergeni…) |
| `is_revocation` | `true` se l'avviso revoca un richiamo precedente |
| `notice_url` | pagina dell'avviso sul sito del Ministero |
| `pdf_urls` | link ai PDF ufficiali |
| `verified` | `true` se i campi letti dal PDF sono pubblicati (vedi sotto) |
| `verified_by` | `pdf_text` (valori ritrovati identici nel testo del PDF) o `human` (confermati a mano); vuoto se `verified` è `false` |
| `product` | denominazione di vendita |
| `lots` | lotti |
| `all_lots` | `true` quando il modulo dice «tutti i lotti» |
| `expiry_dates` | date di scadenza o termini minimi di conservazione come stampati, con «dal … al …» quando c'è un intervallo |
| `net_quantity` | peso o volume |
| `reason` | motivo del richiamo come scritto nel modulo |

## Perché molti campi sono vuoti

**Precisione prima di tutto.** I campi `product`, `lots`, `all_lots`, `expiry_dates`, `net_quantity` e `reason`
vengono dal PDF del richiamo. Un modello li legge, poi il programma controlla ogni valore sul testo del PDF ufficiale.
Il campo si pubblica solo se il richiamo è uscito sul canale con quei dati, e i dati sono stati ritrovati identici nel
testo del PDF oppure confermati a mano da una persona. In tutti gli altri casi (avviso non letto, valore non trovato nel
testo, richiamo da controllare o scartato) i campi restano vuoti e `verified` è `false`: un dato incerto non si
pubblica.

Inoltre:

- il peso o volume compare solo se è stato verificato o confermato a mano;
- un testo che contiene un numero di telefono o un indirizzo email resta vuoto (titolo, marca, prodotto, motivo);
- non ci sono i campi del modulo che possono contenere dati di persone (produttore, sede dello stabilimento,
  avvertenze);
- non ci sono foto, loghi né copie dei PDF, per scelta: solo i link testuali agli originali.

## Licenza e citazione

I dati sono rilasciati con licenza [CC BY 4.0](LICENSE). La fonte è il Ministero della Salute, i cui contenuti sono in
CC BY 4.0. Chi riusa i dati citi:

> Fonte: Ministero della Salute, www.salute.gov.it (CC BY 4.0), elaborazione Allerta Consumatori
> (github.com/francescocagnetta/allerta-consumatori-dati)

## Avvertenza

Progetto indipendente, **non affiliato al Ministero della Salute**. I dati sono a scopo informativo: in caso di
differenze fa fede sempre l'avviso ufficiale pubblicato su [salute.gov.it](https://www.salute.gov.it/).

## Segnalare un errore

Apri una [issue](https://github.com/francescocagnetta/allerta-consumatori-dati/issues) con l'`id` dell'avviso e il
campo sbagliato.

## Il codice

Il programma che produce questi file è nel repository
[allerta-consumatori](https://github.com/francescocagnetta/allerta-consumatori) (AGPL-3.0), modulo
`src/allerta/dataset.py`.

---

## English

**Allerta Consumatori open data**: every **food recall** notice published by the Italian Ministry of Health, in two
files:

- [`richiami.json`](richiami.json): an object with `source`, `license`, `disclaimer`, `fields` and the `recalls` list;
- [`richiami.csv`](richiami.csv): the same columns, UTF-8 with BOM, lists joined with ` | `.

The files update automatically every hour, from the same run that feeds the Telegram channel
[t.me/allertaconsumatori](https://t.me/allertaconsumatori). A commit is made only when the data changes, so the
repository history is the change log. Field names are in English; values are in Italian, as in the source.

### What is in it

One row per **Ministry notice**, sorted by date and id, revocations included. The history is complete: every notice in
the Ministry archive is listed, including the ones we have not read.

| Field | Meaning |
|---|---|
| `id` | notice id on the Ministry website (stable) |
| `published` | publication date, `YYYY-MM-DD` |
| `title` | notice title on the website |
| `brand` | brand as shown on the channel; for unread notices, the Ministry's brand field, cleaned up |
| `reason_category` | Ministry's reason category (microbiological, chemical, allergens…) |
| `is_revocation` | `true` if the notice revokes an earlier recall |
| `notice_url` | notice page on the Ministry website |
| `pdf_urls` | links to the official PDFs |
| `verified` | `true` if the fields read from the PDF are published (see below) |
| `verified_by` | `pdf_text` (values found verbatim in the PDF text) or `human` (confirmed by hand); empty when `verified` is `false` |
| `product` | product name |
| `lots` | lot numbers |
| `all_lots` | `true` when the form says "all lots" |
| `expiry_dates` | use-by / best-before dates as printed, with "dal … al …" (from … to …) for ranges |
| `net_quantity` | weight or volume |
| `reason` | recall reason as written in the form |

### Why many fields are empty

**Accuracy first.** `product`, `lots`, `all_lots`, `expiry_dates`, `net_quantity` and `reason` come from the recall
PDF. A model reads them, then the program checks every value against the text of the official PDF. They are published
only when the recall went out on the channel with that data, and the data was either found verbatim in the PDF text or
confirmed by a person. In every other case (notice not read, value not found in the text, recall held for review or
discarded) the fields are empty and `verified` is `false`: uncertain data is never published.

Also:

- weight or volume appears only when verified or confirmed by hand;
- any text containing a phone number or an email address is left empty (title, brand, product, reason);
- form fields that may contain personal data (manufacturer, plant address, warnings) are not included;
- no photos, logos or copies of the PDFs, by choice: only text links to the originals.

### License and attribution

The data is released under [CC BY 4.0](LICENSE). The source is the Italian Ministry of Health, whose content is
CC BY 4.0. Please cite:

> Source: Ministero della Salute, www.salute.gov.it (CC BY 4.0), processed by Allerta Consumatori
> (github.com/francescocagnetta/allerta-consumatori-dati)

### Disclaimer

Independent project, **not affiliated with the Italian Ministry of Health**. The data is for information only: the
official notice on [salute.gov.it](https://www.salute.gov.it/) always prevails.

### Reporting an error

Open an [issue](https://github.com/francescocagnetta/allerta-consumatori-dati/issues) with the notice `id` and the
wrong field.

### The code

The program that builds these files is in
[allerta-consumatori](https://github.com/francescocagnetta/allerta-consumatori) (AGPL-3.0), module
`src/allerta/dataset.py`.
