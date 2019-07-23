Cette page décrit le protocole de tests Réseau pour comprendre le fonctionnement du cube.

# Protocole de tests Réseau
Les tests sont divisés en deux phases. Les deux parties sont testées statiquement et dynamiquement:
1. Phase sans ArtSyn. Cette partie a pour but de vérifier les réactions du cube face à l'envoi de données ArtNet/DMX
    - Statique. Observer le fonctionnement du cube lorsqu'il reçoit un seul paquet par univers. Elle permet de fixer le 
fonctionnement du cube par rapport à la réception de données DMX 
    - Dynamique. Observer le fonctionnement du cube lorsqu'on envoie plusieurs paquets par univers avec un intervalle de temps
2. Phase avec ArtSync. Cette deuxième partie permet de vérifier si le cube est ArtSync compatible et si oui, comment il réagit au ArtSync
    - Statique. Même idée que pour le sans ArtSync mais avec plusieurs envois de paquets (illumination fixe)
    - Dynamique. Même idée que pour le sans ArtSync mais avec plusieurs envois de paquets (Animation)
## Matériel
- Cube et node ArtNet/DMX fournis par la case-à-chocs
- Réseau local fourni par la case-à-chocs
- Ordinateur pour envoyer les commandes
- Camera Pour visualiser le cube
## Phase sans ArtSync
Il est important de comprendre le comportement du cube face à l'envoi de paquets Artnet/DMX. Chaque test doit être réalisé 5 fois pour être sûr du fonctionnement.

### Test phase sans ArtSync (partie statique):
1. Envoi d'un paquet qui flashe 1 univers
    - Regarder le temps de persistance de l'illumination.
2. Envoi de paquets pour flasher 2 univers
    - Regarder la réaction lorsqu'on envoie des paquets à 2 univers
3. Envoi de paquets qui flashent 2 univers sur les différentes parties du cube
    - Regarder la réaction lorsqu'on envoie des paquets sur deux ip différentes
4. Répéter les tests 1 à 3 en envoyant le dernier paquet en continu
    - Regarder comment réagit le cube si l'on envoie des paquets en continu

### Test phase sans ArtSync (partie dynamique):
1. Envoi d'une animation sur un univers (allumer une led après l'autre avec un intervalle de 0.3 seconde)
    - Regarder la réaction du cube face à l'envoi de plusieurs paquets
2. Envoi d'une animation sur 2 univers (allumer une led après l'autre avec un intervalle de 0.3 seconde)
    - Regarder la réaction du cube face à l'envoi de plusieurs paquets sur plusieurs univers
3. Envoi d'une animation sur 2 univers sur les différentes parties du cube (allumer une led après l'autre avec un intervalle de 0.3 seconde)
    - Regarder la réaction du cube face à l'envoi de plusieurs paquets sur les deux ip
4. Répéter les tests 1 à 3 en essayant de mettre une pause en envoyant des paquets en continu
    - Regarder si une animation peut être mise en pause à tout moment.

### Tests phase avec ArtSync (partie statique):
1. Répéter les tests 1 à 3 de la partie sans ArtSync statique en mettant une pause de 5 secondes avant l'envoi du deuxième ArtSync
    - Regarder si les nodes sont ArtSync compatibles
2 .  Répéter le test 4 de la partie sans ArtSync statique en envoyant les ArtSync avec un intervalle de temps de 2 secondes
    - Regarder si l'envoi en continu est possible avec un ArtSync


### Tests phase avec ArtSync (partie Dynamique):
1. Répéter les tests 1 à 3 de la partie sans ArtSync dynamique en envoyant un ArtSync au même intervalle
    - Regarder s'il est possible d'envoyer des animations avec ArtSync
2 .  Répéter le test 4 de la partie avec ArtSync en envoyant les ArtSync au même intervalle que l'animation
    - Regarder s'il est possible de mettre en pause une animation tout en synchronisant les deux parties du cube


## Fichier log et enregistrement des résultats
Chaque test enregistre des informations dans un fichier log.
- Heure de lancement du test
- Quel test a été lancé
- Données et heure d'envoi des paquets ArtNet/DMX 
 
Lors des tests, un tableur excel doit être rempli avec la réussite ou non des tests et les remarques éventuelles 


## tests local
Si possible, lancer les tests en local et faire les premières constatations

## Commandes
### statique non continue:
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

