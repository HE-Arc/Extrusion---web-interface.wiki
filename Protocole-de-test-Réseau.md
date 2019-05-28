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

## Commandes
### statique non conitnue:
#### **options: mode, ip, univers** 
1.  python tests\static\test1.py noartsync 192.168.0.50 0
2.  python tests\static\test1.py artsync 192.168.0.50 0 

#### **options: mode, ip, univers, univers** 
3. python tests\static\test2.py noartsync 192.168.0.50 0 1
4. python tests\static\test2.py artsync 192.168.0.50 0 1 

#### **options: mode, ip, ip, univers univers** 
5. python tests\static\test3.py noartsync 192.168.0.50 192.168.0.51 0 0
6. python tests\static\test3.py artsync 192.168.0.50 192.168.0.51 0 0 

### statique continue:
#### **options: mode, ip, univers, duration(sec), (nb_packet)** 
7. python tests/static/test1_continuous.py noartsync 192.168.0.50 0 5 
8. python tests/static/test1_continuous.py artsync 192.168.0.50 0 5 

#### **options: mode, ip, univers, univers, duration(sec), (nb_packet)** 
9. python tests/static/test2_continuous.py noartsync 192.168.0.50 0 1 5
10. python tests/static/test2_continuous.py artsync 192.168.0.50 0 1 5 

#### **options: mode, ip, ip, univers, univers, duration(sec)** 
11. python tests/static/test3_continuous.py noartsync 192.168.0.50 192.168.0.51 0 0 5 
12. python tests/static/test3_continuous.py artsync 192.168.0.50 192.168.0.51 0 0 5 

### dynamique non continue:
#### **options: mode, ip, univers, animation_interval** 
13. python tests/dynamic/test1.py noartsync 192.168.0.50 0 0.1
14. python tests/dynamic/test1.py artsync 192.168.0.50 0 0.1

#### **options: mode, ip, univers, universe, animation_interval** 
15. python tests/dynamic/test2.py noartsync 192.168.0.50 0 1 0.1
16. python tests/dynamic/test2.py artsync 192.168.0.50 0 1 0.1

#### **options: mode, ip, ip, univers, univers, animation_interval** 
17. python tests/dynamic/test3.py noartsync 192.168.0.50 192.168.0.51 0 0 0.1
18. python tests/dynamic/test3.py artsync 192.168.0.50 192.168.0.51 0 0 0.1

### dynamique continue:
#### **options: mode, ip, univers, animation_interval, pause_time** 
19. python tests/dynamic/test1_continuous.py noartsync 192.168.0.50 0 0.1 10
20. python tests/dynamic/test1_continuous.py artsync 192.168.0.50 0 0.1 10

#### **options: mode, ip, univers, univers,animation_interval, pause_time** 
21. python tests/dynamic/test2_continuous.py noartsync 192.168.0.50 0 1 0.1 10
22. python tests/dynamic/test2_continuous.py artsync 192.168.0.50 0 1 0.1 10

#### **options: mode, ip, ip, univers, univers, animation_interval, pause_time** 
23. python tests/dynamic/test3_continuous.py noartsync 192.168.0.50 192.168.0.51 0 0 0.1 10
24. python tests/dynamic/test3_continuous.py artsync 192.168.0.50 192.168.0.51 0 0 0.1 10


### Blackout univers:
#### **options: ip, univers** 
python lib\BlackoutUniverse.py 192.168.0.50 0


## Résultats
- partie 1: Case-cheminée ip = 192.168.0.51
- partie 2: Toit-vitre ip = 192.168.0.50

