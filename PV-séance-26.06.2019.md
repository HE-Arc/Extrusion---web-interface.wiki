# PV séance 26.06.2019

Procès verbal de le séance du 26.06.2019 à la HE-Arc Neuchâtel.

Ce document résume la séance du 26.06.2019 du projet Extrusion---web-interface du travail de Bachelor de Charles-Lewis Jaggi.

Personnes présentes:
 - HE-ARC
    - M. David Grunenwald
    - M. Lukas Bitter
- Mandants
    - M. Antoine Induni
    - M. Jean-Marie Lehmann 
- Étudiants
    - M. Charles-Lewis Jaggi (Cube)

Le séance commence par une présentation des travaux réaliser par l'étudiant.

La présentation commence par les tests réseaux effectués. Il est expliqué que l'api reprends le fonctionnement de map mapper, c'est à dire que tous le univers sont envoyés avec un fps. Il est aussi dit que le cube est à état, si on allume une led, elle reste allumé tant qu'on dit pas explicitement de l'éteindre.

Ensuite, l'adressage est évoqué, certaines ledstrip ne fonctionnent pas. Pour l'instant les ledstrips qui ne fonctionne pas seront pas remplacé.

La présentation se poursuit par l'explication des différents systèmes de coordonnées. Le système de coordonnées (face, square, ledstrip, led) est plus destiné au séquence car plus facile de se le représenté mentalement et le deuxièmes système est plus destiné à la logique, [systèmes de coordonnées](https://github.com/HE-Arc/Extrusion---web-interface/wiki/D%C3%A9pliage--et-Syst%C3%A8mes-de-coordonn%C3%A9es).  

Monsieur Jaggi présente ensuite les deux façon d’accéder au cube. La méthode directe qui permet d'envoyer des ordres directement su au cube et la méthode des séquences pour envoyer des animations pré programmées. Un Exemple de code pouvant être envoyer est présenté. Monsieur Induni demande si on peut envoyer plusieurs séquence peuvent être lancer en même temps. La réponse est que ce n'est pas possible actuellement. La question des délais lors des animations est soulevée. Monsieur Lehmann rappelle que on ne connait les capacités du protocole entre les nodes et les leds et que si c'est fluide visuellement c'est ok, une amélioration est de suivre [cette issue](https://github.com/HE-Arc/Extrusion---web-interface/issues/3). Ensuite est abordé le sujet de la file de séquences. A l'heure actuel on peut enfiler les séquences dans un buffer, reset le buffer et arrêter un séquence en cours. Il est proposé de d'offrir plus de possibilité de gestions de la file comme ajouter une séquence ou on veut ou supprimer celle que l'on veut.

Monsieur Jaggi précise qu'il y a deux modes. Le mode master pour envoyé des séquences en directe et des séquences et le mode user pour envoyer des séquences. Si un séquence est en cours le cube est en mode busy et on ne peut pas envoyer de commande en directe.

La sécurité de l'api avec les jw token est expliqué. Les tokens ont une date de validité et on peut les revoker. Il contiennent le mode de l'utilisateur ou master ou user.

Monsieur Jaggi donne rend compte des tests effectuer sur le cube le 26.06.2019. Toute les fonctionnalité décrite ci-dessus sont fonctionnelles. Pour un chenillard on arrive à être fluide avec un delay de 0.02 secondes avec un fps de 90 pour l'envoie artnet.

Un discussion s'engage sur comment déployer l'api. Monsieur Induni propose de déployer sur un Raspberry pi. Monsieur Lehmann propose aussi de mettre l'api sur le mac à disposition à la case à chocs. Il va aussi regardé comment organiser le réseau pour offrir un accès vers internet.

Monsieur Jaggi expose ensuite ces idées pour l'application de démonstration. Pour la partie en directe un jeu de movement d'un serpent est proposé. Monsieur Induni propose un jeu ou on peut faire bouger verticalement et horizontalement des rangés de ledstrip. Un jeu de mémoire comme simon est également proposé. L'application de démonstration devra aussi proposé un moyen de gérer des séquences (en enregistrer en base de données par exemple) et un système d'administration du cube, des tokens, et des séquences.

Monsieur Induni propose aussi pour un rendu plus visuel de mettre à jour le simulateur.

La séance continue avec un mise au claire des taches pour le suites et fin du projet.

Un liste de taches et un ordre est établit:
1. Sécurité 
2. Gestion de la file en backend
3. Mettre à jour le simulateur
4. Application de démonstration
5 Déploiement

Le séance est levée

 

 