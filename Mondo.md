Gli agenti _Person_ si muovono in una rappresentazione schematizzata a grafo di una città, secondo una struttura a lattice connessa e completa dove i nodi sono gli edifici **Building** e gli archi sono strade **Road**.\
Tale struttura è generata da un istanza della classe **World** mediante la libreria _Jung_ e offre funzionalità necessarie alla navigazione del grafo come:
* Trovare il percorso minimo tra due nodi del grafo
* Trovare la distanza minima tra due nodi del grafo
* Trovare particolari nodi nel grafo
* Generare percorsi verso nodi casuali
* Selezionare nodi casuali nel grafo
***
Sia **Road**,**Building** e **Business** sono sottoclassi della classe **Location** atta ad individuare un generico luogo nella mappa, mediante identificativo _location_ e distanza media di distanziamento sociale _density_ .\
I **Business**, ovvero i luoghi di lavoro e di svago, possono essere di tipo _Ospedale_, _Supermarket_ e _Parco_ mentre tutti gli altri **Building** sulla mappa sono adibiti ad abitazioni per famiglie di agenti Person; Ciascuno di essi è generato dall'apposito agente **Factory** associato. 