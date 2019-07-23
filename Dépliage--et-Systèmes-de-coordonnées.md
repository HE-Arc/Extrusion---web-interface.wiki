# Dépliage et systèmes de coordonnées
## Introduction
Cette page présente le dépliage 2D et le système de coordonnées qui ont été retenus. Le dépliage est tel qu'il pourrait être représenté dans l'application de démonstration. Le système de coordonnées est une façon d'atteindre chaque partie du cube avec un système cohérent.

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
L'idée de ce dépliage est de voir le cube comme si les parois étaient tombées sur les cotés.
[[img/depliage/depliageOKPLus.PNG]]

Avec ce dépliage, on a une bonne représentation du cube en 2D. Le placement des parties hautes est cependant subjectif.
- Avantages
  - On peut s'imaginer le pliage du cube
  - On peut bien suivre un parcours sur le cube
- Désavantages
  - Il peut y avoir une confusion entre le haut et le bas


## système de coordonnées
### Premier système
[[img/coord1.PNG]]

Pour ce système de coordonnées, on divise le cube par face numérotée. Les carrés de chaque face sont numérotés de 0 à 23. Pour chaque carré de ledstrips, on numérote les arrêtes de 1 à 4. Pour chaque ledstrip on numérote les leds de 0 à 26. Le sens des leds dans les ledstrips suit celui des squares, gauche à droite, haut en bas.

Ce système est très pratique si on veut atteindre un partie du cube comme une face ou une rangée de ledstrips et a l'avantage d'avoir un système parallèle pour chaque face du cube.

- Avantages
    - Permet d'accéder facilement aux différentes parties du cube
    - Bonne représentation mentale des différentes parties
    - Chaque face a le même système

- Désavantages
    - Certaines ledstrips et donc leds ont plusieurs adresses.
    - Beaucoup de coordonnées pour atteindre une led 

### Deuxième système
#### Description
Ce deuxième système s'inspire du système de coordonnées d'un espace 3D. Chaque ledstrip possède une coordonnée (x,y,z).
Il reprend le système fourni [ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Documentation-cube) en y ajoutant un 3ème plan. Le (0,0,0) est situé en bas du cube entre les faces Case et Cheminée. Toutes les coordonnées se situent dans la  partie positive de chaque plan. On rajoute ensuite une coordonnée pour atteindre une led d'une ledstrip (0 à 26). Le sens des leds dans une ledstrip suit celui du système de coordonnées.

#### système d'axe
[[img/axe.PNG]]

Ce système est pratique quand il y a de la logique. Il ne possède pas deux adresses pour certaines ledstrips, ce qui aide  beaucoup dans la logique.

#### exemple coordonnées face Cheminée
[[img/cheminee.PNG]]

#### exemple coordonnées face Haut
[[img/haut.PNG]]

- Avantages
    - Permet facilement d’implémenter une logique d'accès
    - Représentation mathématique 
    - Plus facile de se représenter la 3D du cube
    - Les ledstrips ont une seule adresse

- Désavantages
    - Difficile de se représenter le système lorsqu'on est en face du cube
    - Le système prends une 3ème dimension
