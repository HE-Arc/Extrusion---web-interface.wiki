Procès verbal de le séance du 06.03.2019 à la La Case à Chocs Neuchâtel.

Ce document résume la séance de livetesting du cube présent à la Case à Chocs du projet Extrusion---web-interface du travail de bachelor de Charles-Lewis Jaggi.

Personnes présentes:

 - HE-ARC
    - Mme. Magali Stéphanie Frölich
    - M. Lukas Bitter
 - Interlocuteurs pour les étudiants et responsable de la séance pour la Case à Chocs
    - M. Antoine Induni
 - Étudiants
    - M. Charles-Lewis Jaggi (Cube)

Résumé de la Séance: La séance avait pour but de vérifier l'adressage des leds du simulateur en comparaison avec lecube physique et de validé l'envoie des ordres au cube par le protocole ArtNet/DMX sur le réseau.

Madame Magali Frölich se connecte au réseau local où est connecté le cube pour lancer les scripts python. Le logiciel MadMapper est aussi utilisé avec l'animation du cube pour regarder le comportement en live et réseau.

On remarque tout de suite que certaines ledStrips ne s'allument pas.

On remarques aussi que lorsqu'on envoie un ordre au cube les leds s’éteignent au bout de environ 3 secondes alors que lorsque l'on fait pause avec MadMapper elles reste allumées. Pour faire fonctionner les scripts il faut lancer l'animation avec MadMapper et ensuite lancer un script pour que l'ordre soit effectué sur le cube
On observe qu'avec MadMapper c'est presque instantanée mais qu'avec les scripts il y a un peu de latence.

Sur la structure du cube, on a observé que les deux parties du cube sont inversées par rapport aux IP ce qui inverse aussi l'adressage. Sur la Partie ToitVitre on remarque aussi que le haut est en bas. 

Il y a aussi un autre bug sur la partie ToitVitre un croix du milieu de la partie basse se retrouve en haut du cube au lieu d'en bas cf. photo ci-dessous.
[[img/cube_inversion.jpg]]

Pour le tests de l'allumage des rangées de ledstrips verticales sur le coté CaseCheminée cela à fonctionné mais on observe que certaines rangées ne fonctionne plus cf. photo ci-dessous
[[img/cube_ok.jpg]]

Lorsqu'on effectue le même test sur la partie ToitVitre les ledstrips s'allument sans logique sur le cube (Peut être du à l'inversion des deux IP et du haut bas).

Pour la latence est les erreurs réseau des scripts Madame Magali Frölich a effectué des écoutes du réseau avec WireShark pour comparer le traffic entre les scripts et MadMapper. On a pu observer que MadMapper emploie les séquences du protocole ArtNet.

Il est proposé à monsieurs Jaggi de mettre en place un protocole des tests avec MadMapper. Comme par exemple allumer chaque ledSrips et regarder à quelle adresse elle correspond et de modifier le simulateur en fonction. 

Il est discuté de fournir un liscence MadMapper à Monsieur Jaggi pour pourvoir effectuer les tests et comprendre l'envoie des informations au cube sur le réseau.

Enfin il est remarqué que les leds sur les ledstrips sont dans l'ordre inverse dans le simulateur.

@lewisjaggi: ce lien n'est accessible que par vous