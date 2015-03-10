# Glossario Slicer
Lo slicer è il programma che converte il modello geometrico dell’oggetto in una sequenza di istruzioni (nel formato G-code) che vengono inviate alla stampante.

## G-code
Sono i comandi che vengono inviati al firmware della stampante. Sono comandi semplici del tipo "vai in x:5, y:4", "imposta il flusso a 50 mm/min", "accendi la ventola", ... La stampante si limita ad eseguirli, interpolando linearmente i valori.

Per i dettagli si veda http://reprap.org/wiki/G-code

## Perimetro
Il perimetro di uno strato sono i giri fatti lungo il bordo. L’interno di solito viene riempito a zig zag, con una velocità maggiore e precisione minore.

## Bridge
La costruzione di un bridge è una particolare procedura usata per stampare superfici sospese. Prevede:
la stesura di una serie di fili sottili tra i due punti di appoggio
il rinforzo dei fili sospesi con uno strato a zig zag
la stampa degli strati della superficie sospesa

La procedura può essere usata per la stampa di "soffitti", ma a volte lo slicer non capisce che una faccia è da stampare come bridge (http://forums.reprap.org/read.php?1,106896,107337).

Per ulteriori informazioni si veda http://www.3dgeni.us/a-bridge-too-far/

## Loop
Il perimetro di uno strato è una curva chiusa, che viene chiamata loop. Nel punto in cui si inizia a fare il loop può darsi che si accumuli più plastica, perché la stampante si sofferma un’attimo per cambiare livello. In questo caso randomizzare il punti di inizio del loop può migliorare il risultato.

## Vibrazioni
Quando la stampante deve riempire una superficie molto stretta può darsi che la punta debba fare molte inversioni di direzione in poco tempo. Normalmente è possibile impostare un limite (in hertz) alla frequenza degli spostamenti.

## Skirt
Prima di iniziare la stampa dell’oggetto può essere utile fare qualche giro attorno all’oggetto, per aspettare che il flusso di plastica vada a regime e cominci ad attaccarsi alla base. Questa procedura viene chiamata skirt. Normalmente è possibile impostare la distanza dall’oggetto e il numero di giri (fatti tutti sul primo livello, concentrici).

## Calibrazione slicer
Lo slicer permette di aggiustare numerosi parametri di stampa, tra cui: la velocità con cui stampare il perimetro, il numero di strati di cui è composto un “soffitto” o un “pavimento”, la velocità del flusso di materiale dell’estrusore, lo spessore di uno strato, la temperatura dell’estrusore, … La calibrazione dello slicer è la procedura con cui questi vengono scelti.

Per ulteriori informazioni si veda http://reprap.org/wiki/Calibration

Alcuni modelli utilizzabili per la calibrazione: http://www.thingiverse.com/thing:5573

## Retraction
Molti estrusori fanno uscire plastica anche quando il motorino che fa entrare il filo non è in funzione. Per correggere questo comportamento può essere necessario ritrarre il filo per gli spostamenti in cui non si sta stampando, una tecnica chiamata “retraction”. In questo modo su crea una pressione negativa all’interno dell’estrusore che permette di risucchiare la plastica dentro alla punta.
