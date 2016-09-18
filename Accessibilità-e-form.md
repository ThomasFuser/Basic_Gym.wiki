## Errori nell’ inserimento dei dati

La gestione degli errori nei form avviene su due livelli:

* **Controlli lato client: javascript** effettuato on-bleur per evitare all’ utente di dover inviare il form per accorgersi degli errori. 
* **Controlli lato server: perl** tutti i controlli vengono effettuati anche lato server, in modo da garantire l’integrità del database, l’accessibilità e controlli sull’inserimento di script nocivi anche se l’utente disabilita javascript.

### Segnalazione di errori nei dati inseriti

**Posizione**:  Le segnalazioni degli errori relativamente a inserimento di dati scorretti viene visualizzato in un **tag span** posizionato il più vicino possibile alla casella di inserimento dei dati che ha scatenato l’errore. Questo per aumentare l’accessibilità e diminuire il sovraccarico congnitivo.

**Segnalazione di errori "precise" e utili alla correzione** : Per l’utente deve essere chiaro il motivo per cui l’inserimento del dato ha scatenato un errore. Pertanto si cerca di specificare chiaramente e in modo preciso perchè l’inserimento non è corretto e risulta semplice correggere l’errore: si aumenta così l’accessibilità e diminuire il sovraccarico cognitivo.

**Convenzioni interne per la presentazione degli errori** : Per rendere evidenti gli errori rispetto al resto del testo e degli elementi della pagina viene utilizzata una presentazione apposita per questi ultimi omogenea per tutti i form del sito, in modo da non rompere le convenzioni interne.

**Mantenimento dei dati inseriti in caso di errore** : Nel caso in cui un campo dati scateni un’errore l’utente non è costretto a reinserire tutti i dati ma è sufficiente che corregga l’inserimento precedente in corrispondenza dell’errore.

##Form di grandi dimensioni: la registrazione

La **registrazione** richiede l’inserimento di un notevole numero di dati. Per questo motivo il form è stato spezzato in una successione di form per non scoraggiare l’utente e rendere più semplice la segnalazione dei dati e rendere più piacevole l’esperienza all’ utente.

**Passaggio dei parametri** : Per il passaggio dei parametri vengono utilizzati i **campi hidden** .

**Quanto manca?** L’utente deve sapere a che punto si trova nel processo di registazione. Per questo viene indicato in alto, a fianco del titolo del form quanti form restano da compilare.

















