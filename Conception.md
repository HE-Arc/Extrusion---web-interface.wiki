# Conception 
## Conception stockage et coordonnées
[[conception/diagram_data.PNG]]

## Conception API
https://github.com/HE-Arc/Extrusion---web-interface/wiki/Conception-API

## Conception séquence
[[https://github.com/HE-Arc/Extrusion---web-interface/wiki/Conception-S%C3%A9quence]]

## Conception Sécurité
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

## Conception multi-utilisateur
### Mode:
#### Mode free:
1. File de séquences envoyées par des utilisateurs limitées à x secondes.
2. Lorsqu'une séquence est en cours d’exécution le cube se met dans l'état busy (si le temps le permet prévoir une file d'attente pour les séquences)

#### Mode master (1 utilisateur)
Un Master à le contrôle total et peut envoyer des séquences ou des instructions directes (seul un admin peut changer de mode). Il peut clean la file de séquence ou la mettre en attente.

### Besoin d'authentification
Seule les applications autorisées doivent avoir le droit d'accéder aux commandes du cube. Il faut savoir si celui qui envoie la requête est un master ou un user normal.

## Conception application de démonstration 
[[https://github.com/HE-Arc/Extrusion---web-interface/wiki/Conception-Application-de-d%C3%A9monstration]]
