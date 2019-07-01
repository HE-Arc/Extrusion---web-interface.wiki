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
- Étudiant
    - M. Charles-Lewis Jaggi (Cube)

Le séance commence par une présentation des travaux réalisés par l'étudiant.

La présentation commence par les tests réseaux effectués. Il est expliqué que l'api reprend le fonctionnement de map mapper, c'est-à-dire que tous le univers sont envoyés avec un fps. Il est aussi dit que le cube est "à état", si on allume une led, elle reste allumée tant qu'on ne dit pas explicitement de l'éteindre.

Ensuite, l'adressage est évoqué, certaines ledstrips ne fonctionnent pas. Pour l'instant les ledstrips qui ne fonctionnent pas ne seront pas remplacés.

La présentation se poursuit par l'explication des différents systèmes de coordonnées. Le système de coordonnées (face, square, ledstrip, led) est destiné aux séquences car plus facile de se le représenter mentalement et le deuxième système est destiné à la logique, [systèmes de coordonnées](https://github.com/HE-Arc/Extrusion---web-interface/wiki/D%C3%A9pliage--et-Syst%C3%A8mes-de-coordonn%C3%A9es).  

Monsieur Jaggi présente ensuite les deux façons d’accéder au cube. La méthode directe qui permet d'envoyer des ordres directement au cube et la méthode des séquences pour envoyer des animations pré-programmées. Un Exemple de code pouvant être envoyé est présenté. Monsieur Induni demande si on peut envoyer plusieurs séquences pouvant être lancées en même temps. Ce n'est pas possible actuellement. La question des délais lors des animations est soulevée. Monsieur Lehmann rappelle qu'on ne connait les capacités du protocole entre les nodes et les leds et que si c'est fluide visuellement c'est ok, une amélioration possible est de suivre [cette issue](https://github.com/HE-Arc/Extrusion---web-interface/issues/3). Ensuite est abordé le sujet de la file de séquences. A l'heure actuelle, on peut enfiler les séquences dans un buffer, reset le buffer et arrêter un séquence en cours. Il est proposé de d'offrir plus de possibilités de gestion de la file comme ajouter une séquence où on veut et la supprimer .

Monsieur Jaggi précise qu'il y a deux types d'utilisateur, le type "master" pour envoyer des ordres en direct et des séquences et le type "user" pour envoyer uniquement des séquences. Si une séquence est en cours, le cube est en mode busy et on ne peut pas envoyer de commande en direct.

La sécurité de l'api avec les jw token est expliqué. Les tokens ont une date de validité et on peut les revoker. Ils contiennent le type de l'utilisateur master ou user.

Monsieur Jaggi rend compte des tests effectués sur le cube le 26.06.2019. Toutes les fonctionnalités décrites ci-dessus sont fonctionnelles. Pour un chenillard, on arrive à être fluide avec un "delay" de 0.02 secondes avec un fps de 90 pour l'envoi artnet.

Un discussion s'engage sur comment déployer l'api. Monsieur Induni propose de déployer l'api sur un Raspberry pi. Monsieur Lehmann propose aussi de mettre l'api sur le mac à disposition à la case à chocs. Il va aussi regarder comment organiser le réseau pour offrir un accès vers internet.

Monsieur Jaggi expose ensuite ces idées pour l'application de démonstration. Pour la partie en direct, un jeu de mouvements d'un serpent est proposé. Monsieur Induni propose un jeu où on peut faire bouger verticalement et horizontalement des rangées de ledstrip. Un jeu de mémoire comme "simon" est également proposé. L'application de démonstration devra aussi proposer un moyen de gérer des séquences, comme par exemple les enregistrer en base de données et un système d'administration du cube, des tokens, et des séquences.

Monsieur Induni suggère aussi, pour un rendu plus visuel, de mettre à jour le simulateur.

La séance continue avec une mise au clair des tâches pour la suite et fin du projet.

Une liste de tâches ordonnées est établie:
1. Sécurité (jw token)
2. Gestion de la file en backend
3. Mise à jour du simulateur
4. Application de démonstration
5. Déploiement

La séance est levée.

 

 