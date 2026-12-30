# Quiz di informatica — Office automation

Quiz a risposta multipla su videoscrittura, foglio di calcolo e presentazioni, con soluzione e concetto di riferimento. Le funzioni sono indicate con i nomi italiani e il punto e virgola come separatore.

**1.** In un foglio di calcolo, la cella C1 contiene =A1*$B$1. Se si copia la formula nella cella C2, la formula diventa:
- A) =A1*$B$1
- B) =A2*$B$2
- C) =A2*$B$1
- D) =A1*$B$2

**Risposta:** C  
**Perché:** A1 è un riferimento relativo e scende di una riga (A2); $B$1 è assoluto e resta fisso. È lo schema tipico per moltiplicare una colonna per un valore costante, ad esempio un'aliquota.

**2.** Nel riferimento A$1:
- A) Sono bloccate sia la colonna sia la riga
- B) È bloccata solo la colonna A
- C) È bloccata solo la riga 1
- D) Non è bloccato nulla

**Risposta:** C  
**Perché:** Il simbolo $ blocca la parte che lo segue: in A$1 resta fissa la riga 1, mentre la colonna cambia se si copia la formula verso destra o sinistra. In $A1 è bloccata la colonna.

**3.** Le celle A1, A2 e A3 contengono 4, 6 e 8. Che risultato dà =MEDIA(A1:A3)?
- A) 18
- B) 6
- C) 3
- D) 8

**Risposta:** B  
**Perché:** MEDIA calcola la media aritmetica: (4 + 6 + 8) / 3 = 6. 18 è il risultato di SOMMA; 3 è il numero di celle.

**4.** La cella B2 contiene 15. Che risultato dà =SE(B2>=18;"Idoneo";"Non idoneo")?
- A) Idoneo
- B) Non idoneo
- C) VERO
- D) #VALORE!

**Risposta:** B  
**Perché:** SE verifica la condizione (15 >= 18 è falsa) e restituisce il terzo argomento. Se la condizione fosse vera restituirebbe il secondo.

**5.** Nella formula =CERCA.VERT(E1;A1:C10;3;FALSO), il valore 3 indica:
- A) Che si cercano 3 valori
- B) La colonna della tabella A1:C10 da cui prendere il risultato
- C) La riga da cui parte la ricerca
- D) Il numero di decimali del risultato

**Risposta:** B  
**Perché:** CERCA.VERT cerca E1 nella prima colonna dell'intervallo e restituisce il valore della colonna indicata dal terzo argomento (qui la terza, cioè C). FALSO chiede la corrispondenza esatta.

**6.** Con quale carattere deve iniziare una formula in un foglio di calcolo?
- A) #
- B) $
- C) =
- D) &

**Risposta:** C  
**Perché:** Il segno = indica al programma che il contenuto è una formula da calcolare. Il $ serve per i riferimenti assoluti; il # compare nei messaggi di errore.

**7.** Che cosa indica il messaggio di errore #DIV/0!?
- A) Che il valore cercato non è stato trovato
- B) Che la formula contiene una divisione per zero o per una cella vuota
- C) Che il riferimento a una cella non è più valido
- D) Che la colonna è troppo stretta

**Risposta:** B  
**Perché:** #DIV/0! compare quando il divisore è zero o una cella vuota. #N/D indica un valore non disponibile (ad esempio non trovato da CERCA.VERT); #RIF! un riferimento non valido.

**8.** Nella videoscrittura, la funzione di stampa unione serve a:
- A) Unire due documenti in un unico file
- B) Creare documenti personalizzati combinando un modello con un elenco di dati, ad esempio nomi e indirizzi
- C) Stampare più copie dello stesso documento
- D) Unire celle di una tabella

**Risposta:** B  
**Perché:** La stampa unione inserisce nel documento modello i dati di un elenco (foglio di calcolo, rubrica, database) e genera una lettera, una busta o un'etichetta per ogni riga.

**9.** In un programma di presentazione, per applicare lo stesso sfondo, gli stessi caratteri e lo stesso logo a tutte le diapositive conviene modificare:
- A) Ogni diapositiva a mano
- B) Lo schema diapositiva (master)
- C) Le transizioni
- D) Le note del relatore

**Risposta:** B  
**Perché:** Lo schema diapositiva definisce l'aspetto comune di tutte le diapositive. Le transizioni regolano il passaggio da una diapositiva all'altra; le note sono visibili solo a chi presenta.

**10.** Per mostrare come si divide un totale in parti percentuali (ad esempio il bilancio per voci di spesa), il grafico più adatto è:
- A) Il grafico a torta
- B) Il grafico a linee
- C) Il grafico a dispersione
- D) Nessun grafico: servono solo tabelle

**Risposta:** A  
**Perché:** Il grafico a torta rappresenta le parti di un intero. Il grafico a linee è adatto agli andamenti nel tempo; la dispersione alle relazioni tra due variabili.
