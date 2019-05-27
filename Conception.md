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
