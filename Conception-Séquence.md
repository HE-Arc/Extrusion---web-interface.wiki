# Conception Séquence

Les séquences permettent de préparer des instructions à l'avance.

Envoie de requête http avec un Content-Type: text/plain encodage utf8.

Instructions possibles:
- Boucle for: for(assignation; évaluation; assignation){}
- L'utilisation de la variable de la boucle for: i+1
- Pause: delay(seconde)
- Instruction d'allumage:

|Description|Section|face|square|ledstrip|led|brightness|
|---|---|---|---|---|---|---|
|Allume le cube|cube|||||0-15|
|Allume une face|face|0-5||||0-15|
|Allume un square|square|0-5|0-23|||0-15|
|Allume un ledstrip|ledstrip|0-5|0-23|0-3||0-15|
|Allume une led|led|0-5|0-23|0-3|0-26|0-15|