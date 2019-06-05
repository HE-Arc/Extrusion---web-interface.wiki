# Conception 
## Conception stockage et coordonnées
[[conception/diagram_data.PNG]]
[[conception/led.PNG]]

## Conception API
#### Fonction
- start(), active le mode séquence
- end(nb_request, seconde), 1 seconde par défaut

### led:
paramètres:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- square_index [0-23]
- ledstrip_index [0-3]
- led_index [0-26]
- animation [animation_index]
- speed [0-5]
- light_time [seconde], -1 par défaut

#### fonction:
Allume une led:
- light_led(face_index, square_index, ledstrip_index, led_index, light_time)

### ledstrip:
paramètres:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- square_index [0-23]
- ledstrip_index [0-3]
- animation [animation_index]
- speed [0-5], 2 par défaut
- loop_times [times], 1 par défaut

#### fonction:
Lance une animation:
- animate_ledstrip(animation_index, speed, loop_times)
Allume un ledstrip:
- light_ledstrip(face_index, square_index, ledstrip_index)

### square:
paramètres:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- square_index [0-23]
- animation [animation_index]
- speed [0-5], 2 par défaut
- loop_times [times], 1 par défaut

Lance une animation:
- animate_square(animation_index, speed, loop_times)
Allume une square:
- light_square(face_index, square_index)

### face:
paramètres:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- animation [animation_index]
- speed [0-5], 2 par défaut
- loop_times [times], 1 par défaut

Lance une animation:
- animate_face(animation_index, speed, loop_times)
Allume une face:
- light_face(face_index)

### cube:
paramètres:
- brightness [0-255], 16 par défaut
- animation [animation_index]
- speed [0-5], 2 par défaut
- loop_times [times], 1 par défaut

Lance une animation:
- animate_cube(animation_index, speed, loop_times)
Allume une cube:
- light_cube()

### gestion:
Uniquement accessible par un master.

Fonctions:
- Clean la file de séquences en attentes
- Lancer l'animation d'attente
- Mettre le cube en mode master

### séquence
Page qui reçois les séquences 

### pseudo code

```c
light_face(0, 3);
light_ledstrip(2, 4, 2, 4);
anime_face(3);
light_square(1, 23, 10, 4);
```

## Multi-utilisateur
### Mode:
#### Mode free:
1. File de séquences envoyées par des utilisateurs limitées à (10 secondes).
2. File d'attente avec nombre d'ordre en attente
3. Tout limiter à (10 secondes) 


#### Mode master (1 utilisateur)
Un Master à le contrôle total et peut envoyer des séquences ou des instructions directes (seul un admin peut changer de mode). Il peut clean la file de séquence ou la mettre en attente.

### Besoin d'authentification
Seule les applications autorisées doivent avoir le droit d'accéder aux commandes du cube. Il faut savoir si celui qui envoie la requête est un master ou un user normal.

### File de stockage des séquences.
Les séquences sont parsées puis stocker dans un file. Le cube redevient complètement noir avant le début de la séquence suivante. Si aucune séquence n'est envoyé on démarre l'animation d’attente. 

## Sécurité
La sécurité repose sur le principe de JSON Web Tokens (jwt). Chaque application qui désire accéder à l'API doit posséder un jwt valide. Chaque jwt possède des informations pour la sécurité de l'API.
- son jti (identificateur unique)
- son identity (master ou user)
- sa date d'expiration
- son statut (révoquer ou non)

#### exemple de token
[[conception/token.PNG]]
#### decode de token
[[conception/decode.PNG]]


### Concept
Le token est signé numériquement avec la clé secrète de l'application, le token contient des informations que l'on peut décoder. Lorsqu'une requête est faite à l'API on decode le token, on le signe numériquement avec la clé secrète et on vérifie que le signature numérique correspond avec celle fournit par le token.

### Base de données
La base de données permet de sauvegarder les tokens autorisés. Les données importantes sont sauvegardées

[[conception/db_secu2.PNG]]

Pour éviter un nombre énorme d'accès important à la base de données les données sont stockées dans un dictionnaire en ram et mis à jour tous les jours.

### Gestion 
Une interface web permet de gérer les tokens. Seul un administrateur peut avoir accès à cette interface
- Créer un nouveau token avec un date d'expiration ou non
- Voir l'ensemble des tokens avec leurs jours restant
- Révoquer un token
- Admettre un token (s'il n'est pas échue)

### organisation
[[conception/gestion.PNG]]

### Page de gestion
[[conception/page1.PNG]]

Page qui réunit les informations sur les tokens émient.

### Pop up de création
[[conception/page2.PNG]]

Pop up pour la création d'un token.


### Utilisation
A chaque requêtes, on va vérifier qu'un token valide est présent dans le header de la requête. Si un token est présent on vérifie sa validité (signature, date d'expiration et statut). Si le token est valide on laisse passer la requête.

## séquence
Les séquences permettent de préparer des instructions à l'avance.

Envoie de requête http avec un Content-Type: application/json. Les commandes sont stockées dans un liste json.

exemple:['commande 1', 'commande 2']<br/>
[] : paramètre<br/>
() : optionnel 

Commande section: [type][section][indexes]([brightness])<br/>
Commande animation: [type][section][animation_index]([time_loop][speed])<br/>
Commande de séquence: [type][commande]([time])

#### Type:
- animation, pour lancer une animation
- section, pour atteindre le cube
- cmd, pour les commandes

#### section
- cube
- face
- square
- ledstrip
- led

### commande
- start, indique le début d'une séquence
- end, indique la fin de la séquence, avec le temps d'attente avant de lancer la suivante.


### fonctionnement
La liste json est paré. Toute le information sont stockées dans une liste de tuple (fonction, arguments). Les commandes entre start et et end sont lancées en même temps. Il faut fournir

### pseudo code
```c
[animation face 2,
 section square 2 12 14,
 section face 1 16]
```



