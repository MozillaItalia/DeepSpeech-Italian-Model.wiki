Il modello ha bisogno di una registrazione in formato .wav con un canale (monostereo) Signed 16 Big Endian campionato a 16kHz per funzionare.   
Per registrare un audio usando il pc e Linux potete usare questo script bash (bisogna avere installato arecord e sox):
```
#! /bin/bash

arecord -f S16_BE -c 1 -r 16000 -t au -d 10 test.au
sox test.au test.wav
rm test.au
```
Il penultimo argomento è la durata della registrazione.

Per rendere lo script eseguibile e lanciarlo:
```
chmod +x filename.sh
./filename.sh
```