|N° Test|Résultat prévu|Résultat obtenu Case-Cheminée|Résultat obtenu Toit-vitre|
|----|----|----|----|
|1|Allume un univers pendant 5 secondes|L'univers s'allume mais reste allumé indéfiniment|L'univers s'allume et s'éteint au bout de 5 secondes|
|2|Allume un univers pendant 5 secondes avec un artsync|L'univers s'allume mais reste allumé indéfiniment|L'univers s'allume et s'éteint au bout de 5 secondes|
|3|Allume 2 univers pendant 5 secondes sur la même partie du cube|Les univers s'allument en même temps mais restent allumés indéfiniment|Les univers 30 et 35 s'allument en même temps et s'éteignent au bout de 5 secondes|
|4|Allume 2 univers pendant 5 secondes sur la même partie du cube avec un artsync|Les univers s'allument en même temps mais restent allumés indéfiniment|Les univers s'allument en même temps et s'éteignent au bout de 5 secondes|
|5|Allume 1 univers sur chaque partie du cube pendant 5 secondes|Les univers s'allument en même temps, sur case-cheminée, il reste allumé indéfiniment et sur toit-vitre, il s'éteint au bout de 5 secondes|
|6|Allume 1 univers sur chaque partie du cube pendant 5 secondes avec un artsync|Les univers s'allument en même temps, sur case-cheminée il reste allumé indéfiniment et sur toit-vitre il s'éteint au bout de 5 secondes|
|7|Allume 1 univers pendant 15 secondes, le paquet est envoyé 30 fois par seconde|L'univers s'allume et reste allumé indéfiniment|L'univers 30 s'allume pendant 15 secondes|
|8|Allume 1 univers pendant 15 secondes, le paquet est envoyé 30 fois par seconde avec un artsync|L'univers s'allume et reste allumé indéfiniment|L'univers 30 s'allume pendant 15 secondes|
|9|Allume 2 univers pendant 15 secondes sur la même partie du cube, les paquets sont envoyés 30 fois par seconde|Les univers s'allument et restent allumés indéfiniment|Les univers s'allument pendant 15 secondes|
|10|Allume 2 univers pendant 15 secondes sur la même partie du cube, le paquet est envoyé 30 fois par seconde avec un artsync|Les univers s'allument et restent allumés indéfiniment|Les univers s'allument pendant 15 secondes|
|11|Allume 1 univers sur chaque partie du cube pendant 15 secondes,les paquets sont envoyés 30 fois par seconde|Les univers s'allument en même temps, sur case-cheminée il reste allumé indéfiniment et sur toit-vitre il s'éteint au bout de 15 secondes|
|12|Allume 1 univers sur chaque partie du cube pendant 15 secondes, les paquets sont envoyés 30 fois par seconde avec un artsync|Les univers s'allument en même temps, sur case-cheminée il reste allumé indéfiniment et sur toit-vitre il s'éteint au bout de 15 secondes|
|13|Allume les leds les unes après les autres sur 1 univers|L'animation fonctionne|l'animation fonctionne|
|14|Allume les leds les unes après les autres sur 1 univers avec un artsync|L'animation fonctionne|l'animation fonctionne|
|15|Allume les leds les unes après les autres sur 2 univers de la même partie du cube|L'animation fonctionne et est synchronisée sur les 2 univers|L'animation fonctionne et est synchronisée sur les 2 univers|
|16|Allume les leds les unes après les autres sur 2 univers de la même partie du cube avec un artsync|L'animation fonctionne et est synchronisée sur les 2 univers|L'animation fonctionne et est synchronisée sur les 2 univers|
|17|Allume les leds les unes après les autres sur 1 univers sur les 2 parties du cube|L'animation fonctionne et est synchronisée sur les 2 parties du cube||
|18|Allume les leds les unes après les autres sur 1 univers sur les 2 parties du cube avec un artsync|L'animation fonctionne et est synchronisée sur les 2 parties du cube||
|19|Allume les leds les unes après les autres sur 1 univers et fait une pause de 5 secondes au milieu de l’univers avec un envoi continu de 30 fois par seconde|L'animation fonctionne|l'animation fonctionne|
|20|Allume les leds les unes après les autres sur 1 univers avec un artsync et fait une pause de 5 secondes au milieu de l’univers avec un envoi continu de 30 fois par secondes|L'animation fonctionne|l'animation fonctionne|
|21|Allume les leds les unes après les autres sur 2 univers de la même partie du cube et fait une pause de 5 secondes au milieu de l’univers avec un envoi continu de 30 fois par secondes|L'animation fonctionne et est synchronisée sur les 2 univers|L'animation fonctionne et est synchronisée sur les 2 univers|
|22|Allume les leds les unes après les autres sur 2 univers de la même partie du cube avec un artsync et fait une pause de 5 secondes au milieu de l’univers avec un envoi continu de 30 fois par seconde|L'animation fonctionne et est synchronisée sur les 2 univers|L'animation fonctionne et est synchronisée sur les 2 univers|
|23|Allume les leds les unes après les autres sur 1 univers sur les 2 parties du cube et fait une pause de 5 secondes au milieu de l’univers avec un envoi continu de 30 fois par seconde|L'animation fonctionne et est synchronisée sur les 2 parties du cube||
|24|Allume les leds les unes après les autres sur 1 univers sur les 2 parties du cube avec un artsync et fait une pause de 5 secondes au milieu de l’univers avec un envoi continu de 30 fois par seconde|L'animation fonctionne et est synchronisée sur les 2 parties du cube||

