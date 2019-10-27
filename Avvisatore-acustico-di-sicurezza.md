Negli ultimi anni, con la crescita della sensibilità verso la sicurezza, l'utilizzo di segnalazioni acustiche per attivare l'attenzione delle persone che potrebbero essere esposte ad una condizione di pericolo è aumentato considerevolmente.
I segnalatori acustici più diffusi si limitano ad emettere un tono intermittente o, in alcuni casi, due toni alternati. In entrambe i casi lo sforzo del progettista è quello di scegliere toni e pause che rendano la segnalazione efficace.
Sempre in merito ai segnalatori acustici nellambito della sicurezza, un primo livello di sofisticazione lo troviamo nei segnalatori per i semafori stradali.
Questi dispositivi, oltre all'alternanza di toni e/o pause, utilizzano diverse sequenze e velocità di esecuzione per annunciare l'approssimarsi di un cambiamento di situazione, tipicamente il passaggio dal verde al giallo negli attraversamenti pedonali.

Il nostro obiettivo è realizzare un segnalatore acustico il quale:
* 1) ricevuto uno stimolo (START)
* 2) lanci una sequenza di avviso di durata definita
* 3a) esegua una sequenza di segnalazione distinguibile dalla precedente
* 3b) cambi di stato ad un pin digitale
* 4a) arresti la sequenza su stimolo (diverso da quello del punto 1) (GO)
* 4b) arresti la sequenza su timeout definito e cambi di stato un piedino digitale diverso da quello del punto 1 e del punto 3b (ALARM)
* 4c) in caso di arresto per timeout non accetti più stimoli sul piedino START sino al reset

Come già per altre esperienze procederemo per passi e nel dettaglio:
* a) [verifichiamo l'usabilità del comando tone()](https://github.com/SaLeeC/ToneTest/wiki/tone()-Test)
* b)