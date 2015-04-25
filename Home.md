# Bash notIfi Google Translate
## Descrizione
bigt consente la traduzione di parole o frasi da riga di comando o in modalità gui, usando Google translate per ottenere la traduzione.
## Install
L'installazione consiste solo nel dare i privilegi di esecuzione al file bigt tramite `chmod +x ./bigt` e copiare il file nella directory dove si hanno i propri eseguibili ad esempio `sudo cp ./bigt /usr/bin/bigt`
## How To
`$ bigt`<br/>
Lanciando bigt senza argomenti si otterrà i vari comandi di utilizzo scritti sotto forma di reference, ottimo per ricordarsi i vari flags.<br/>
***
`$ bigt -h` o `$ bigt --help`<br/>
Visualizza un help completo con esempi<br/>
***
`$ bigt -t "testo da tradurre"` o `$ bigt --text "testo da tradurre"`<br/>
Questo è il formato minimo per l'utilizzo di bigt, traduce il testo come linguaggio in ingresso automatico e in uscita automaico, il linguaggio automatico è utile in ingresso ma poco in uscita, l'ho messo solo perchè Google lo permette.
***
`$ bigt -d en -t testo` o `$ bigt --dstlang en --text testo`<br/>
Con il flag -d si setta il linguaggio in cui si vuole tradurre la frase, anche in questo caso il linguaggio in ingresso è automatico e sarà Google a decidere.
***
`$ bigt -s it -d en -t testo` o `$ bigt --srclang it --dstlang en --text testo`<br/>
In questo modo specifichiamo il linguaggio usato nel flag -t e il linguaggio in cui lo vogliamo tradurre con -d
***
`$ bigt -s it -d en -t testo -n` o `$ bigt --srclang it --dstlang en --text testo --notify`<br/>
Se invece di visualizzare a terminale il risultato della traduzione volessimo una notifica, molto utile in modalità gui, basta aggiungere il flag -n e l'output sarà visualizzato tramite notify-send invece che echo
***
`$ bigt -s it -d en -x` o `$ bigt --srclang it --dstlang en --text testo --xsel`<br/>
Se abbiamo selezionato una porzione di testo usando il flag -x sarà tradotto il testo selezionato
***
`$ bigt -d it -x -n` o `$ bigt --srclang it --dstlang en --text testo --xsel --notify`<br/>
questa modalità è molto utile da essere assegnata ad una scorciatoia di tastiera, una volta selezionato il testo e premuta la combinazione di tasti verrà eseguito lo script che rileverà il linguaggio in ingresso lo tradurrà nel linguaggio voluto e lo mostrerà tramite notifica.
