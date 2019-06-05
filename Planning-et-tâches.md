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
|1  |Définir l'architecture du cube                        |3               |3                    |4                    |           |
|2  |Analyse pour l'application de démonstration           |2               |2                    |5                    |1          |
|3  |Réaction Spécification détaillées                     |4               |2                    |3                    |2          |
|4  |Rédaction état de l'art                               |1               |1                    |2                    |           |
|5  |Ecrire protocole de test pour le réseau               |5               |10                   |15                   |           |
|6  |Ecrire un Protocole de tests pour les leds            |5               |10                   |15                   |           |
|7  |Tests niveau réseau                                   |4               |3                    |4                    |5          |
|8  |Tests des leds                                        |4               |3                    |4                    |6          |
|9  |Etudier le résultats des tests                        |4               |5                    |6                    |7,8        |
|10 |Conception de l'API                                   |5               |20                   |30                   |9          |
|11 |Système d'authentification|5               |20                   |                     |10         |
|12 |Conception du mode multi-utilisateur                  |4               |10                   |15                   |11         |
|13 |Conception système de séquence                        |2               |10                   |15                   |10         |
|14 |Conception de l'application de démonstration          |3               |10                   |12                   |13         |
|15 |Mettre à jour le simulateur le simulateur             |1               |2                    |5                    |           |
|16 |Implémentation de l'adressage dans l'API              |5               |                     |                     |10         |
|17 |Implémentation des primitives de base                 |5               |                     |                     |10,16      |
|18 |Implémentation du multi-utilisateur                   |2               |                     |                     |12         |
|19 |Implémentation du système d'authentification          |4               |                     |                     |11         |
|20 |Ecrire Protocole de tests de l'API                    |5               |                     |                     |           |
|21 |Implémentation du système de séquence                 |1               |                     |                     |13         |
|22 |Implémentation de l'application de démonstration      |2               |                     |                     |14         |
|23 |Configuration serveur et déploiement     |3              | 5                    |   10                  |         |



## Description tâches
1. Comprendre comment marche le cube (réseau et leds) et trouver un système de coordonnées et un dépliage qui sera la référence pour le projet
    - Comprendre le câblage
    - Trouver un système de coordonnées
    - Trouver un dépliage

2. Analyse des solutions pour créer un application de démonstration qui emploie l'API

3. Décrire le projet et toute ses spécifications afin de savoir les objectifs à atteindre

4. Etude des différentes technologies utile pour le projet
 
5. Les premiers tests ont montrés que la partie réseau est complexe et pas bien comprise. Il faut donc mettre en place un protocole de test pour comprendre en profondeur le fonctionnement des protocoles et du cube.
    - Prise en main du matériel de test en local 
    - Tester de commande
    - Tester la synchronisation
    - Tester les limites de la librairie StupidArtnet
    - Tester la fréquence


6. Cette partie sert à comprendre comment atteindre les leds. Il faut comprendre le câblage voir si tout fonctionne et ensuite essayer de trouver pour chaque led son adresse
    - Tester le câblage du cube
    - Tester l'adressage des leds
    - Vérifier le fonctionnement des leds

7. Les tests peuvent se faire en deux étape. Première étapes en local et dans un deuxième temps sur le cube lui même.
    - Tester en local 
    - Tester sur le cube

8. Il faut exécuter le protocole de test pour comprendre l'adressage des leds
    - Tester sur le cube

9. Après avoir fait les tests il faut en tirer des conclusion et voir jusqu'ou on peut fixer les limites de l'API. Il faut essayer de faire correspondre le système d'adressage choisi avec les résultats et voir si il est toujours approprié
    - Faire correspondre le système de coordonnées choisi avec l'adressage physique

10. Il faut établir un conception de base de l'API, comment on atteints un leds, les requêtes que l'on peut envoyer, les réponses que peut fournir l'api, retourner l'état du cube.
    - Base de l'API- Définir niveau de profondeur


11. Mettre en place un système d'authentification pour permettre seulement aux personnes autorisées d'avoir accès au cube.

12. L'api doit fournir un système de buffer pour gérer plusieurs utilisateurs en même temps
13. Mettre en place un système de séquences pour permettre d'envoyer des des ordres à la suite au cube
14. Créer des maquettes et des diagrammes de conceptions pour l'application web de démonstration
15. Une fois les adresses des leds connues il faut modifié le simulateur pour correspondre à la réalité

16. Mettre en mémoire ou en DB les informations d'adressage du cube
17. Implémenter les fonctions de bases pour atteindre le cube depuis l'API
18. Implémenter les fonctions de file pour permettre à plusieurs utilisateurs de se connecter et d'envoyer des ordres au cube
19. Implémenter un système d'authentification pour les utilisateurs qui on le droit d'accéder au cube
20. Durant toute l'implémentation il faut  mettre en place des processus de tests
    - Tester toute les fonctionnalités
21. Implémenter le système qui permet d'envoyer plusieurs ordre à la suite au cube
22. Implémenter l'application de démonstration (coder l'application)
23. Configurer le serveur pour recevoir l'api