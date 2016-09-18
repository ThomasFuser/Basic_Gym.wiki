## Presentazione

### Schema dei colori

**Colori safe**: I colori utilizzati nel sito sono esclusivamente colori safe, per massimizzare la resa del sito con ogni tipo di browser. In particolare sono stati usati

|**Colori Safe utilizzati**|
--- |
#000 |
#333 |
#CCC |
#EEE |
#FFF |
#FFCC33 |

**Colore e convenzioni per i link** :
* **Link non visitati: #FFCC33** è stato utilizzato per i link per massimizzare il contrasto con #000, #333 ed essere distinguibile dal colore dei link visitati. Inoltre per adeguarsi alle convenzioni i link utilizzano **testo sottolineato**.
* **Link visitati :#FFF** è stato utilizzato per i link visitati. Questi mantengono il testo sottolineato cambiando solamente colore da #FFCC33 a #FFF.

## Color blindness test

Per l’accessibilità relativa al daltonismo o alla difficoltà di visualizzare i colori è stato usato lo strumento online presente in questo [link](http://www.color-blindness.com/coblis-color-blindness-simulator/) .

## Test del contrasto

Il contrasto tra testo e sfondo è stato verificato attraverso il sito presente in questo [link](http://webaim.org/resources/contrastchecker/) ottenendo un una **valutazione WCAG AAA** per tutte le combinazioni utilizzate per sia **testo di grandezza normale che grande**.

## Dimensioni e unità di misura

La dimensione del testo viene specificata in **em** e le dimensioni degli elementi della pagina vengono specificate in percentuale qual ora debbano dipendere dalla dimensione dello schermo e in em quando devono dipendere dalla dimensione del font preferito dall’utente.

## Presentazione per dispositivi Mobile

La presentazione del sito viene adattata alla dimensione dello schermo del dispositivo utilizzato per accedervi. Per schermi di dimensioni ridotte la presentazione viene riadattata in modo da sfruttare al meglio lo spazio disponibile e rendere accessibili i contenuti.

**Tabella orario**: L’orario viene presentato sotto forma di tabella. Accedendo al sito da mobile il contenuto viene presentato in modo da renderlo accessibile anche da un piccolo schermo. Il contenuto della pagina e il codice Html non viene modificato e resta accessibile, preservando la completa separazione tra presentazione e contenuto.

**Spazio ai contenuti**: Per tutte le pagine del sito, nella versione mobile viene ridotto lo spazio destinato alle immagini e in caso di schermi particolarmente ridotti queste vengono nascoste, lasciando spazio al testo e al contenuto, prioritari per l’utente. I margini vengono eliminati e tutto lo spazio disponibile viene utilizzato per i contenuti delle pagine.

**Menu mobile**: Il menu nella versione mobile del sito viene trasformato in un tasto che utilizza l’icona classica, utilizzata anche dai browser per indicare il menu. Il codice html della pagina non viene modificato, si tratta solamente della presentazione. Il menu mobile viene posizionato in alto a destra, la posizione considerata più accessibile da dispositivi mobile. Per motori di ricerca particolarmente obsoleti, che non supportano particolari funzionalità CSS il menu resta comunque visibile come nella modalità desktop.

## CSS3 e retrocompatibilità

Il CSS3 offre numerose possibilità per un web designer attento all’estetica della propria pagina. Si è deciso pertanto di non limitarsi al CSS2, ma le scelte adottate massimizzano non solo la retrocompatibilità del sito e dei contenuti ma anche dell’aspetto grafico. Le regole CSS3 vengono utilizzate per dare un’aspetto maggiormente curato nei dettagli al sito che risulta esteticamente gradevole in ogni caso. Tali regole vengono sempre
posizionate a fine blocco per non impedire che l’interpretazoine delle altre regole del blocco sia compromessa.










