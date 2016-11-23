Queste istruzioni descrivono come stampare un file `.gcode` utilizzando il programma Printrun da interfaccia grafica.

## Istruzioni

- Esegui `sudo adduser <tuoutente> dialout` per dare al tuo utente i permessi necessari per comunicare con la porta usb. Fai il logout e login del tuo utente per applicare le modifiche.

- Installa [Printrun](https://github.com/kliment/Printrun)
```
sudo apt-get install python-serial python-wxgtk3.0 python-pyglet python-numpy cython python-libxml2 python-gobject python-dbus python-psutil git
git clone git@github.com:kliment/Printrun.git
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

- La stampante (prima il piatto, poi l'estrusore) inizia a scaldarsi. Una volta raggiunta la temperatura necessaria comincerà a stampare. Fai attenzione a premere altri pulsanti dell'interfaccia perchè potrebbero interrompere o alterare la sequenza di comandi inviati alla stampante.