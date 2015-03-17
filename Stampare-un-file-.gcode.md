Queste istruzioni descrivono come stampare un file `.gcode` utilizzando il programma Printrun da interfaccia grafica.

## Istruzioni Linux

- Installa [Printrun](https://github.com/kliment/Printrun)
```
sudo apt-get install python-serial python-wxgtk2.8 python-pyglet python-numpy cython python-libxml2 python-gobject python-dbus python-psutil git
git clone https://github.com/kliment/Printrun.git
cd Printrun
sudo pip install -r requirements.txt
```

- Fai partire l'interfaccia grafica
```
python pronterface.py
```

- Collega la stampante al computer usando il cavetto usb

- Esegui il comando `dmesg | tail` e controllare il nome associato alla comunicazione seriale con la stampante (ad esempio `/dev/ttyUSB0`).

- Configura le opzioni di connessione e i parametri della stampante
    - port: `/dev/ttyUSB0` (o quella identificata al passo precedente)
    - baud rate: 250000
    - ...

- Clicca sul pulsante `Load file` e seleziona il file `.gcode` da stampare

- Controlla che il modello da stampare sia stato caricato correttamente, osservando l'anteprima 3D

- Se tutto va bene, clicca sul pulsante `Print`

- La stampante (prima il piatto, poi l'estrusore) inizia a scaldarsi. Una volta raggiunta la temperatura necessaria comincerà a stampare. Non premere altri pulsanti dell'interfaccia perchè potrebbero interrompere o alterare la sequenza di comandi inviati alla stampante.

## Istruzioni Windows

- Installa [Repetier](http://www.repetier.com/) (la versione 1.0.6 l'abbiamo provata e funziona)
- Imposta baud rate 125000
- (lascia il valore di default 9600 bit/s nei parametri Windows della periferica)
- carica la configurazione `k8200_pla_standard_new_mod.ini`
- carica il `.gcode`
- fai partire la stampa
