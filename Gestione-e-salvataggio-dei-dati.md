## Gestione e salvataggio dei dati

### Lo schema dei dati

Lo schema per i dati è stato modellato secondo il **modello "tende alla veneziana"** per consentire maggiore flessibilità e la possibilità di dichiarare più di un elemento radice. In questo modo un unico schema riusciva a raccogliere tutti i tipi necessari a modellare i dati.

**XmlSchema e date** Per i tipi "data" si è scelto di utilizzare il **tipo predefinito** fornito dall’**XmlSchema**. In questo modo era possibile avere un controllo sul contenuto dello schema. Le date vengono pertanto trasformate in un apposito formato in lettura e scrittura attraverso il linguaggio Perl.

### Il database: le istanze dello schema

Per il salvataggio dei dati si è preferito mantenere separati i dati relativi agli utenti, agli amministratori e agli abbonamenti della palestra. Questa scelta è stata necessaria per mantenere flessibili le funzionalità offerte dal sito e aumentarne la manutenibilità. La coerenza tra il contenuto delle varie parti del database è garantita dalla definizione di un’unico schema.
Inoltre è importante notare una **limitazione** nel modo con cui vengono salvati e gestiti i dati sensibili degli utenti e in particolar modo le password: non è stato scelto di implementare alcun meccanismo di protezione in quanto il progetto, essendo accademico, poneva l'attenzione su alcuni aspetti trascurandone altri, nonostante la loro grande importanza.

### Validazione delle pagine

Le pagine in codice html sono state validate attraverso il validatore presente in questo [link](https://validator.w3.org/) .
Anche il codice CSS è stato validato attraverso questo servizio online. Gli schemi XML e le relative istanze sono state validate attraverso strumenti online e strumenti forniti dall’ **editor Notepad++**.