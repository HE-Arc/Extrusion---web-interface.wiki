Cette page décrit le protocole de test led pour comprendre le fonctionnement du cube.

# Protocole de test led
Le but de ces tests est de comprendre à quelle adresse appartient chaque led. Une led appartient à un univers qui est composé de 512 adresses de 1 octet. Chaque leds possède 3 adresse.

Chaque ledstrip possède 27 leds soit 81 adresses. Comme 512 n'est pas divisible par 27 des ledstrip se retrouve sur plusieurs univers ce qui ajoute une difficulté aux tests.

Points importants:
- Il y à des univers non employé sur le cube
- Une ledstrip peut être sur plusieurs univers
- Une led ne peut pas pas être sur plusieurs univers
- Il est possible qu'il y ait du chevauchement d'adresse pour les leds

## Matériel
- Cube et node ArtNet/DMX fourni par la case-à-chocs
- Réseau local fourni par la case-à-chocs
- Ordinateur pour envoyer les commandes
- Camera Pour visualiser le cube

## Phase 1
La phase 1 consiste à connaitre les univers qui sont fonctionnels et savoir à quelle partie du cube il appartient.

Flasher tout le univers 1 après l'autre sur les deux parties du cube en même temps.
- Noter si fonctionnel et quelle partie du cube (toit-vitre, case-cheminée)

## Phase 2
La phase 2 consiste à connaitre les adresses de chaque ledstrip sur les univers fonctionnels.

Flasher les universe de 27 en 27 adresses et regarder les ledstrips qui s'allument.
- Noter la correspondance ledstrip adresse de fin et de début.


## Fichier log et enregistrement des résultats
Chaque test enregistrer des informations dans un fichier log.
- Heure de lancement du test
- Quel test a été lancé
- Donnée et heure d'envoie des paquets ArtNet/DMX 
 
Pour chaque phase il faut reporter sur un dessins du cube les résultats

## Commandes
### Univers
#### **options: mode, ip, univers, start_channel, end_channel** 
1. python tests/led/leds.py noartsync 192.168.1.116 0 1 512
2. python tests/led/leds.py artsync 192.168.1.116 0 1 512
#### **options: mode, ip, univers, start_channel, end_channel, duration(sec)** 
4. python tests/led/leds_continuous.py noartsync 192.168.1.116 0 1 512 2
5. python tests/led/leds_continuous.py artsync 192.168.1.116 0 1 512 2

### Partie d'univers
#### **options: mode, ip, univers, start_channel, end_channel** 
5. python tests/led/leds.py noartsync 192.168.1.116 0 56 100
6. python tests/led/leds.py artsync 192.168.1.116 0 56 100
#### **options: mode, ip, univers, start_channel, end_channel, duration(sec)** 
7. python tests/led/leds_continuous.py noartsync 192.168.1.116 0 56 78 2
8. python tests/led/leds_continuous.py artsync 192.168.1.116 0 56 78 2


## Résultat
#### index face
- Face Cheminée : 0
- Face Case : 1
- Face Toit : 2
- Face Vitre : 3
- Face Haut : 4
- Face Bas : 5

### Face Cheminée

