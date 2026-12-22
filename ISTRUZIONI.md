# Aggiornamento del giorno per simonemarino.net

Questo archivio contiene `dati-live.json`: il sito https://simonemarino.net lo legge per mostrare le **Offerte** e gli **Aggiornamenti di viaggio**. Ogni mattina va aggiornato con dati veri. Scrivi tutti i testi in italiano.

Il file ha questa forma (non cambiarla):
```
{ "offerteEsempio": false, "offerteAggiornate": "AAAA-MM-GG", "offerte": [ ... ], "notizie": { "esempio": false, "agg": "AAAA-MM-GG", "voci": [ ... ] } }
```
La data di oggi va presa nel fuso orario Europe/Rome (`TZ=Europe/Rome date +%F`).

## 1. Offerte
Con la ricerca web trova da 4 a 8 offerte di viaggio REALI e attive oggi, per chi parte dall'Italia, preferibilmente per queste destinazioni (id del sito):
new-york roma tokyo kyoto osaka monte-fuji maldive malaga los-angeles liverpool manchester san-francisco parigi miami marbella lanzarote como calabria joshua-tree las-vegas san-diego palm-springs varsavia budapest praga bucarest copenaghen formentera ibiza madrid.
Vanno bene voli andata e ritorno da aeroporti italiani, hotel e pacchetti, da pagine ufficiali di compagnie aeree o siti di offerte affidabili. Offerte varie per destinazione e tipo.

Regole, sempre:
- Non inventare mai prezzi, date o offerte: ogni offerta viene da una pagina letta oggi che mostra quel prezzo.
- Prezzo in euro arrotondato, solo il numero.
- Se ne trovi poche verificabili, mettine meno (anche 2 o 3). Se non ne trovi nessuna, lascia le offerte come sono.
- Scarta offerte scadute o senza un prezzo chiaro.

Ogni offerta:
`{ "tipo":"Volo"|"Hotel"|"Pacchetto", "titolo":"Milano → New York", "dett":"Andata e ritorno, solo bagaglio a mano", "prezzo":389, "quando":"Febbraio – marzo", "andata":"AAAA-MM-GG", "ritorno":"AAAA-MM-GG", "scade":"AAAA-MM-GG", "dest":"new-york", "link":"https://…" }`
- `titolo`: per i voli "Città di partenza → Città di arrivo"; per hotel e pacchetti il luogo e il tipo.
- `dett`: una riga breve su cosa include. `quando`: il periodo in cui vale il prezzo.
- `scade`: fine della promozione indicata dalla fonte; se manca, oggi + 3 giorni.
- `dest`: l'id della destinazione se corrisponde, altrimenti ometti il campo.
- `link`: la pagina dell'offerta verificata.
- Solo voli: `andata` e `ritorno` = date di un viaggio a quel prezzo; se la fonte dà solo un mese, al loro posto `"mese":"AAAA-MM"`. Se partenza o arrivo non sono una città semplice nel titolo, aggiungi `da` e `a` con il codice Skyscanner in minuscolo (es. "mila", "rome", "nap", "nyca", "tyoa", "lond", "agp"). Il sito crea da solo il bottone Skyscanner con il link affiliato.
Poi imposta `offerteEsempio` a false e `offerteAggiornate` a oggi.

## 2. Aggiornamenti di viaggio (`notizie`)
Trova da 4 a 8 novità REALI e recenti (ultimi 14 giorni o valide per le prossime settimane) utili a chi parte dall'Italia: scioperi del trasporto aereo in Italia, nuove rotte da aeroporti italiani, regole su bagagli, documenti e visti (ESTA, ETIAS, ETA UK…), avvisi delle compagnie.
- Mai inventare: ogni voce viene da una pagina letta oggi (fonte ufficiale o testata affidabile), `link` è quella pagina.
- Tieni le voci precedenti ancora valide, massimo 12 in tutto, le più recenti prima; togli quelle superate (es. scioperi passati). Togli le voci di esempio (compagnia "Esempio").
- Ogni voce: `{ "data":"AAAA-MM-GG", "compagnia":"ITA Airways", "tipo":"Sciopero"|"Nuova rotta"|"Regole"|"Bagagli"|"Documenti"|"Avviso", "titolo":"…", "testo":"due righe: cosa cambia, da quando, per chi", "link":"https://…" }`
- Imposta `notizie.esempio` a false e `notizie.agg` a oggi. Se non trovi novità verificabili, lascia `notizie` com'è.

## 3. Controllo e salvataggio
- Verifica che il file sia JSON valido: `python3 -m json.tool dati-live.json > /dev/null`. Se non lo è, correggilo.
- Salva la modifica direttamente sul ramo `main` (commit "Aggiornamento del giorno AAAA-MM-GG" e push su main). Non aprire pull request e non creare altri rami.
- Non modificare altri file oltre a `dati-live.json`.

## Alla fine
Scrivi un breve riepilogo: offerte inserite (titolo, prezzo, fonte) e aggiornamenti aggiunti (titolo e fonte).
