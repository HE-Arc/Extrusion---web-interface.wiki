# Conception 
## Conception stockage et coordonnées
[[conception/diagram_data.PNG]]
[[conception/led.PNG]]

## Conception API
### séquence
#### Fonction
- start(), active le mode séquence
- end(nb_request, seconde), 1 seconde par défaut

### led:
paramètres:
- brightness [0-255]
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
- light_time [seconde], -1 par défaut
- loop_times [times], 1 par defaut

#### fonction:
Lance une animation:
- animate_ledstrip(animation_index, speed, loop_times)
Allume un ledstrip:
- light_ledstrip(face_index, square_index, ledstrip_index, light_time)

### square:
paramètres:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- square_index [0-23]
- animation [animation_index]
- speed [0-5], 2 par défaut
- light_time [seconde], -1 par défaut
- loop_times [times], 1 par defaut

Lance une animation:
- animate_square(animation_index, speed, loop_times)
Allume une square:
- light_square(face_index, square_index, light_time)

### face:
paramètres:
- brightness [0-255], 16 par défaut
- face_index [0-5]
- animation [animation_index]
- speed [0-5], 2 par défaut
- light_time [seconde], -1 par défaut
- loop_times [times], 1 par defaut

Lance une animation:
- animate_face(animation_index, speed, loop_times)
Allume une face:
- light_face(face_index, light_time)

### cube:
paramètres:
- brightness [0-255], 16 par défaut
- animation [animation_index]
- speed [0-5], 2 par défaut
- light_time [seconde], -1 par défaut
- loop_times [times], 1 par defaut

Lance une animation:
- animate_cube(animation_index, speed, loop_times)
Allume une cube:
- light_square(light_time)

### pseudo code

```c
start();
light_face(0, 3);
light_ledstrip(2, 4, 2, 4);
anime_face(3);
light_square(1, 23, 10, 4);
end(4, 4);

```

## Multi-utilisateur
### Mode:
#### Mode free:
1. File de séquences envoyées par des utilisateurs ou instructions directes limitées à 10 secondes.
2. File d'attente avec nombre d'ordre en attente
3. Tout limiter à 10 secondes sauf si pas d'ordre dans la file


#### Mode master (1 utilisateur)
Une Master à le contrôle total et peut envoyer des séquences ou des instructions directes (seul un admin peut changer de mode)

### Besoin d'authentification
Seule les applications autorisées doivent avoir le droit d'accéder aux commandes du cube. Il faut savoir si celui qui envoie la requête est un master ou un user normal.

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






