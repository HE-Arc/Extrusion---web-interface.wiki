# Spécifications détaillées

## Création d'une API REST
L'API REST sert de liaison entre un utilisateur et le cube. Elle permet une abstraction haut niveau pour communiquer avec le cube. L'API doit répondre à plusieurs critères
- Pouvoir atteindre toutes les parties fonctionnelles du cube
    - face
    - rangée horizontale, verticale de carrées 
    - rangée horizontale, verticale de ledstrips
    - Ledstrip
    - led

- On doit pouvoir gérer une file d'envoie. Si plusieurs utilisateurs sont connectés au cube en même temps, il faut gérer un ordre de priorité pour envoyer les instructions au cube.

- Un administrateur doit pouvoir reprendre le contrôle à tout moment. Un superUser peut si il le veut prendre le contrôle total du cube et mettre en attente ou vider la file d'envoie.

- Prévoir une animation si rien n'est envoyé à l'API (reprendre celle de MadMapper.

- Prévoir un fonction de réinitialisation (Tout remettre à 0)


## Création de Tests
L'infrastructure et les protocoles de communication entre le réseau et le cube ne sont pas comprises à 100%. Il faut donc établir 2 phases de tests pour être sûr de comprendre le fonctionnement et le comportement du cube.
- La première phase de test se concentre sur la partie réseau. Il faut établir un protocole de test rigoureux pour arriver à comprendre le fonctionnement du cube en fonction des paquets envoyer. Les test s'effectue en 2 temps.
    - En local avec du matériel similaire mais pas complètement identique. Permet de comprendre le fonctionnement des leds et sa réaction au informations envoyée sur le réseau.
    - Sur le cube lui même pour valider les tests local et être sur du comportement du cube.
- La deuxième phase emploie les résultats de la première phase de test pour comprendre comment les leds fonctionnent. Il faut comprendre 2 paramètres importants.
    - Le câblage
    - l'adressage

Ces test permettent de posséder des bases solides pour commencer la conception de l'api.

## Application de démonstration
L'application de démonstration permet de mettre en valeur le fonctionnement de l'api.
C'est un application web 
- Permet d'allumer des leds en direct
- Permet d'envoyer un séquence d'animation
- Permet de se connecter (multi-utilisateur)
- Permet au superUser de reprendre la main
    - Réinitialiser le cube
    - lancer l'animation de base.