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
- brightness [0-255], 16 par défaut
- face_index [0-5]
- square_index [0-23]
- ledstrip_index [0-3]
- animation [animation_index]
- speed [0-5], 2 par défaut

### square:
paramètres:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- square_index [0-23]
- animation [animation_index]
- speed [0-5], 2 par défaut

### face:
paramètres:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- animation [animation_index]
- speed [0-5], 2 par défaut

### cube:
paramètres:
- brightness [0-255], 16 par défaut
- animation [animation_index]
- speed [0-5], 2 par défaut

Pas sûr que le cube supporte un allumage complet

## Multi-utilisateur
### Mode:
#### Mode free:
1. File de séquences envoyées par des utilisateurs ou instructions directes limitées à 10 secondes.
2. File d'attente avec nombre d'utilisateur en attente
3. Tout limiter à 10 secondes sauf si personne dans la file


#### Mode master (1 utilisateur)
Une Master à le contrôle total et peut envoyer des séquences ou des instructions directes (seul un admin peut changer de mode)

### Besoin d'authentification
Seule les applications autorisées doivent avoir le droit d'accéder au commande du cube. Il faut savoir si celui qui envoie la requête est un master ou un user normal. 





