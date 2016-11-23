Queste istruzioni sono per Linux/Ubuntu.

## Versione precompilata

Per scaricare una versione precompilata di Slic3r(O la versione più recente):
```
wget http://dl.slic3r.org/linux/slic3r-linux-x86_64-1-1-7-stable.tar.gz
tar -xvf slic3r-linux-x86_64-1-1-7-stable.tar.gz
```

Per avviare Slic3r:
```
./Slicer/bin/slicer --gui
```

Altre versioni sono disponibili alla pagina http://dl.slic3r.org/linux/

## Librerie Perl mancanti

Per installare eventuali librerie Perl mancanti (es. se compare un messaggio `Can't load ...`):
```
sudo cpan Wx OpenGL
```

In generale, per installare una libreria Perl basta:
```
sudo cpan [nome-della-libreria]
```