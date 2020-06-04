La simulazione virtuale del contagio da COVID-19 viene avviata da un tipo particolare di _agente super partes_ denominato appunto **Simulazion**.
Tale agente elabora innanzitutto gli argomenti passati da linea di comando volti a caratterizzare i parametri della simulazione:
1. Numero di PERSON
2. Probabilità di creare persone SUSCEPTIBLE (tra 0 e 1)
3. Probabilità di creare persone EXPOSED (tra 0 e 1)
4. Probabilità di creare persone INFECTIOUS (tra 0 e 1)
5. Probabilità di creare persone RECOVERED (tra 0 e 1)
6. Probabilità di creare persone NON COSCIENZIOSE (tra 0 e 1)
7. Probabilità di creare LAVORATORI (tra 0 e 1)
8. Numero di BUILDING per lato, considerando che la mappa è un quadrato. Deve essere >= 2
9. Numero di BUSINESS
***
Successivamente,viene istanziata la classe **Statistics** che ha il compito di compilare le statistiche del sistema durante la sua esecuzione,mediante messaggi inviati da ciascun agente PERSON, quali:
* Numero di agenti PERSON correntemente infetti
* Numero totale di agenti PERSON infettati
* Numero di agenti PERSON guariti
* Numero di agenti PERSON deceduti
***
Inoltre, viene istanziata la classe **Government** che ha il compito di emanare _DECRETI_ atti a contrastare la diffusione del virus agendo sui seguenti parametri:
* Distanza massima percorribile durante una passeggiata
* Distanza massima percorribile per recarsi in un edificio
* Distanza massima tra individui concessa all'interno di un edificio
* Obbligatorietà della mascherina rispetto ad ambienti chiusi ed aperti
Tali decreti dunque sono in grado di determinare la chiusura di luoghi di lavoro e di svago.
***
Infine l'agente **Simulation** pone le basi per la creazione delle istanze volte a definire le caratteristiche della simulazione stessa, trattane nella sezione relativa alla classe **World**