|square|ledstrip|univers|adresse|
|---|---|---|---|
|0|0|18||
|0|1|17||
|0|2|2||
|0|3|7||
|1|0|2||
|1|1|17||
|1|2|-||
|1|3|7||
|2|0|-||
|2|1|17||
|2|2|-||
|2|3|7||
|3|0|-||
|3|1|16/17||
|3|2|16||
|3|3|7||
|4|0|18||
|4|1|7||
|4|2|2||
|4|3|7||
|5|0|2||
|5|1|7||
|5|2|-||
|5|3|6/7||
|6|0|-||
|6|1|7||
|6|2|-||
|6|3|6||
|7|0|-||
|7|1|7||
|7|2|16||
|7|3|6||
|8|0|18||
|8|1|7||
|8|2|2||
|8|3|6||
|9|0|2||
|9|1|6/7||
|9|2|-||
|9|3|6||
|10|0|-||
|10|1|6||
|10|2|-||
|10|3|6||
|11|0|-||
|11|1|6||
|11|2|16||
|11|3|6||
|12|0|18||
|12|1|6||
|12|2|2||
|12|3|5||
|13|0|2||
|13|1|6||
|13|2|-||
|13|3|5||
|14|0|-||
|14|1|6||
|14|2|-||
|14|3|5||
|15|0|-||
|15|1|6||
|15|2|16||
|15|3|5||
|16|0|18||
|16|1|5||
|16|2|2||
|16|3|5||
|17|0|2||
|17|1|5||
|17|2|-||
|17|3|5/4||
|18|0|-||
|18|1|5||
|18|2|-||
|18|3|4/5||
|19|0|-||
|19|1|5||
|19|2|16||
|19|3|4||
|20|0|18||
|20|1|5||
|20|2|2||
|20|3|4||
|21|0|2||
|21|1|4/5||
|21|2|-||
|21|3|4||
|22|0|-||
|22|1|5||
|22|2|-||
|22|3|4||
|23|0|-||
|23|1|4||
|23|2|16||
|23|3|4||

### Face Case

|square|ledstrip|univers|adresse|
|---|---|---|---|
|0|0|||
|0|1|||
|0|2|||
|0|3|||
|1|0|||
|1|1|||
|1|2|||
|1|3|||
|2|0|||
|2|1|||
|2|2|||
|2|3|||
|3|0|||
|3|1|||
|3|2|||
|3|3|||
|4|0|||
|4|1|||
|4|2|||
|4|3|||
|5|0|||
|5|1|||
|5|2|||
|5|3|||
|6|0|||
|6|1|||
|6|2|||
|6|3|||
|7|0|||
|7|1|||
|7|2|||
|7|3|||
|8|0|||
|8|1|||
|8|2|||
|8|3|||
|9|0|||
|9|1|||
|9|2|||
|9|3|||
|10|0|||
|10|1|||
|10|2|||
|10|3|||
|11|0|||
|11|1|||
|11|2|||
|11|3|||
|12|0|||
|12|1|||
|12|2|||
|12|3|||
|13|0|||
|13|1|||
|13|2|||
|13|3|||
|14|0|||
|14|1|||
|14|2|||
|14|3|||
|15|0|||
|15|1|||
|15|2|||
|15|3|||
|16|0|||
|16|1|||
|16|2|||
|16|3|||
|17|0|||
|17|1|||
|17|2|||
|17|3|||
|18|0|||
|18|1|||
|18|2|||
|18|3|||
|19|0|||
|19|1|||
|19|2|||
|19|3|||
|20|0|||
|20|1|||
|20|2|||
|20|3|||
|21|0|||
|21|1|||
|21|2|||
|21|3|||
|22|0|||
|22|1|||
|22|2|||
|22|3|||
|23|0|||
|23|1|||
|23|2|||
|23|3|||

### Face Toit

|square|ledstrip|univers|adresse|
|---|---|---|---|
|0|0|||
|0|1|||
|0|2|||
|0|3|||
|1|0|||
|1|1|||
|1|2|||
|1|3|||
|2|0|||
|2|1|||
|2|2|||
|2|3|||
|3|0|||
|3|1|||
|3|2|||
|3|3|||
|4|0|||
|4|1|||
|4|2|||
|4|3|||
|5|0|||
|5|1|||
|5|2|||
|5|3|||
|6|0|||
|6|1|||
|6|2|||
|6|3|||
|7|0|||
|7|1|||
|7|2|||
|7|3|||
|8|0|||
|8|1|||
|8|2|||
|8|3|||
|9|0|||
|9|1|||
|9|2|||
|9|3|||
|10|0|||
|10|1|||
|10|2|||
|10|3|||
|11|0|||
|11|1|||
|11|2|||
|11|3|||
|12|0|||
|12|1|||
|12|2|||
|12|3|||
|13|0|||
|13|1|||
|13|2|||
|13|3|||
|14|0|||
|14|1|||
|14|2|||
|14|3|||
|15|0|||
|15|1|||
|15|2|||
|15|3|||
|16|0|||
|16|1|||
|16|2|||
|16|3|||
|17|0|||
|17|1|||
|17|2|||
|17|3|||
|18|0|||
|18|1|||
|18|2|||
|18|3|||
|19|0|||
|19|1|||
|19|2|||
|19|3|||
|20|0|||
|20|1|||
|20|2|||
|20|3|||
|21|0|||
|21|1|||
|21|2|||
|21|3|||
|22|0|||
|22|1|||
|22|2|||
|22|3|||
|23|0|||
|23|1|||
|23|2|||
|23|3|||


