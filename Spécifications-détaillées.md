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

## Application de démonstration
