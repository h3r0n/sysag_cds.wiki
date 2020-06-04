Gli agenti **Person**,che divengono **Worker** se lavorano presso un _Business_ , sono caratterizzati da:
* Una propria abitazione
* Stato delle scorte alimentari
* Stato della malattia COVID-19
* Tempo necessario a consumare le scorte alimentari
* Tempo necessario per percorrere una strada
* Tempo necessario per andare a fare la spesa
* Tempo necessario per ricevere cure in ospedale per altre patologie
* Tempo necessario per svagarsi al parco
* Temperamento dell'agente (coscienzioso o non)
* Probabilità di decedere a causa del virus
* Probabilità di ammalarsi di altre patalogie\
Per ogni agente **Person** vengono quindi calcolate distribuzioni di probabilità atte a determinare l'esito delle interazioni dell'agente; l'ordine e la tipologia di tali interazioni vengono organizzate in una struttura dati assimilabile ad una coda ed eseguiti in sequenza.
***
Il contagio è stato modellato secondo il modello SEIR che ammette per ogni individuo 4 stati quali _SUSCEPTIBLE,EXPOSED,INFECTIOUS,RECOVERED_ .
* _SUSCEPTIBLE_ indica un individuo che non ha ancora contratto il virus
* _EXPOSED_ indica un individuo che si trova in una condizione tale da poter contrarre il virus
* _INFECTIOUS_ indica un individuo che ha contratto il virus e che è contagioso
* _RECOVERED_ indica un individuo che è guarito dall' infezione e non può essere nuovamente contagiato
***
### Contagio
Il contagio può avvenire quando due o più individui,di cui almeno uno contagioso,si trovano nello stesso istante sulla stessa **Road**,**Building** o **Business** e avviene calcolando due eventi conseguenti, quali la probabilità che l'individuo sano e il contagiato si incontrino e la probabilità che l'infezione avvenga.\
La probabilità associata al verificarsi di questi eventi è dipendente da parametri quali il distanziamento sociale associato alla Location in questione e dal valore dei DPI, Dispositivi di Protezione Individuale, indossati dagli individui.
***

