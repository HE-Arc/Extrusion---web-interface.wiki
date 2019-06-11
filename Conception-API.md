# Conception API

### led:
Paramètres allumer led:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- square_index [0-23]
- ledstrip_index [0-3]
- led_index [0-26]

Paramètres animation:
- animation [animation_index]
- speed [0-5]
- loop_times [times], 1 par défaut


### ledstrip:
paramètres allumer ledstrip:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- square_index [0-23]
- ledstrip_index [0-3]

Paramètres animation
- animation [animation_index]
- speed [0-5], 2 par défaut
- loop_times [times], 1 par défaut

### square:
paramètres allumer square:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- square_index [0-23]

Paramètre animation
- animation [animation_index]
- speed [0-5], 2 par défaut
- loop_times [times], 1 par défaut

### face:
paramètres allumer face:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- animation [animation_index]

Paramètre animation:
- speed [0-5], 2 par défaut
- loop_times [times], 1 par défaut

### cube:
paramètres allumer cube:
- brightness [0-255], 16 par défaut


Paramètre animation:
- animation [animation_index]
- speed [0-5], 2 par défaut
- loop_times [times], 1 par défaut

### gestion:
Uniquement accessible par un master. Permet de nettoyer la file d'envoie et de passer le cube en mode master

Fonctions:
- Clean la file de séquences en attentes
- Lancer l'animation d'attente
- Mettre le cube en mode master

### Séquence
Page qui reçois les séquences. La séquence est envoyé sous format text charset utf8.

### état
Page qui retourne le mode et l'état du cube <br/>
mode: master, user<br/>
state: free, busy

## Exemple d'utilisation de l'API
### Code exemple
Diriger un serpent de 2 ledstrips de long sur la face 0 du cube. Le serpent est dirigé avec le clavier (le serpent bouge avec la dernière touche appuyée), ne peut pas mourir et il bouge toute les 2 secondes. Il démarre en haut à gauche en regardant la face en face et part à droite. touche q pour terminer.

Le code si dessous est un exemple et nécessite des améliorations et optimisations.

### Premier système de coordonnées:
### Snake en python : 
https://github.com/HE-Arc/Extrusion---web-interface/blob/master/documentation/snake.py

### Premier système de coordonnées:
### Snake en python : https://github.com/HE-Arc/Extrusion---web-interface/blob/master/documentation/snake.py
https://github.com/HE-Arc/Extrusion---web-interface/blob/master/documentation/snake_coord_2.py
