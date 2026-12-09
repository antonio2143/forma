# Forma

Tracker per la palestra, in italiano, per mobile e desktop. È un'unica pagina `index.html`, senza build e senza dipendenze da installare.

## Cosa fa

- **Oggi**: modello umano 3D che mostra i muscoli allenati negli ultimi 7 giorni, statistiche, livello e grafico del volume.
- **Schede**: crea, modifica ed elimina schede di allenamento. Nella creazione scegli il muscolo toccando il modello 3D.
- **Allenati**: registra kg e ripetizioni di ogni serie, con timer di recupero e riepilogo finale (XP, record).
- **Classifica**: leghe a materiali (Ferro, Bronzo, Argento, Oro, Platino, Diamante) con barra XP, podio e lista tra amici.
- **Amici**: ricerca per nome o codice, richieste, rimozione.
- Tema chiaro e scuro, effetti parallasse e profondità.

## Come si usa

Apri `index.html` in un browser. Per averla online, abilita GitHub Pages sul ramo `main` (Settings → Pages).

## Note

- I dati (schede, allenamenti, tema) si salvano nel `localStorage` del browser, quindi restano sul dispositivo.
- Gli amici sono profili di esempio: per confrontarti con persone reali serve un archivio condiviso, che questa versione non ha.
- Il modello 3D è costruito in codice con [three.js](https://threejs.org/) (caricato da CDN). Font: Barlow e Barlow Condensed da Google Fonts.
