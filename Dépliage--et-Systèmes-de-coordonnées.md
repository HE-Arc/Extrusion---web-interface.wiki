# Dépliage et systèmes de coordonnées
## Introduction
Cette page présente le dépliage 2d et le système de coordonnées qui ont été retenus. Le dépliage est tel qu'il pourrait être représenter dans l'application de démonstration. Le système de coordonnées est une façon d'atteindre chaque partie du cube avec un système cohérent.

Issue sur le dépliage du cube: 

https://github.com/HE-Arc/Extrusion---web-interface/issues/2

Conversation Slack où le dépliage est mentionné: 

https://cubecaseachocs.slack.com/archives/CGKGKJ9QA/p1551965116007700


 
## Proposition de dépliage
## Référence pour le dépliage 
### Schématique
[[img/depliage/base.PNG]]
### Réel
[[img/reel2.PNG]]

## Dépliage
L'idée de se dépliage et de voir le cube comme si les parois était tomber sur les cotés.
[[img/depliage/depliageOKPLus.PNG]]

Avec ce dépliage on a une bonne représentation du cube en 2D. Le placement des parties haute est cependant subjectif.
- Avantage
  - On peut s'imaginer le pliage du cube
  - On peut bien suivre un parcours sur le cube
- Désavantage
  - Il peut y avoir une confusion entre le haut et le bas


## système de coordonnées
[[img/depliage/coord.PNG]]

Pour ce système de coordonnées on divise le cube par face numérotée. Chaque face possède son propre système de coordonnées (x,y) pour trouvé un carré de ledstrips. Pour chaque carré de lesdstrips on numérote les arrêtes de 1 à 4. Pour chaque ledstrip on numérote les leds de 0 à 26.

Ce système est très pratique si on veut atteindre un partie du cube comme une face ou une rangée de ledstrips et a l'avantage d'avoir un système parallèle pour chaque face du cube.

- Avantages
    - Permet d'accéder facilement au différente partie du cube
    - Bonne représentation mentale des différentes parties
    - Chaque face à le même système

- Désavantages
    - Certaines ledStrips et donc leds on plusieurs adresses.
    - Beaucoup de coordonnées pour atteindre une led 