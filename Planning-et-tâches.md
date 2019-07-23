# Planning
## Première ébauche
[[img/planning.PNG]]
## Planning révisé
[[img/planning2.PNG]]
## Planning complet
[[img/planning3.PNG]]
## Liste de tâches
**Définition**: 
 - En local:  avec le matériel prêté par la case à choc

|N° |Titre                                                 |pondération(1-5)|temps minimum (heure)|temps maximum (heure)|Dépendances|
|---|------------------------------------------------------|----------------|---------------------|---------------------|-----------|
|1  |Définition de l'architecture du cube                        |3               |3                    |4                    |           |
|2  |Analyse pour l'application de démonstration           |2               |2                    |5                    |1          |
|3  |Rédaction Spécifications détaillées                     |4               |2                    |3                    |2          |
|4  |Rédaction état de l'art                               |1               |1                    |2                    |           |
|5  |Rédaction d'un protocole de tests pour le réseau               |5               |10                   |15                   |           |
|6  |Rédaction d'un protocole de tests pour les leds            |5               |10                   |15                   |           |
|7  |Tests niveau réseau                                   |4               |3                    |4                    |5          |
|8  |Tests des leds                                        |4               |3                    |4                    |6          |
|9  |Etude des résultats des tests                        |4               |5                    |6                    |7,8        |
|10 |Conception de l'API                                   |5               |20                   |30                   |9          |
|11 |Système d'authentification|5               |20                   |                     |10         |
|12 |Conception du mode multi-utilisateur                  |4               |10                   |15                   |11         |
|13 |Conception système de séquence                        |2               |10                   |15                   |10         |
|14 |Conception de l'application de démonstration          |3               |10                   |12                   |13         |
|15 |Mise à jour du simulateur              |1               |2                    |5                    |           |
|16 |Implémentation de l'adressage dans l'API              |5               |                     |                     |10         |
|17 |Implémentation des primitives de base                 |5               |                     |                     |10,16      |
|18 |Implémentation du multi-utilisateur                   |2               |                     |                     |12         |
|19 |Implémentation du système d'authentification          |4               |                     |                     |11         |
|20 |Rédaction d'un Protocole de tests de l'API                    |5               |                     |                     |           |
|21 |Implémentation du système de séquence                 |1               |                     |                     |13         |
|22 |Implémentation de l'application de démonstration      |2               |                     |                     |14         |
|23 |Configuration du serveur et déploiement     |3              | 5                    |   10                  |         |



## Description des tâches
1. Comprendre comment fonctionne le cube (réseau et leds) et trouver un système de coordonnées et un dépliage qui sera la référence pour le projet
    - Comprendre le câblage
    - Trouver un système de coordonnées
    - Trouver un dépliage

2. Analyse des solutions pour créer une application de démonstration qui emploie l'API

3. Décrire le projet et toutes ses spécifications afin de connaitre les objectifs à atteindre

4. Etude des différentes technologies utiles pour le projet
 
5. Les premiers tests ont montré que la partie réseau est complexe et mal comprise. Il faut donc mettre en place un protocole de tests pour comprendre en profondeur le fonctionnement des protocoles et du cube.
    - Prise en main du matériel de test en local 
    - Tests de commande
    - Tests de la synchronisation
    - Tests des limites de la librairie StupidArtnet
    - Tests de la fréquence


6. Cette partie sert à comprendre comment atteindre les leds. Il faut comprendre le câblage, voir si tout fonctionne et ensuite essayer de trouver l'adresse de chaque led
    - Tests du câblage du cube
    - Tests de l'adressage des leds
    - Vérification du fonctionnement des leds

7. Les tests peuvent se faire en deux étapes. Première étape en local et, dans un deuxième temps, sur le cube lui-même.
    - Tests en local 
    - Tests sur le cube

8. Il faut exécuter le protocole de tests pour comprendre l'adressage des leds
    - Tests sur le cube

9. Après avoir fait les tests il faut en tirer des conclusion et comprendre jusqu’où on peut fixer les limites de l'API. Il faut essayer de faire correspondre le système d'adressage choisi avec les résultats et déterminer si celui-ci est toujours approprié
    - Faire correspondre le système de coordonnées choisi avec l'adressage physique

10. Il faut établir une conception de base de l'API, la manière d'atteindre une led, les requêtes que l'on peut envoyer, les réponses que peut fournir l'api et obtenir l'état du cube.
    - Base de l'API
    - Définir niveau de profondeur


11. Mettre en place un système d'authentification pour permettre uniquement aux personnes autorisées d'avoir accès au cube.

12. L'api doit fournir un système de buffer pour gérer plusieurs utilisateurs en même temps
13. Mise en place d'un système de séquences pour permettre d'envoyer des ordres successifs au cube
14. Création de maquettes et de diagrammes de conception pour l'application web de démonstration
15. Une fois les adresses des leds connues, il faut modifier le simulateur pour correspondre à la réalité

16. Mise en mémoire ou en DB des informations d'adressage du cube
17. Implémentation des fonctions de base pour atteindre le cube depuis l'API
18. Implémentation des fonctions de file pour permettre à plusieurs utilisateurs de se connecter et d'envoyer des ordres au cube
19. Implémentation d'un système d'authentification pour les utilisateurs qui ont le droit d'accéder au cube
20. Durant toute l'implémentation, il faut  mettre en place des processus de tests
    - Tests de toutes les fonctionnalités
21. Implémentation du système qui permet d'envoyer plusieurs ordres à la suite au cube
22. Implémentation de l'application de démonstration (coder l'application)
23. Configuration du serveur pour recevoir l'API