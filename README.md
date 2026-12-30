# stockready-offerte

Archivio pubblico delle offerte del sito https://www.stockready.eu.

- `offers.json`: elenco delle offerte (solo dati di vendita: mai fornitore, costo o margine).
- `offers/<CODICE>/<n>.jpg`: foto di ogni offerta.

Il sito legge questo archivio da solo (ogni 5 minuti, oppure subito con /sync.php).
I file vengono scritti da Claude quando prepara un'offerta.
