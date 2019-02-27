Procès verbal de le séance du 22.02.2019 à la HE-Arc Neuchâtel.

Ce document résume la séance de début des projets NIFFF2019 et Extrusion---web-interface des Travaux de bachelor de madame Kim Aurore Biloni et Charles-Lewis Jaggi.

Personnes présentes:
 - HE-ARC
    - Mme. Magali Stéphanie Frölich
    - M. David Grunenwald
    - M. Massimo Monti
    - M. Lukas Bitter
- Expert
    - M. Yoan Blanc
- Interlocuteurs pour les étudiants
    - M. Davy Courvoisier
    - M. Antoine Induni
- Clients
    - M. Marc Mandril Ferrario
- Étudiants
    - Mme. Kim Aurore Biloni (NIFFF)
    - M. Charles-Lewis Jaggi (Cube)

La séance commence par la présentation et les discussions pour le projet NIFF2019. Le PV concernant cette partie est disponible [ici](https://github.com/HE-Arc/NIFFF2019/wiki/PV_19_02_22). 

Ce PV concerne donc le Projet Extrusion web-interface.

La séance commence par une brève présentation du projet.
La case à choc possède un cube extrudé, permettant d'allumer des leds placées sur le cube. En ce moment, seule une animation est disponible. Le but du projet est de fournir un moyen de communiquer avec le cube pour offrir plus de possibilités pour animer ce cube. 

Le choix de l'étudiant est de partir sur une API web permettant de fournir une abstraction de plus haut niveau afin de fournir, à de futurs développeurs, le moyen de communiquer avec le cube via le web. Il est aussi proposé de créer une application de demo pour montrer le fonctionnement de l'API.

Le cube a été fourni avec la possibilité de créer des animations avec le logiciel Madmapper, le but du projet est de remplacer ce logiciel pour offrir d'autre possibilités.

Les spécificités techniques du cube sont évoquées pour offrir une base de discussion.
1. le cube est séparé en deux parties
2. chaque ledstrip est composé de 27 leds
3. Il possède ~24 mille adresses
4. Les controller de led sont atteignables avec les protocoles Artnet/DMX512

Les controllers du cube ne renvoient rien, donc on ne peut pas connaitre l'état du cube. Les données sont envoyées à 30 frames par seconde.

Ensuite, le thème des fonctionnalités que pourrait fournir l'API est abordé. L'étudiant doit fournir plusieurs idées et des cas d'utilisation à montrer au mandant.

Il est proposé plusieurs idées de contrôle du cube.
1. controler chaque led individuellement
2. controler un segment
3. controler une arête du cube
4. allumer tout le cube
5. éteindre tout le cube
6. fade in
7. fade out

Une idée pour la construction de l'API est de fournir des accès aux primitives (led) et de construire par l'appel de ses primitives, les fonctions plus avancées. L'appel des primitives doit être simple, il faut donc fournir une abstraction avec des coordonnées qui représentent le cube.

Il est aussi proposé de fournir un flux video et depuis ce flux video, construire une animation pour le cube.

Plusieurs cas d'utilisation de L'API pour se représenter d'autres fonctionnalités ont été évoqués.
1. [Video du cube](https://vimeo.com/193196818)
2. Un serpent qui bouge dans le cube
3. Analogie avec une console lumière où chaque bouton peut controller une led

Une autre idée suggérée est de pouvoir fournir un langage de séquence pour créer directement des animations à envoyer à l'API. Monsieur Antoine Induni propose le protocole MQTT.

Monsieur Yoan Blanc souligne le fait qu'il pourrait y avoir des problèmes de latence avec l'envoie des requêtes http au serveur.

Ensuite, une présentation du simulateur créé par madame Magali Fröhlich est faite. Le simulateur est fonctionnel sur une seule partie du cube et fonctionne avec le protocole Artnet/DMX512. Il est proposé d'organiser un rendez-vous pour vérifier la concordance entre le simulateur et le cube. Une démonstration du simulateur est réalisé grâce au script python de monsieur Lukas Bitter.

Il est proposé à l'étudiant de finir le simulateur en collaboration avec madame Magali Fröhlich.

Le mandant demande aussi de pouvoir gérer la concurrence. S'il est possible de permettre à des utilisateurs d'envoyer des requêtes au cube, il faut pouvoir gérer la multi session. Il est aussi demandé de fournir une fonctionnalité pour récupérer la priorité sur le cube (exemple d'un bouton physique).

Plusieurs technologies ont été évoquées pour le projet.
1. websocket 
2. MQTT
3. REST

Il est demandé à l'étudiant de fournir des propositions de technologies pour le projet.

Il est établi que pour le projet on s'en tient pour l'instant à Une API qui fournir un abstraction du cube, 

En conclusion, il est décidé que pour l'instant, une API sera utilisée pour fournir un accès au cube. l'API doit pouvoir gérer la concurrence et une application de démonstration devra être implémentée.