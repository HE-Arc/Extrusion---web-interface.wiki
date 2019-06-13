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

### Système de coordonnées 1 (face, square, ledstrip, led)
https://github.com/HE-Arc/Extrusion---web-interface/wiki/Syst%C3%A8me-de-coordonn%C3%A9es-1

### Système de coordonnées 2 (x,y,z)
https://github.com/HE-Arc/Extrusion---web-interface/wiki/%23-Syst%C3%A8me-de-coordonn%C3%A9es-2