|N° Test|Résultat prévue|Résultat obtenu Case-Chemine|Résultat obtenu Toit-vitre|
|----|----|----|----|
|1|Allume un univers pendant 5 secondes|L'univers 2 s'allume mais reste allumé indéfiniment|L'univers 30 s'allumer et s'éteint au bout de 5 seconde|
|2|Allumer un univers pendant 5 secondes avec un artsync|L'univers 2 s'allume mais reste allumé indéfiniment|L'univers 30 s'allume et s'éteint au bout de 5 secondes|
|3|Allume 2 univers pendant 5 secondes sur la même partie du cube|L'univers 2 et 4 s'allument en même temps mais restent allumés indéfiniment|L'univers 30 et 35 s'allument en même temps et s'éteignent au bout de 5 secondes|
|4|Allume 2 univers pendant 5 secondes sur la même partie du cube avec un artsync|L'univers 2 et 4 s'allument en même temps mais restent allumés indéfiniment|L'univers 30 et 35 s'allument en même temps et s'éteignent au bout de 5 secondes|
|5|Allume 1 univers sur chaque partie du cube pendant 5 secondes|L'univers 2 et 30 s'allument en même temps, le 2 reste allumé indéfiniment et le 30 s'éteint au bout de 5 secondes|
|6|Allume 1 univers sur chaque partie du cube pendant 5 secondes avec un artsync|L'univers 2 et 30 s'allument en même temps, le 2 reste allumé indéfiniment et le 30 s'éteint au bout de 5 secondes|
|7|Allume 1 univers pendant 15 seconde, le paquet est envoyé 30 fois par secondes|L'univers 2 s'allume et reste allumé indéfiniment|L'univers 30 s'allume pendant 15 secondes|
|8|Allume 1 univers pendant 15 seconde, le paquet est envoyé 30 fois par secondes avec un artsync|L'univers 2 s'allume et reste allumé indéfiniment|L'univers 30 s'allume pendant 15 secondes|
|9|Allume 2 univers pendant 15 secondes sur la même partie du cube, les paquets sont envoyé 30 fois par secondes|L'univers 2 et 4 s'allument et restent allumés indéfiniment|L'univers 30 et 35 s'allument pendant 15 secondes|
|10|Allume 2 univers pendant 15 secondes sur la même partie du cube, le paquet est envoyé 30 fois par secondes avec un artsync|L'univers 2 et 4 s'allument et restent allumés indéfiniment|L'univers 30 et 35 s'allument pendant 15 secondes|
|11|Allume 1 univers sur chaque partie du cube pendant 15 secondes,les paquets sont envoyé 30 fois par secondes|L'univers 2 et 30 s'allument en même temps, le 2 reste allumé indéfiniment et le 30 s'éteint au bout de 15 secondes|
|12|Allume 1 univers sur chaque partie du cube pendant 15 secondes,les paquets sont envoyé 30 fois par secondes avec un artsync|L'univers 2 et 30 s'allument en même temps, le 2 reste allumé indéfiniment et le 30 s'éteint au bout de 15 secondes|
|13|Allume les leds les unes après les autres sur 1 univers|L'animation fonction sur l'univers 2|l'animation fonctionne sur l'univers 30|
|14|Allume les leds les unes après les autres sur 1 univers avec un artsync|L'animation fonction sur l'univers 2|l'animation fonctionne sur l'univers 30|
|15|Allume les leds les unes après les autres sur 2 univers de la même partie du cube|L'animation fonctionne et est synchronisé sur l'univers 2 et 4|L'animation fonctionne et est synchronisé sur l'univers 30 et 35|
|16|Allume les leds les unes après les autres sur 2 univers de la même partie du cube avec un artsync|L'animation fonctionne et est synchronisé sur l'univers 2 et 4|L'animation fonctionne et est synchronisé sur l'univers 30 et 35|
|17|Allume les leds les unes après les autres sur 1 univers sur les 2 parties du cubes|L'animation fonctionne et est synchronisé sur l'univers 2 et 30||
|18|Allume les leds les unes après les autres sur 1 univers sur les 2 parties du cubes avec un artsync|L'animation fonctionne et est synchronisé sur l'univers 2 et 30||
|19|Allume les leds les unes après les autres sur 1 univers et fait un pause de 5 secondes au milieu de l’univers avec un envoie continue de 30 fois par secondes|L'animation fonction sur l'univers 2|l'animation fonctionne sur l'univers 30|
|20|Allume les leds les unes après les autres sur 1 univers avec un artsync et fait un pause de 5 secondes au milieu de l’univers avec un envoie continue de 30 fois par secondes|L'animation fonction sur l'univers 2|l'animation fonctionne sur l'univers 30|
|21|Allume les leds les unes après les autres sur 2 univers de la même partie du cube et fait un pause de 5 secondes au milieu de l’univers avec un envoie continue de 30 fois par secondes|L'animation fonctionne et est synchronisé sur l'univers 2 et 4|L'animation fonctionne et est synchronisé sur l'univers 30 et 35|
|22|Allume les leds les unes après les autres sur 2 univers de la même partie du cube avec un artsync et fait un pause de 5 secondes au milieu de l’univers avec un envoie continue de 30 fois par secondes|L'animation fonctionne et est synchronisé sur l'univers 2 et 4|L'animation fonctionne et est synchronisé sur l'univers 30 et 35|
|23|Allume les leds les unes après les autres sur 1 univers sur les 2 parties du cubes et fait un pause de 5 secondes au milieu de l’univers avec un envoie continue de 30 fois par secondes|L'animation fonctionne et est synchronisé sur l'univers 2 et 30||
|24|Allume les leds les unes après les autres sur 1 univers sur les 2 parties du cubes avec un artsync et fait un pause de 5 secondes au milieu de l’univers avec un envoie continue de 30 fois par secondes|L'animation fonctionne et est synchronisé sur l'univers 2 et 30||