### Face Vitre

|square|ledstrip|univers|adresse|
|---|---|---|---|
|0|0|||
|0|1|||
|0|2|||
|0|3|||
|1|0|||
|1|1|||
|1|2|||
|1|3|||
|2|0|||
|2|1|||
|2|2|||
|2|3|||
|3|0|||
|3|1|||
|3|2|||
|3|3|||
|4|0|||
|4|1|||
|4|2|||
|4|3|||
|5|0|||
|5|1|||
|5|2|||
|5|3|||
|6|0|||
|6|1|||
|6|2|||
|6|3|||
|7|0|||
|7|1|||
|7|2|||
|7|3|||
|8|0|||
|8|1|||
|8|2|||
|8|3|||
|9|0|||
|9|1|||
|9|2|||
|9|3|||
|10|0|||
|10|1|||
|10|2|||
|10|3|||
|11|0|||
|11|1|||
|11|2|||
|11|3|||
|12|0|||
|12|1|||
|12|2|||
|12|3|||
|13|0|||
|13|1|||
|13|2|||
|13|3|||
|14|0|||
|14|1|||
|14|2|||
|14|3|||
|15|0|||
|15|1|||
|15|2|||
|15|3|||
|16|0|||
|16|1|||
|16|2|||
|16|3|||
|17|0|||
|17|1|||
|17|2|||
|17|3|||
|18|0|||
|18|1|||
|18|2|||
|18|3|||
|19|0|||
|19|1|||
|19|2|||
|19|3|||
|20|0|||
|20|1|||
|20|2|||
|20|3|||
|21|0|||
|21|1|||
|21|2|||
|21|3|||
|22|0|||
|22|1|||
|22|2|||
|22|3|||
|23|0|||
|23|1|||
|23|2|||
|23|3|||

### Face haut

|square|ledstrip|univers|adresse|
|---|---|---|---|
|0|0|||
|0|1|||
|0|2|||
|0|3|||
|1|0|||
|1|1|||
|1|2|||
|1|3|||
|2|0|||
|2|1|||
|2|2|||
|2|3|||
|3|0|||
|3|1|||
|3|2|||
|3|3|||
|4|0|||
|4|1|||
|4|2|||
|4|3|||
|5|0|||
|5|1|||
|5|2|||
|5|3|||
|6|0|||
|6|1|||
|6|2|||
|6|3|||
|7|0|||
|7|1|||
|7|2|||
|7|3|||
|8|0|||
|8|1|||
|8|2|||
|8|3|||
|9|0|||
|9|1|||
|9|2|||
|9|3|||
|10|0|||
|10|1|||
|10|2|||
|10|3|||
|11|0|||
|11|1|||
|11|2|||
|11|3|||


### Face bas

|square|ledstrip|univers|adresse|
|---|---|---|---|
|0|0|||
|0|1|||
|0|2|||
|0|3|||
|1|0|||
|1|1|||
|1|2|||
|1|3|||
|2|0|||
|2|1|||
|2|2|||
|2|3|||
|3|0|||
|3|1|||
|3|2|||
|3|3|||
|4|0|||
|4|1|||
|4|2|||
|4|3|||
|5|0|||
|5|1|||
|5|2|||
|5|3|||
|6|0|||
|6|1|||
|6|2|||
|6|3|||
|7|0|||
|7|1|||
|7|2|||
|7|3|||
|8|0|||
|8|1|||
|8|2|||
|8|3|||
|9|0|||
|9|1|||
|9|2|||
|9|3|||
|10|0|||
|10|1|||
|10|2|||
|10|3|||
|11|0|||
|11|1|||
|11|2|||
|11|3|||
