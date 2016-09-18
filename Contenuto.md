## Contenuto

### XHTML Strict

Poichè non era possibile fare assunzioni sui mezzi utilizzati dall’utenza si è utilizzato HTML Strict per massimizzare la retrocompatibilità.

### Utilizzo corretto dei tag

Il contenuto è completamente separato dalla presentazione e dal comportamento. Si è creato in prima istanza solo il contenuto come codice XHtml. Il codice css è stato aggiunto in un momento successivo, allegando un file apposito tramite i tag meta.Il riferimento al contenuto viene effettuato solamente tramite appositi id, classi e
elementi del codice html.

### Le immagini

Le immagini vengono inserite nel codice html solamente se **utili al contenuto** della pagina. Qualora costituiscano un abbellimento della presentazione del sito vengono inserite da CSS. Tutte le immagini utili al contenuto presenti nel codice html presentano un **attributo "alt"** che ne esplicita il contenuto a screen reader e motori di ricerca.

### La lingua

La lingua utilizzata nel sito è specificata nei tag meta per il contenuto in generale. Le parole in altre lingue presenti nel testo sono contrassegnate dall’**attributo "xml:lang"** e inserite in un’apposito **tag span**.










