# Sito di Dj Ruben G.

Sito statico in una sola pagina (`index.html`) con foto e video in `media/`.

Sezioni: apertura con firma animata e video di sfondo, mix, servizi per tipo di evento (sport, moda e aziende, feste private), date, chi sono, contatti con modulo di booking.

## Da completare prima della pubblicazione

- Date degli eventi, mix, testi e contatti sono ancora di esempio.
- Il modulo di contatto non invia ancora: va collegato a un servizio (per esempio Formspree o Netlify Forms).
- I player dei mix vanno sostituiti con quelli di SoundCloud o Mixcloud.

## Aggiornare le date (area riservata)

Le date stanno nel file `data/eventi.json`. Il sito lo legge a ogni visita: date future nell'elenco e nella striscia che scorre, date passate nell'archivio.

Per modificarle senza toccare il codice c'è la pagina `admin/` (per esempio `https://marcogialdi.github.io/DJRubenGianmoena/admin/`):
- si entra con una **chiave di accesso** (un token GitHub "fine-grained" limitato a questo repository, permesso *Contents: Read and write*);
- si aggiungono, modificano o eliminano le date e si preme **Pubblica sul sito**;
- la pagina salva `data/eventi.json` nel repository e GitHub Pages aggiorna il sito in 1-2 minuti.

Il pulsante "Prova senza salvare" permette di provare la pagina senza chiave.

## Cartelle

- `data/eventi.json`: le date degli eventi.
- `admin/`: pagina riservata per aggiornare le date.
- `media/`: firma, foto e video (senza audio, in bianco e nero).
- `archivio/`: bozze precedenti (v1 e v2 a colori), solo come riferimento.

Per vederlo in locale basta aprire `index.html` nel browser.