## Test de stream
Pour ces tests, on envoie tout les univers 30 fois par secondes. L'animation est composé de 3 flash et blackout de tous les univers d'une monté et descente linéaire et d'une parabole.
[[conception/led.PNG]]


1. On lance l'animation sur une seul univers
2. On lance l'animation sur 2 univers
3. on lance l'animation sur toute une partie du cube

Tout les tests sont effectués avec un artsync.

|N° Test|Résultat prévue|Résultat obtenu Case-Chemine|Résultat obtenu Toit-vitre|
|----|----|----|----|
|1|L'univers suis l'animation|L'animation est exécuté correctement et est correctement synchronisée (toute les leds réagissent en même temps|L'animation est exécuté correctement et est correctement synchronisée (toute les leds réagissent en même temps|
|2|Les univers suivent l'animation|L'animation est exécuté correctement et est correctement synchronisée (toute les leds réagissent en même temps|L'animation est exécuté correctement et est correctement synchronisée (toute les leds réagissent en même temps|
|3|Tout univers suivent l'animation|L'animation est exécuté correctement et est correctement synchronisée (toute les leds réagissent en même temps|L'animation est exécuté correctement et est correctement synchronisée (toute les leds réagissent en même temps|

## Test de la puissance d'éclairage des leds
1. Augmenter de 0 à 255 la puissance d'éclairage d'un univers

|N° Test|Résultat prévue|Résultat obtenu|
|----|----|----|
|1|Voir la luminosité changer|La luminosité change mais à partir de 15, 16 il semble que la puissance maximale soit atteinte|

## Test ArtSync
1. Envoyer le premier ArtSync flasher un univers, faire un pause de 2 secondes et envoyer le deuxième ArtSync

|N° Test|Résultat prévue|Résultat obtenu|
|----|----|----|
|1|L'Univers est allumé qu'après les 2 secondes de pause|L'univers s'allume directement|
 
## Résumé
Tous les tests ont fonctionné. Le cube réagit à tous les envoies de paquet artnet/dmx. Les deux parties du cube réagissent de manière différentes.
- Partie Case-cheminée: Les leds restent allumées même dans le dernier état envoyer, seul l'envoie d'un autre paquet peut faire changer l'allumage.
- Partie Toit-Vitre: Cette partie a le comportement artnet/dmx normal. Si aucune paquet n'est envoyé les leds s'éteignent au bout de 5 secondes.

La synchronisation des deux parties du cubes et des univers est satisfaisante, on ne voit pas de décalage d'affichage. Le artsync semble n'avoir aucune influence sur le comportement des leds. 

L'allumage des leds des univers une à une fonctionne et est complètement synchronisé entre les deux parties du cube et les univers.

### Envoie en continue
L'envoie de tous les univers 30 fois par seconde fonctionne très bien. Le cube c'est animé correctement et les animations sont synchronisées.

### Puissance des leds
La puissance des leds peut aller de 0 à 255 cependant on remarque qu'après 15,16 il n'y plus d’augmentation de luminosité.

## Conclusion

Le cube réagit parfaitement au protocole artnet/dmx avec ou sans Artsync. Lorsqu'on stop l'envoie de paquet, une partie du cube garde les leds allumées et l'autre s'éteint au bout de 5 secondes. Le cube supporte très bien l'envoie de paquets sur tous les univers 30 fois par secondes. L'affichage est synchronisé (il n'y a pas de décalage) entre les deux parties du cube ou entre les univers. La puissance maximale illumination est de environ 15 ou 16