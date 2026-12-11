# 🐾 Il mistero della zampa scomparsa - Vita da Cani

Gioco per eventi: ogni partita è un'indagine diversa (10 storie, 5 stanze ciascuna) e alla fine compare un cane del rifugio, con foto e scheda, scelto a caso tra i 146 presenti nelle schede ufficiali.

## File

- `index.html`: il gioco (interfaccia, storie, meccanismi).
- `dogs.js`: i 146 cani (nome, foto, sesso, età, razza, carattere, storia, link alla scheda).

Tenere i due file nella stessa cartella.

## Pubblicazione su GitHub Pages

1. Crea un repository pubblico su GitHub.
2. Carica `index.html`, `dogs.js` e `README.md` nella radice.
3. Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

## Gettoni (donazione prima di giocare)

Il gioco si apre con una schermata gettone: chi partecipa fa un'offerta e riceve un codice.

1. Apri `index.html` e imposta `DONATION_URL` con la pagina donazioni reale.
2. Genera i codici, ad esempio con Python:
   ```python
   import secrets
   print([f"VDC-{secrets.token_hex(3).upper()}" for _ in range(100)])
   ```
3. Incolla i codici in `TOKEN_CODES` (in `index.html`) e togli `"DEMO-GIOCA"`.
4. Consegna un codice per ogni offerta ricevuta. Lo staff tiene l'elenco dei codici già usati.

Limiti da sapere: il controllo avviene nel browser. Chi legge il sorgente vede i codici, e il blocco dei codici già usati vale solo sullo stesso dispositivo. Per un evento è un deterrente, non una vera sicurezza. Se servisse più rigore, i codici andrebbero verificati su un server.

## Struttura di una partita

- Schermata gettone → intro della storia → 5 stanze → finale con il cane.
- Le 4 stanze della storia sono scelte da 9 meccanismi: codice dalla cassetta, collare con lettere mancanti, cronologia della notte, differenze tra due scene, ritratto a tessere scorrevoli, griglia di parole nascoste, mini cruciverba, coppie di memoria, indovinelli. L'ultima stanza è sempre l'anagramma del nome del cane, che apre il finale.
- Il timer conta il tempo in avanti: non c'è una scadenza, quindi il gioco dura circa 5 minuti per chi risolve le stanze.

## Personalizzazione

- Storie: array `STORIES` in `index.html`.
- Indovinelli: array `RIDDLES`.
- Cani: `dogs.js`. Le schede vengono da Vita da Cani e alcune sono vuote sul sito (12 cani senza informazioni, mostrati con la foto e il link). Per aggiornarle, correggi i campi del cane o rigenera il file.

## Crediti

Foto, nomi e schede dei cani appartengono a [Vita da Cani ODV](https://www.vitadacani.org/gli-animali/cani-da-adottare/). Le illustrazioni sono SVG disegnate per il gioco.
