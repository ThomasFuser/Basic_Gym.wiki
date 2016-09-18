Di seguito è presente la struttura data al sito e, da come si può vedere, tutte le pagine vengono create nelle cgi nonostante la natura statica di alcune di esse come ad esempio la pagina contenuta in `cardio.cgi`; un **approccio migliore** è quello di dividere pagine con una natura statica da quelle con una natura dinamica rendendo cgi solamente le ultime.

## cgi-bin

* `index.cgi`
* `form_reg1.cgi` gestione dei controlli del primo form di registrazione.
* `form_reg2.cgi` gestione dei controlli del secondo form di registrazione.
* `form_reg3.cgi` gestione dei controlli del terzo form di registrazione.
* `form_reg4.cgi` gestione dei controlli del quarto form di registrazione e inserimento dei dati utente nel database.
* `corsi.cgi` pagina di paroramica dei corsi.
* `cardio.cgi` pagina di descrizione corsi cardio-fitness.
* `soft.cgi` pagina di descrizione corsi soft-fitness.
* `orario.cgi` orario dei corsi.
* `prezzi.cgi` prezzi (utente non loggato, utente loggato e amministratore).
* `login.cgi` gestione login.
* `login_admin.cgi` gestione login amministratore.
* `logout.cgi` gestione logout.
* `utente.cgi` pagina di riepilogo profilo utente e abbonamenti acquistati.
* `riepilogoAggiunta.cgi` gestione del riepilogo di aggiunta di un abbonamento (amministratore).
* `reipilogoModificaAbbonamento.cgi` gestione del riepilogo di modifica di un abbonamento (amministratore).
* `registrazione.cgi` pagina di registrazione.
* **util**: 
 + `html_util.pm` stampa di header e meta tag, footer, menu di primo e secondo livello, breadcrumb.
 + `html_content.pm` funzioni di stampa dei contenuti html delle pagine utente.
 + `html_content_admin.pm` di stampa dei contenuti html delle pagine amministratore.
 + `base_util.pm` stampa dei form di registrazione.
 + `db_util.pm` funzioni di utilità di lettura e scrittura del database.

## public_html

* `index.html` pagina che effettua il redirect alla pagina index.cgi.
* **css**:
 + `style.css` css versione desktop e mobile.
 + `print.css` css per la stampa.
* **js**:
 + `registrationLong.js` controlli lato client.

## data

* `schema.xsd` schema dei dati.
* `utente.xml` database dei dati degli utenti registrati.
* `prezzi.xml` database degli abbonamenti offerti dalla palestra.
* `admin.xml` dati amministratore.
