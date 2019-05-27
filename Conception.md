# Conception 
## Conception stockage et coordonnées
[[conception/diagram_data.PNG]]
[[conception/led.PNG]]

## Conception API

### led:
paramètres:
- brightness [0-255]
- face_index [0-5]
- square_index [0-23]
- ledstrip_index [0-3]
- led_index [0-26]
- animation [animation_index]
- speed [0-5]

### ledstrip:
paramètres:
- brightness [0-255]
- face_index [0-5]
- square_index [0-23]
- ledstrip_index [0-3]
- animation [animation_index]
- speed [0-5]

### square:
paramètres:
- brightness [0-255]
- face_index [0-5]
- square_index [0-23]
- animation [animation_index]
- speed [0-5]

### face:
paramètres:
- brightness [0-255]
- face_index [0-5]
- animation [animation_index]
- speed [0-5]

### cube:
paramètres:
- brightness [0-255]
- animation [animation_index]
- speed [0-5]

Pas sûr que le cube supporte un allumage complet

## Multi-utilisateur
### Mode:
#### mode free:
1. File de séquences envoyées par des utilisateurs ou instructions directes limitées à 10 secondes.
2. File d'attente avec nombre d'utilisateur en attente
3. Tout limiter à 10 secondes


#### mode master (1 utilisateur)
Une utilisateur à le contrôle et peut envoyer des séquences ou des instructions directes (seul un admin peut changer de mode)



