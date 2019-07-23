# documentation cube

## ledstrip
### demi cube
- selon x: 8*7=56 ledstrips
- selon y: 6*9=54 ledstrips
- ailes: 10*2=24 ledstrips
------
total: 134 ledstrips

## cube 
cube= 134*2= 268 ledstrips.

Dans le cube reel, il y a 2 univers qui ont une panne physique. (4b / 8b).
 
## Premier système de coordonnées
[[img/cube3.PNG]]

## Réseau local cube
[[img/network.PNG]]

## Schéma de l'installation
[[img/schema2.jpeg]]

## Image des Racks (câblage)
[[img/rack.jpg]]

## Subnet, Universe (SubUni)
Le subnet et l'universe sont représentés sur 8 bits. Il y a 4 bits pour le subnet et 4 bits pour l'universe.
Le subnet et l'universe sont dans le même octet.
Il y a donc maximum 16 universes par subnet et 16 subnets.
Dans l'adressage du cube, il n'y a pas de subnet. L'octet est entièrement appelé universe.
exemple universe 35:

[[img/subuni.PNG]]
Universe 35 => Subnet 2, Universe 3

## dépliage
Pour la première partie du dépliage, on va prendre pour base les morceaux présents dans l'image suivante. 
[[img/depliage/base.PNG]]

Dans un premier temps, on peut mettre à plat toutes les faces du cube et assembler les parties du haut et du bas.
Voici quelques exemples de dépliage à plat avec un assemblage des petites parties.
[[img/depliage/plat1.PNG]]
- Avantages:
  - Représentation simple .
  
- Désavantages: 
  - Ne montre pas clairement les spécificités du cube (haut et bas coupé)

Une deuxième approche consiste à mettre les parties en forme de "T".
Voici quelques exemples de dépliage à plat avec un assemblage des petites parties en forme de "T".
[[img/depliage/T.PNG]]
- Avantages
  - Dépliage standard et connu
- Désavantages
  - Ne montre pas bien les spécificités du cube (haut et bas coupé)
  - Trop long par rapport à la largeur

Ensuite on peut voir le cube comme un seul rectangle avec toutes les faces collées.
[[img/depliage/rectangle.PNG]]
- Avantages
  - Une seule surface
  - Simple à trouver un systèmes de coordonnées
- Désavantages
  - Ne conserve plus du tout l'aspect de faces et de cube.

Il est aussi possible de donner de la perspective en 2D
[[img/depliage/2d_3d.PNG]]
- Avantages
  - Bonne vision 2D_3D du cube
- Désavantages
  - Difficile de représenter le dépliage à plat
  - Le quadrillage est difficilement visible

Une autre vision est la représentation en forme de cercle
[[img/depliage/rond.PNG]]
- Avantages
  - Séparation des parties hautes et basses
  - Cube plus proche de la réalité
- Désavantages
  - Le système de coordonnées peut être coupé si on veut être proche des faces.

On peut aussi voir le cube comme si on l'écrasait sur le sol
[[img/depliage/ecrasement.PNG]]
- Avantages
  - On peut s'imaginer le pliage du cube
- Désavantages
  - Il peut y avoir une confusion entre le haut et le bas.