Ce document contient toutes les informations importantes sur la partie réseau du projet.
# Infrastructure 
[[img/infrastructure.PNG]]

| N° | Protocole | Description |
| -------- | -------- | -------- |
| 1     | Artnet    | Un envoi un paquet Artnet sur le réseau avec l'adresse du cube avec les données dmx|
| 2     | Artnet    | Le paquet est envoyé à la bonne adresse ip  |
| 3    | Artnet     | Le paquet est envoyé à la bonne adresse ip     |
| 4     | DMX    | Les données DMX du paquet sont envoyées au bon cube et au bon univers    |
| 5    | DMX     | Les données DMX du paquet sont envoyées au bon cube et au bon univers   |

## Node Artnet DMX
Le Node est relié au réseau pas un port RJ45 et possède une adresse Ip. C'est ce node qui se charge d'envoyer les données au bon univers. 


# Art-Net
- On peut envoyer à une adresse un maximum dev44 paquets/seconde
- Il existe deux modes: synchrone et asynchrone
 - synchrone: empile les paquets et envoie tout d'un seul coup
 - asynchrone: les paquets sont transmis au cube dans l'ordre ou ils arrivent
- un paquet a un keep-alive de 4 secondes. Si rien est envoyé après 4 secondes, il attend de recevoir une frame à 0 avec un start code (il faut encore faire des recherches de ce coté là).
 - Il démarre en mode asynchrone. 
 - s'il est en mode synchrone et qu'il ne reçoit rien pendant 4 secondes, il repasse en mode asynchrone.
   

https://art-net.org.uk/structure/streaming-packets/