Procès verbal de le séance du 06.03.2019 à la La Case à Chocs de Neuchâtel.

Ce document résume la séance de livetesting du cube présent à la Case à Chocs du projet Extrusion---web-interface du travail de bachelor de Charles-Lewis Jaggi.

Personnes présentes:

 - HE-ARC
    - Mme. Magali Stéphanie Frölich
    - M. Lukas Bitter
 - Interlocuteurs pour les étudiants et responsable de la séance pour la Case à Chocs
    - M. Antoine Induni
 - Étudiants
    - M. Charles-Lewis Jaggi (Cube)

Résumé de la Séance: La séance avait pour but de vérifier l'adressage des leds du simulateur en comparaison avec le cube physique et de valider l'envoi des ordres au cube par le protocole ArtNet/DMX sur le réseau.

Madame Magali Frölich se connecte au réseau local où est connecté le cube pour lancer les scripts python. Le logiciel MadMapper est aussi utilisé avec l'animation du cube pour regarder le comportement en live et réseau.

On remarque tout de suite que certaines ledStrips ne s'allument pas.

On remarque aussi que lorsqu'on envoie un ordre au cube, les leds s’éteignent au bout d'environ 3 secondes alors que lorsqu'on fait pause avec MadMapper, elles restent allumées. Pour faire fonctionner les scripts, il faut lancer l'animation avec MadMapper et ensuite lancer un script pour que l'ordre soit effectué sur le cube.
On observe qu'avec MadMapper, c'est presque instantané mais qu'avec les scripts, il y a un peu de latence.

Sur la structure du cube, on a observé que les deux parties du cube sont inversées par rapport aux IP, ce qui inverse aussi l'adressage. Sur la Partie ToitVitre, on remarque également que le haut est en bas. 

Il y a un autre bug sur la partie ToitVitre : une croix du milieu de la partie basse se retrouve en haut du cube au lieu d'en bas (cf. photo ci-dessous).
[[img/cube_inversion.jpg]]

Pour le tests de l'allumage des rangées de ledstrips verticales sur le coté CaseCheminée, cela a fonctionné mais on observe que certaines rangées ne fonctionnent plus cf. photo ci-dessous.
[[img/cube_ok.jpg]]

Lorsqu'on effectue le même test sur la partie ToitVitre, les ledstrips s'allument sans logique sur le cube (Peut-être dû à l'inversion des deux IP et du haut et du bas).

Pour la latence et les erreurs réseau des scripts, Madame Magali Frölich a effectué des écoutes du réseau avec WireShark pour comparer le trafic entre les scripts et MadMapper. On a pu observer que MadMapper emploie les séquences du protocole ArtNet.

Il est proposé à monsieur Jaggi de mettre en place un protocole de tests avec MadMapper, comme par exemple, allumer chaque ledSrips et regarder à quelle adresse elle correspond et de modifier le simulateur en fonction. 

Il est proposé de fournir une licence MadMapper à Monsieur Jaggi pour pouvoir effectuer les tests et comprendre l'envoi des informations au cube sur le réseau.

Enfin, il est remarqué que les leds sur les ledstrips sont dans l'ordre inverse dans le simulateur.


## Liste de Remarques et idées de solutions
- Fonctionne plutôt bien avec madMapper
- On arrive à allumer les ledStrips verticales de CaseCheminée avec le script python
- Certaines ledStrips ne s'allument pas
  - Certaines leds ne sont pas fonctionnelles, branchement en série sur une ledstrip (si un morte, toute la ledstrip est morte)
- Les leds s'éteignent au bout de environ 3 secondes à la fin du script
  - Si le controller ne reçois rien au bout de 4 secondes il se met en état pause
- On ne peut pas relancer de script sans relancer MadMapper
   - Le controller se met dans un état de pause et doit recevoir un instruction pour se remettre à ecouter (ArtSync)
- Avec madMapper les leds restent allumées
   - Regarder la partie synchrone, asynchrone du protocole Artnet
- L'IP de ToitVitre et CaseCheminée sont inversées
- Lorsqu'on allumer les rangés verticales de ledstrips sur ToitVitre, ça allume des leds random
   - Il y a des erreurs dans l'adressage du fichier json par rapport à MadMapper (mais pas sur les ledStrip verticales)
- Le sens des leds dans une ledstrip est l'inverse du simulateur
- Certaines ledstrips de la partie basse s'allume en haut.

### Conclusion
- Il faut analyser le réseau et le protocole ArtNet pour comprendre comment fonctionne MadMapper pour pouvoir créer un script de test.
- Il faut mettre en place un protocole de test qui vérifie tout les ledStrips du cube pour connaitre leurs adresses.

 
