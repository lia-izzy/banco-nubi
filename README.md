# Banco Nubi

Pagina web per astrofili del Nord Italia. Mette a confronto le previsioni di nubi di più modelli meteo, mostra un semaforo "stanotte si esce?", stima il rischio nebbia e tiene un diario delle serate nel browser.

È un prototipo non commerciale.

## Aprire

Doppio clic su `prototipo/index.html`, oppure `npx serve prototipo` e poi http://localhost:3000.

Non servono installazioni né chiavi. Se il servizio meteo non risponde, la pagina mostra dati di esempio (etichetta `dati di esempio`).

## Dati e privacy

- Previsioni: [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0), modelli ARPAE/ItaliaMeteo, DWD, Météo-France, ECMWF.
- Il diario resta nel browser di chi lo compila (`localStorage`). La pagina non ha account, server o database.
- Il diario è legato all'indirizzo da cui si apre la pagina: quello del file sul computer e quello pubblicato online sono separati.

## Pubblicazione

Il file `.github/workflows/pages.yml` pubblica su GitHub Pages solo la cartella `prototipo/`, a ogni push sul ramo `main`. Nel repository va scelto, in Settings > Pages, Source: GitHub Actions.
