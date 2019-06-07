# Conception Séquence

Les séquences permettent de préparer des instructions à l'avance.

Envoie de requête http avec un Content-Type: text/plain encodage utf8.

Instructions possibles:
- Boucle for: for(assignation; évaluation; assignation){}
- L'utilisation de la variable de la boucle for: i+1
- Pause: delay(seconde)
- Instructions d'allumage:

|Description|Section|face|square|ledstrip|led|brightness|
|---|---|---|---|---|---|---|
|Allume le cube|cube|||||0-15|
|Allume une face|face|0-5||||0-15|
|Allume un square|square|0-5|0-23|||0-15|
|Allume un ledstrip|ledstrip|0-5|0-23|0-3||0-15|
|Allume une led|led|0-5|0-23|0-3|0-26|0-15|

## Exemple de séquence
## Exemple 1
### Fait tourner les ledstrips d'un carré. On allume une ledstrip puis on l'éteint et allume la ledstrip suivante sur un square.

```
cube 0;

ledstrip 1 10 0 15;
delay 0.1;

ledstrip 1 10 0 0;
ledstrip 1 10 1 15;
delay 0.1;

ledstrip 1 10 1 0;
ledstrip 1 10 2 15;
delay 0.1;

ledstrip 1 10 2 0;
ledstrip 1 10 3 15;
delay 0.1;

ledstrip 1 10 3 0;
```

Arbre AST de la séquence: [[conception/around_square.PNG]]
pdf: [[https://github.com/HE-Arc/Extrusion---web-interface/blob/master/sequence/around_square-ast.pdf]]

## Exemple 2
### Chenillard de 3 leds autour d'un square
```
cube 0;

for(i = 0; i < 4 ; i = i + 1){
    for(j = 0; j < 26; j = j + 3){
        led 0 10 i j 15;
        led 0 10 i j+1 15;
        led 0 10 i j+2 15;
        delay 0.1;
        led 0 10 i j 0;
        led 0 10 i j+1 0;
        led 0 10 i j+2 0;
    }
}
```

Arbre AST de la séquence: [[conception/chenillard.PNG]]
pdf: [[https://github.com/HE-Arc/Extrusion---web-interface/blob/master/sequence/chenillard.pdf]]