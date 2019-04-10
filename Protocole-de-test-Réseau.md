Cette page décrit le protocole de test Réseau pour comprendre le fonctionnement du cube.

# Protocole de test Réseau
Les tests sont divisées en deux phases les deux parties sont testées statiquement et dynamiquement:
1. Phase sans ArtSyn. Cette partie a pour but de vérifier les réaction du cube face à l'envoie de données ArtNet/DMX
    - Statique. Observer le fonctionnement du cube lorsqu'il reçoit un seul paquets par univers. Elle permet de fixer le 
fonctionnement du cube par rapport à la réceptions de données DMX 
    - Dynamique. Observer le fonctionnement du cube lorsque l'on envoie plusieurs paquets par univers avec un intervalle de temps
2. Phase avec ArtSync. Cette deuxièmes partie permet de vérifier si le cube est ArtSync compatible et si oui, comment il réagit au ArtSync
    - Statique même idée que pour le sans ArtSync mais avec plusieurs envoie de paquets (illumination fixe)
    - Dynamique même idée que pour le sans ArtSync mais avec plusieurs envoie de paquets (Animation)
## Matériel
- Cube et node ArtNet/DMX fourni par la case-à-chocs
- Réseau local fourni par la case-à-chocs
- Ordinateur pour envoyer les commandes
- Camera Pour visualiser le cube
## Phase sans ArtSync
Il est important de comprendre le comportement du cube face à l'envoie de paquet Artnet/DMX. Chaque test doit être réaliser 5 fois pour être sur du fonctionnement.

### Test phase sans ArtSync (partie statique):
1. Envoie d'un paquet qui flash 1 univers
    - Regarder le temps de persistances de l'illumination.
2. Envoie de paquets pour flasher 2 univers
    - Regarder la réaction lorsque l'on envoie des paquets à 2 univers
3. Envoie de paquets qui flash 2 univers sur sur les différentes parties du cube
    - Regarder la réaction lorsque l'on envoie des paquets sur deux ip différentes
4. Répéter test 1 à 3 en envoyant le dernier paquet en continue
    - Regarder comment réagit le cube si l'on envoie des paquets en continue

### Test phase sans ArtSync (partie dynamique):
1. Envoie d'une animation sur un univers (allumer une led après l'autre avec un intervalle de 0.3 seconde)
    - Regarder la réaction du cube face à l'envoie de plusieurs paquets
2. Envoie d'une animation sur 2 univers (allumer une led après l'autre avec un intervalle de 0.3 seconde)
    - Regarder la réaction du cube face à l'envoie de plusieurs paquets sur plusieurs univers
3. Envoie d'une animation sur 2 univers sur les différentes parties du cube (allumer une led après l'autre avec un intervalle de 0.3 seconde)
    - Regarder la réaction du cube face à l'envoie de plusieurs paquets sur les deux ip
4. Répéter test 1 à 3 en essayant de mettre un pause en envoyant des paquets en continue
    - Regarder si une animation peut être mise en pause à tout moment.

### Test phase avec ArtSync (partie statique):
1. Répéter test 1 à 3 de la partie sans ArtSync statique en mettant une pause de 5 secondes avant l'envoie du deuxième ArtSync
    - Regarder si les nodes sont ArtSync compatible
2 .  Répéter test 4 de la partie sans ArtSync statique en envoyant les ArtSync avec un intervalle de temps de 2 secondes
    - Regarder si la l'envoie en continue est possible avec un ArtSync


### Test phase avec ArtSync (partie Dynamique):
1. Répéter test 1 à 3 de la partie sans ArtSync dynamique en envoyant un ArtSync au même intervalle
    - Regarder s'il est possible d'envoyer des animations avec ArtSync
2 .  Répéter test 4 de la partie avec ArtSync en envoyant les ArtSync au même intervalle que l'animation
    - Regarder s'il est possible de mettre an pause une animation tout en synchronisant les deux parties du cube


## Fichier log et enregistrement des résultats
Chaque test enregistrer des informations dans un fichier log.
- Heure de lancement du test
- Quel test a été lancé
- Donnée et heure d'envoie des paquets ArtNet/DMX 
 
Lors des tests un tableur excel doit être rempli avec la réussite ou non des tests et les remarques éventuelles 


## test local
Si possible lancer les tests en local et faire des premières constatations