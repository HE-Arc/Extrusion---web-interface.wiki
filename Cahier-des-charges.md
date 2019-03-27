# Cahier des charges

## description du projet

La case-à-chocs possède un cube extrudé composé de leds. Ce cube possède à l'heure actuelle une seule animation qui tourne en boucle. Le cube à été livré avec la possiblité de créer des animations avec le logicel MadMapper. Le but du projet est de fournir une abstraction pour remplacer le logiciel MapMapper et d'offrir la possibilité à des utilisateurs de communiquer facilement avec le cube. 
Le projet se porte donc sur une API qui permet de communiquer avec le cube par le web.

## Fonctionnalités
L'API doit partir de primitives de base et fournir des fonctions plus complexes.

Le cube est composé de plusieurs parties:
- Une led appelée pixel
- Une barre, composée de 27 leds appelée ledstrip

## Protocole de test
Le fonctionnement du cube n'est pas clair et établit. Il faut donc établir un protocole de test pour comprendre comment on peut envoyer des informations au cube et surtout comprendre son mappage.
- protocole de test réseau
- protocole de test leds

### Fonction d'accès au cube de l'API
1. Allumer une led individuellement:
    L'api doit offrir la possibilité d'allumer une seule led. Cette fonction est la primitive de base de l'api.
2. Allumer une ledstrip:
    Deuxième Primitive de l'API, permet d'offrir un accès à toutes les ledstrip du cube.
3. Allumer une arête de cube.
    Fournit un accès aux 12 arêtes du cube
4. Allumer tout le cube
5. Proposer un  système de séquence à envoyer à l'API
   Permet d'envoyer directement un animation à l'API


L'API doit gérer plusieurs autres fonctions qui n'ont pas de rapport avec le positionnement.
### Fonction d'animation

1. Gérer l'intensité lumineuse des leds
2. Gérer le temps d'illumination
3. Fournir des animations préconfigurées
    - par ledStrip
    - par arête

### Multi session
L'API doit fournir la possibilité de gérer plusieurs utilisateurs connectés en même temps sur l'API. Elle doit aussi permettre de redonner le contrôle à un master à tout moment.

## Proposition d'application de démonstration
Il faut fournir une application web qui met en valeur les fonctionnalités de l'API. Un dépliage du cube et présenter, on peut sélectionner plusieurs parties du cube, un jeu d'animation est proposé pour chaque partie sélectionnable. on peut soit lancer l'animation sélectionner soit créer un séquence à envoyer.
### Parties du cube
- les 4 "faces"
- les rangées de carrées horizontales et verticales
- les rangées de ledstrips horizontal et verticales
- les ledstrips

### Fonctionnalité:
- créer un animation
- se connecter
- envoyer l'animation au cube,
- créer une séquence d'animation
- envoyer un animation en directe (sans séquence)

### Fonctionnalités avancées
- Passer sur le cube avec doigt ou souris et allumer les leds.


# Tâches

Tâches principales
- Analyse de l'adressage du cube
- Analyse des scriptes python 
- Définir des représentations du cube
- Analyser plusieurs systèmes de coordonnées pour le cube
- Etablir un protocole de test
- Finalisation du simulateur
- Créer un adressage logique pour le cube
- Créer une API 
- Créer un moyen d'authentification
- Gérer une queue pour les appels à l'API
- Gérer les concurrences de l'API
- Créer une application de démonstration