## Tests de stream
Pour ces tests, on envoie tous les univers 30 fois par seconde. L'animation est composée de 3 flash et blackout , d'une montée et descente linéaire et d'une parabole.
[[conception/led.PNG]]


1. On lance l'animation sur un seul univers
2. On lance l'animation sur 2 univers
3. on lance l'animation sur toute une partie du cube

Tout les tests sont effectués avec un artsync.

|N° Test|Résultat prévu|Résultat obtenu Case-Chemine|Résultat obtenu Toit-vitre|
|----|----|----|----|
|1|L'univers suit l'animation|L'animation est exécutée correctement et est synchronisée (toutes les leds réagissent en même temps|L'animation est exécutée correctement et est synchronisée (toutes les leds réagissent en même temps|
|2|Les univers suivent l'animation|L'animation est exécutée correctement et est synchronisée (toutes les leds réagissent en même temps|L'animation est exécutée correctement et est synchronisée (toutes les leds réagissent en même temps|
|3|Tous les univers suivent l'animation|L'animation est exécutée correctement et est synchronisée (toutes les leds réagissent en même temps|L'animation est exécutée correctement et est synchronisée (toutes les leds réagissent en même temps|

## Tests de la puissance d'éclairage des leds
1. Augmenter de 0 à 255 la puissance d'éclairage d'un univers

|N° Test|Résultat prévu|Résultat obtenu|
|----|----|----|
|1|Voir la luminosité changer|La luminosité change mais à partir de 15-16, il semble que la puissance maximale soit atteinte|

## Tests ArtSync
1. Envoyer le premier ArtSync, flasher un univers, faire une pause de 2 secondes et envoyer le deuxième ArtSync

|N° Test|Résultat prévu|Résultat obtenu|
|----|----|----|
|1|L'Univers ne s'allume qu'après les 2 secondes de pause|L'univers s'allume directement|
 
## Résumé
### Artnet/Dmx
Tous les tests ont fonctionné. Le cube réagit à tous les envois de paquets Artnet/Dmx avec ou sans Artsync. Les deux parties du cube réagissent de manière différente.
- Partie Case-cheminée: Les leds restent allumés dans le dernier état envoyé, seul l'envoi d'un autre paquet peut faire changer l'allumage.
- Partie Toit-Vitre: Cette partie a le comportement artnet/dmx normal. Si aucun paquet n'est envoyé, les leds s'éteignent au bout de 5 secondes.

La synchronisation des deux parties du cube et des univers est satisfaisante, on ne voit pas de décalage d'affichage. 

Le artsync semble n'avoir aucune influence sur le comportement des leds. 

Les animations envoyées sont complètement synchronisées, autant bien sur des univers de la même partie du cube que sur des univers sur chaque partie.

### Envoi en continu
L'envoi de tous les univers 30 fois par seconde fonctionne très bien. Le cube s'est animé correctement et les animations sont synchronisées.

### Puissance des leds
La puissance des leds peut aller de 0 à 255, cependant on remarque qu'après 15-16, il n'y plus d’augmentation de luminosité.

## Conclusion

Le cube réagit parfaitement au protocole artnet/dmx avec ou sans Artsync. Lorsqu'on stoppe l'envoi de paquets, une partie du cube garde les leds allumées et l'autre partie s'éteint au bout de 5 secondes. Le cube supporte très bien l'envoi de paquets sur tous les univers 30 fois par seconde. L'affichage est synchronisé (il n'y a pas de décalage) entre les deux parties du cube ou entre les univers. La puissance maximale d'illumination est d'environ 15 à 16.