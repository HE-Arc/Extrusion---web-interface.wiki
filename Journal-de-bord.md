# Semaine 17 15.07.2019 - 21.07.2019
## Vendredi
Finalisation projet et dépôt dans le répertoire de l'école.

## Jeudi
Finalisation Manuel utilisateur, Manuel d'installation. Création pdf pour la documentation technique. Correction du rapport et ajouts annexes.

## Mercredi
Finalisation de la documentation. Création documentation technique. Ajouts de commentaires au code. Correction rapport.

## Mardi
Ajout des fonctionnalités de changement d'adresse ip et de port à l'API, Création du formulaire dans l'interface de gestion pour configuré les paramétrées réseau de l'API. Il a fallut repartir de la classe ArtNetGroup et créer plusieurs fonctions pour rendre cette opération possible. En effet, elle n'étai pas prévu à la base. Application des règles de sécurités. Comme la partie développement est terminé les routes ne sont désormais accessible qu'avec un token valide. Changement de la base de données pour mysql et postgresql. Impossible de faire fonctionner l'API avec mysql. Aucun problème par contre avec postgresql. Test de la procédure de déploiement. Test de l'api en local, tout fonctionne correctement.

## Lundi
Correction du rapport orthographe et français.Ajout à l'api la route /fps qui permet de gérer le fps de l'api .Ajout de la gestion du fps avec un slider dans l'interface d'administration.


## Vendredi
Implémentation de l'envoie des séquences dans l'application de démonstration. Aucun problème particulier rencontrer. Emploie de [Vue Primse Editor](https://vuejsexamples.com/a-dead-simple-code-editor-with-syntax-highlighting-and-line-numbers/) Pour avoir un éditeur de code. Ce package ne prends pas en compte le langage python. Utilisation de [ce scripte](http://www.multipetros.gr/posts/1486-python-syntax-add-on-for-prismjs-highlighter/) pour avoir un highlight de la syntaxe python. Rédaction du rapport

## Jeudi
Rédaction du rapport 

## Mercredi
Implémentation des autres faces dans l'application de démonstration. Cela n'a posé aucune problème grâce à la flexibilité de Vue.js. Une fois le premier algorithme pour envoyer les bon ordres à un face les autres créer, le modifier pour les autres faces n'est pas complexe. Rédaction du rapport

## Mardi
Rédaction du rapport

## Lundi
Rédaction du rapport

# Semaine 16 08.07.2019 - 14.07.2019
## Vendredi
Rédaction du rapport

## Mercredi
Rédaction du rapport

## Mardi
Début de la création de l'application de démonstration. Développement d'un composant vuejs pour gérer les faces du jeu de l'application de démonstration. Le composant nécessite beaucoup d'algorithmie pour faire fonctionner le canvas html avec le coordonnées du cube. On peut maintenant faire fonctionner une face avec les requêtes ajax correspondante. Rédaction du rapport

## Lundi 
Création de la page d'administration du cube. On peut maintenant allumer et éteindre le cube, changer son mode et allumer l'envoie de séquence. Mise à jour de la fonction stop du cube. La fonction cube ne marchait pas tout le temps car le cancel du timer ne marche que si le cube est en attente. Maintenant le cube n'entre pas dans l'état stop si la fonction cancel arrive lorsque le timer n'est pas en attente. Il faut relancer la fonction si le cube ne c'est pas éteint. Création d'un login pour accéder aux fonctions du superuser. Création du projet vuejs pour l'application de démonstration. Mise en place du router et de la page de base.

# Semaine 15 01.07.2019 - 07.07.2019
## Vendredi
Continuation du développement du simulateur. Résolution du problème de fps. Il faut baisser le fps de l'api pour arriver à quelque chose de potable. Il faut aligner unity au fps de l'api. L'api envoie 45 paquet x fois par seconde selon la configuration. Si on traite 45 paquet par update de l'affichage de unity, le fps baisse à 10 minimum. Il faut donc baisser l'api à maximum 5 paquets par secondes pour éviter le bourrage. Si le temps le permet il faur revoir l'implémentation du simulateur pour éviter ce problème en employant des shaders au lieu de la couleurs pour afficher une leds. Rédaction rapport

## Jeudi
Continuation du développement du simulateur. Modification de l’implémentation des leds. Certaines Ledstrips n'affichaient pas les leds dans le bon sens. Implémentation de la deuxième partie du cube avec le nouveau système de coordonnées. Certaines ledstrips n'étaient pas visible même allumées. Il a fallu les repositionner à la main car elle était afficher dans la structure.

## Mercredi
Mise à jour du simulateur.Mise à jour du système d'acquisition des paquet ArtNet dans le simulateur. Le système vérifie maintenant l'op code et la version du protocole .Mise à jour du nom des ledstrips dans unity. Les système de coordonnées du simulateur se base sur le nom des ledstrips, il a donc fallu renommé les ledstrip de unity en fonction du système xyz en ajoutant un boolean pour savoir si le sens dans unity suis celui du système xyz. Implémentation des scripts pour récupérer les données du système xyz. On reprends le fichier xyz.csv de l'api. Dans l'ancien système on ne prenait pas en compte beaucoup de paramètres comme le sens des leds ou le fait qu'un ledstrip peut être sur plusieurs univers. Il a aussi du trouver une technique pour accorder le sens des ledstrip. En effet, dans unity les ledstrip sont dans un sens arbitraire et ne corresponde pas au système xyz .Il a donc fallu refaire entièrement le système d'acquisition des données et de création des ledstrips. Le simulateur est maintenant identique au cube. Le système d'acquisition des données est trop lent par rapport à l'envoie permanent de données par l'api, trop de paquet à traiter s'accumule et le simulateur ne suit plus. Il faut essayer de trouver un moyen pour au moins atteindre 30 fps .Rédaction du rapport.

## Lundi
Amélioration de la gestion de la file. On peut maintenant bouger les séquences dans la queue et delete une séquence. Pour éviter de mélanger les deux mode d'envoie au cube, le cube est maintenant soit dans le mode direct, où seul des ordres en direct peuvent être envoyer, soit dans le mode séquence ou on peut manager les séquences. Les séquence on un système on/off. Si on on reviens au mode direct la séquence en cours est terminée et le séquence sont stoppées. Si on stop le cube la file est vidé et le cube revient en mode direct et l'envoi de séquence est stoppé. Création des routes et des parsers pour la gestion des séquences. Création des routes et des parsers pour le changement de mode. Création d'un queue manager pour centralisé les fonctionnalités de gestion de le queue. L'implémentation d'un mutex de gestion des séquence à été tenter mais n'as rien donné de concluant. Pour l'instant c'est un sleep dans le deamon qui empêche l'application de rester dans la boucle infinie du deamon. Correction orthographe du pv du 26.06.2019.


# Semaine 14, 24.06.2019 - 30.06.2019
## Vendredi
Création de l'ui pour gérer les tokens. On peut désactiver un token, en créer de nouveau et les supprimer depuis l'ui. Il faut encore faire des tests pour vérifier le fonctionnement. Il faut encore faire un login pour accéder à l'ui de gestion de la sécurité. Tout les requêtes sont asynchrones, l'ui peut donc être stocké sur une autre app que l'api elle même. L'utilisation des tokens poses problème si le token est employé en javascript et directement présent dans le code, on perd la notion de sécurité.

## Jeudi
Fin de l’implémentation de la sécurité. On peut maintenant révoquer un token. Les tokens sont stockés en mémoire pour plus de rapidité lors de la vérification de la révocation d'un token. Création des décorateurs pour les routes accessible en superuser et en master. Création d'un mode superuser. Certaine route d'administration des tokens doivent être seulement accessible par un super user. 

## Mercredi
Préparation de le séance avec les mandants. Séance et Rédaction du pv.

## Mardi
Début de l'implémentation de la sécurité. Création de la base de données et du model pour gérer les tokens. Création des routes pour la sécurité. On peut maintenant créer un token et l'effacer. Tests à la case à chocs. Tout fonctionne correctement. Début de test de performance. 

## Lundi
Implémentions du systèmes de séquence avec le langage python modifié (solution proposé par Monsieur Yoan Blanc). La solution a été facilement implémentée et incorporée à l'api en suivant l'exemple proposé. Implémentation du système de trace pour interrompre un thread solution trouvé [ici](https://www.geeksforgeeks.org/python-different-ways-to-kill-a-thread/). Le problème posé par l'utilisation du langage python est que le script fourni par l'utilisateur est exécuté avec la commande exec, il est donc impossible de fournir un variable de stop au thread. Le système de trace résout ce problème on peut maintenant arrêter un thread qui exécute le script python de séquence. Changement du tableau de coordonnées et du tableau d'objet des coordonnées xyz numpy.ndarray (comme proposé par Monsieur Yoan Blanc). Permet d'en le future de passée d'un système 3d à 1d si besoin. Création des parsers pour les routes de l'api et implémentation de la logique de retour des routes de l'api, Toutes les routes ont maintenant des paramètres bien définis[ici](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/api/resources.py). Implémentation des routes d'état de l'api et de stop un séquence en cours. On peut maintenant passer en mode user ou master (master peut envoyer des commandes en directe et des séquences, user des séquence). L'état state est mis à jour si le cube reçois une séquence et remis à free s'il aucune séquence n'est dans la queue. Implémentation du système de producteur consommateur pour les séquences [ici](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/api/package/sequence/sequence_manager.py). Utilisation d'une queue bloquante. L'envoie de séquence à l'api produit et l'envoie de la séquence au cube consomme. Utilisation d'un thread deamon au démarrage de l'api pour consommer les séquences. Modification des routes stop et reset pour prendre en compte le nouveau système. Utilisation du mutex de la queue pour vider la queue et éviter des problèmes de concurrence. Début de l'écriture du rapport.

# Semaine 14, 17.06.2019 - 23.06.2019
## Vendredi
Fin du remplissage du sens pour les adresses. Implémentation de l'accès au leds pour les 2 systèmes de coordonnées. Les deux systèmes emploient la même classe [led](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/api/package/cube/led.py). Il y beaucoup de condition dans le constructeur. Optimisation du constructeur de la class Led. Tests et correction de l'algorithme d'accès au leds. Le schéma d'accès à été corrigé grâce aux tests. Patch des fonctions d'accès aux ledstrips pour tenir compte de la présence du sens des leds. Modification des fonctions de l’interpréteur du langage de séquences pour tenir compte de la présence du sens dans l’adressage et l'accès aux leds. Tests de l'accès aux leds et du langage de séquence, tout fonctionne correctement il faut maintenant faire des tests sur le cube

## Jeudi
Fin de l'implémentation du système de coordonnées xyz, finalement on crée un classe dédier car plus facile pour gérer les leds. Changement de l'api flask, les routes ou il faut fournir des données sont passé en ressource du module flask_restful. Grace à ça on peut employer le système de parser des données de flask_resful qui est très pratique. Remplissage des tableaux du 2 ème système de coordonées [ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Syst%C3%A8me-de-coordonn%C3%A9es-2-(x,y,z)). Tous les fichiers de données de l'adressage sont passés en .csv car plus pratique pour mettre les données dans l'application. Update du script de lectures des fichiers pour employer les .csv et pour le système 1 et création du script pour le système 2. Il a fallu définir un sens d'affichage des leds pour les 2 systèmes, le wiki à été mis à jour pour expliquer le sens [ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/D%C3%A9pliage--et-Syst%C3%A8mes-de-coordonn%C3%A9es). Remplissage du sens pour les 2 systèmes.

## Mercredi
Remplissage des tableaux de coordonnées avec les information récoltées à la case a chocs. Premier système complètement connu [ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Syst%C3%A8me-de-coordonn%C3%A9es-1-(face,-square,-ledstrip,-led)). Test de l'adressage, il y avait un problème d'indice quand on avait un face de 12 squares. Le problème est résolut avec une condition sur la face traiter. Début de l'implémentation du 2 ème système de coordonnées xyz. Hésitation sur la création d'une classe dédié ou mettre les coordonnées directement dans la classe cube.


## Mardi
Création d'un deuxième launcher et interpréteur. En effet il est plus simple de stocker le code de la séquence que de se limité à le transformée en list de tuple, évite d'avoir des débordement de type. Patch des route start, stop et reset pour prendre en compte le changement de l’interpréteur. Chaque thread possède maintenant sa variable d’arrêt, si on reset les séquences ou si on stop l'artnet, la séquence en cours n'est plus rallumée si on redémarre l'envoie d'artnet. Test pour l'adressage à la case à chocs (normalement l'adressage est connu). Test api à la case. L'envoie en direct et l'envoie de séquence fonctionne sur le cube   

## Lundi
préparation et remplissage du [système de coordonnées 2](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Syst%C3%A8me-de-coordonn%C3%A9es-2-(x,y,z)). Préparation de séquence et des commandes pour les tests à la case à chocs.

# Semaine 13, 10.06.2019 - 16.06.2019
## Vendredi
Implémentation des fonctions dans le langage de séquence. Beaucoup de difficultés à implémenter le scope des variables. Création d'un dictionnaire {name: {var:data}} pour faire office de scope [nouvel interpréteur](https://github.com/HE-Arc/Extrusion---web-interface/tree/master/sequence). Intégration du nouveau système de séquence dans l'api et tests. Fonctionne avec Artnetominator.

## Jeudi
Implémentation du système de séquence. Utilisation de l’interpréteur pour lancer une séquence. Création d'un launcher pour la sorite de l’interpréteur, disponible [ici](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/api/package/sequence/sequence_launcher.py). Les séquence sont lancées dans des thread_séparer. Une file de launcher est prévu pour stocker les séquences. On peut maintenant lancer un séquence, fonctionner avec Artnetominator. Si on stop l'envoie de artnet au cube, on a pas le temps de remettre le cube à 0, il a donc fallu ajouter une fonction au cube qu'il le blackout. Maintenant lorsque l'on stop l'api le cube est blackout et la séquence en cours est arrêtée. Il faudra prévoir d'autre barrière de thread pour tout le système. Création des routes pour envoyer une séquence et pour reset la file de séquence.

## Mercredi
Finalisation de l'implémentation du premier système de coordonnées [ici](https://github.com/HE-Arc/Extrusion---web-interface/tree/master/api/package/cube). Création d'un script pour prendre les informations sur les coordonnées directement dans un fichier. [Le Script](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/api/package/import_data/transform_data.py) est fonctionnel mais mérite un bonne dose d'améliorations lorsque toute les coordonnées seront connues. Le système est testé avec Artnetominator et fonctionne. Création des routes pour atteindre toutes les parties du cube. 

## Mardi
Création d'un deuxième système de coordonnée. Le premier système est très compliqué lorsque l'on veut mettre de la logique (implémentation de jeu). Le deuxième système suis des coordonnées mathématiques [deuxième système](https://github.com/HE-Arc/Extrusion---web-interface/wiki/D%C3%A9pliage--et-Syst%C3%A8mes-de-coordonn%C3%A9es). Implémentation du jeu snake avec le deuxième système de coordonnées [snake système 2](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/documentation/snake_coord_2.py). Le snake a été bien plus simple a implémenté. Conception de l'application de démonstration [disponible ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Conception-Application-de-d%C3%A9monstration). Début de l'implémentation de l'api. Création des routes de gestion des faces. Installation des packages déjà crées (sequence, artnet, cube). Début de l'implémentation des classes du cube.

# Semaine 12, 03.06.2019 - 09.06.2019
## Vendredi
Mise au propres des informations sur l'adressage des leds à la case à chocs [résultats](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Protocole-de-test-leds). Création de l'exemple du serpent pour l'utilisation de l'envoie de commande en direct, code disponible [ici](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/documentation/snake.py). On remarque que le système de coordonnées choisi n'est pas des plus évident à utiliser pour créer des applications telle qu'un seprent. Mise à jour de la conception avec le nouveau langage de séquences et les exemples d'utilisations [conception](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Conception).

## Jeudi
Création du lexique, du parser et de l’interpréteur pour le langage de séquence, [implémentation](https://github.com/HE-Arc/Extrusion---web-interface/tree/master/sequence). L’interpréteur est fonctionnel, il peut nécessiter des améliorations comme permettre de faire des if ou l'utilisation de variable hors des boucles. Création des exemples d'utilisation du système de séquence. Test pour l'adressage des leds à la case à chocs, résultats [ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Protocole-de-test-leds). Incorporation et test du langage de séquence dans l'api flask de test. Le langage est parfaitement interprété dans l'api de test.    

## Mercredi
Création de la grammaire pour le langage de séquence. Des envoies de commandes et une boucle for semble suffisant pour réaliser un grand nombre d'animation (inspiration [ici](https://openclassrooms.com/fr/courses/2778161-programmez-vos-premiers-montages-avec-arduino/3285193-tableaux-et-jeux-de-lumiere-avec-plusieurs-led)).

## Mardi
Début de la conception du système de séquence. Conception du système de stockage des séquences et tests. L'idée est de stocker les séquences dans des tuples (fonction, arguements). Les tests montrent qu'il est possible de stocker les instruction dans les tuples. Début de la conception de la file de séquence. Les séquences sont un liste de tuples. Les séquences sont stockées dans un buffer (file) de séquence.

## Lundi
Fin de la conception du système de sécurité et des tests sur la mini api. Les tests sont concluant le système JW token est validé. Début de la conception du système de gestion des tokens. Pour le système de gestion, l'idée est de proposer un interface web. Modification de l'api pour incorporer le système de sécurité. Ajout des pages de gestions. Création d'un api flask de test et test de Jw token dans l'api. Le JW token est tres simple d'implémentation et fonctionnel.

# Semaine 11, 27.05.2019 - 02.06.2019
## Mercredi
Fin de la conception du mode multi-utilisateur. Séparation des fonctionnalités entre Master et user normal. Début de la conception de la sécurité. Recherche sur le JW token et test sur une petite api. Les tests sont concluant et le système ne ralentit que légèrement l'api test (2 ms). 

## Mardi
Rédaction du rapport des tests effectués le lundi soir. Le résultat des tests est disponible ici https://github.com/HE-Arc/Extrusion---web-interface/wiki/Protocole-de-test-R%C3%A9seau. Les tests sont très concluant et permette de faire un pas en avant dans le projet en sachant comment communiquer avec le cube. Début de la conception du mode multi-utilisateur.

## Lundi
Démarrage de la conception de l'Api. Début du découpage en page et séparation des fonctionnalités. Tests des tests pour être à 100% fonctionnel lors des tests live. Les test à 100% en locale. Test case à chocs résultats: 

# Semaine 11, 20.05.2019 - 26.05.2019
## Vendredi
Conception du système de stockage. Ecriture du diagramme de classe pour la sauvegarde des données et test.

## Jeudi
- Début conception système de coordonnées et stockage des données. Essaie de plusieurs système de stockage et de l'envoie de paquet en streaming en changeant les données à la volé. Ecriture de plusieurs fonction d'animation pour essayer le changement à la volée. Tout à l'aire de se passé correctement.

## Mercredi
- Rendre les tests 100% fonctionnels et création du protocole de test pour les leds. Création d'un animation pour allumer une seule partie de l'univers. Création de toute les commandes à lancer pour les tests. Création des documents à remplir lors des tests.
- Rédaction du planning 

## Mardi
- Tests est corrections des tests. Beaucoup de choses comprises avec l'écriture des premiers tests. Modification des tests pour fonctionner avec ArtNetominator et éviter les ArtSync conflit. Il ne faut pas de pause apres l'envoie du premier ArtSync sinon il y a un conflit.

## Lundi
- Ecriture des animations et des tests dynamiques. Pour synchroniser le envoies de paquet avec artsync, 2 classes ont été créés (ArtNetGroup et ArtSyncGroup). Ces deux classes permettent de faire toute les opérations d'envoie et de synchronisation sur tout les objet StupipArtNet et StupidArtSync instancier pour l'envoie.
- Vérification des tests avec ArtNetominator. A permis de corriger des bug sur la synchronisation des animations des tests 


-----------------------------------------------------------------------------
# Semaine 9, 22.04.2019 - 18.04.2019
- Implémentation des tests pour la partie réseau en suivant le protocole de test réseau. Beaucoup de difficultés pour envoyer en continu des paquets avec un artSync, Création de la classe SychronizerArtSync pour résoudre le problème.
- Implémentation d'un système de log pour les tests. Il manque encore des informations, il faut compléter les logs pour avoir une meilleure représentation de ce qu'il se passe.

# Semaine 8, 08.04.2019 - 14.04.2019
- Test sur le matériel de la case. Apres plusieurs essais, il est toujours impossible d'envoyer correctement des données aux leds. Au bout d'un moment le node n'était plus détecté sans raison particulière, les tests n'ont donc pas pu être continués.
- Rédaction protocole de test pour la partie réseau. C'est un marche à suivre pour tester le cube à la case chocs. Si elle est faite en entier elle peut prendre beaucoup de temps.
- Début implémentation des test. Création de la classe pour envoyer des ArtSync, les paquets ArtSync envoyées ont été comparé avec ceux de madmapper et sont identiques, donc la classe fonctionne,

# Semaine 7, 01.04.2019 - 07.04.2019
- Liste des tâches dans un ordre cohérent. Pour plus de clarté la liste des tâches à été mise dans l'ordre hypothétique de leurs réalisations.
- Mise au propre de la page dépliage et système de coordonnées. Mise au propre pour request of comments. Ajout d'une photo réelle du cube pour mieux comprendre le dépliage.
- Mise au propre de la documentation Réseau. Le schéma du réseau a été changer pour faire apparaître les différents échange avec leurs protocoles, cela permet une meilleurs compréhension des échanges réseau.
- Mise au propre de de la documentation de cube. Ajout d'un schéma de l'infrastructure pour une meilleure vue d'ensemble de l'installation. Ajout d'une photo du rack Artnet/DMX de la case à chocs pour se donner une idée de l'installation.
- Rédaction des spécifications détaillées. A fait un résumé des divers fonctionnalités que le projet doit fournir et d'avoir un vision d'ensemble des fonctionnalités.
- Premier tests avec le matériel de la case. 



# Semaine 6, 25.03.2019 - 31.03.2019
- Rédaction tableau des tâches. A permis de prioriser les tâches du projet et d'avoir une vue d'ensemble des tâches pour le projet et de ne plus avancer dans tout les sens.
- Mise au propre sur github du systèmes de coordonnées et du dépliage pour demander des commentaires sur le slack.
- Début de l'analyse pour l'application de démonstration. Les recherches se concentre sur une application web et les diverses fonctionnalités que pourrait implémenter l'application.


# Semaine 5, 18.03.2019 - 24.03.2019
- Corriger pv livetesting. Création d'une liste de bug et de leurs éventuelles idée de correction. Plus de clarté sur l'état de fonctionnement du cube et des scripts.
 
- Prise en main de MadMapper et regarder le mapping. Dans le mapping de MadMapper il y a une logique pour l'adressage des leds. Après un comparaison avec le fichier json fournit pour les scripts python on remarque qu'il y a des adresse qui ne corresponde pas. En corrigants les erreurs ça peut peut-être corriger l'erreur de chevauchement dans le simulateur.

- Trouver un système de coordonnées 

# Semaine 4, 11.03.2019 - 17.03.2019
- Rédaction pv du livetesting [lien](https://github.com/HE-Arc/Extrusion---web-interface/wiki/PV-s%C3%A9ance-06.03.2019-Livetesting-Case-%C3%A0-Chocs)
A permis de mettre en avant les nombreux bug sur le cube et lors de l'envoie de packet. Il faut mettre en place un protocole de test pour arrivé à un mappage correcte et pouvoir envoyer des ordres au cube par le réseau sans erreur ou latence.
- Analyse des scripts python pour comprendre comment les paquets sont envoyés. A permis de comprendre et de prendre en main les technologie DMX512 et ArtNet et de comprendre comment sont formés et envoyé les ordres au cube sur le réseau. Il faut regarder en détail ce que fait StupideArtNet, pas sur qu'il respecte entièrement les normes ArtNet surtout au niveau du séquençage des paquets. Il faudrait aussi essayer OLA ArtNet pour voir les différences.
- Analyse des captures WireShark prisent lors du livetesting. En comparant les deux capture réseau (Script(StupidArtNet)MadMapper), on a pu observer des différences entre les deux envoies et ce qu'il se passe physiquement. ça a permis de mieux comprendre le Protocole ArtNet et ses spécificités et de commencer à réfléchir au protocole de test.
- Début dépliage du cube. Mettre en en place plusieurs façon de déplier le cube pour se le représenter en 2D. Il est difficile de savoir comment représenter ce cube à plat car il est extrudé. Cette première partie de dépliage garde les face du cube dans un même block. Il n'est pas facile avec les blocks de trouver un bonne représentation. Il faut penser à utiliser un autre système que de garder le face en block. Avec les dépliage actuelle on peut voir déjà quelques systèmes de coordonnées intéressant. 


# Semaine 3, 04.03.2019 - 10.03.2019
- Correction cahier des charges: 
Ajouts des tâches: 
Définir des représentations du cube, Analyser plusieurs systèmes de coordonnées pour le cube.
Ces tâches permettrons de fournir un système de coordonnées le plus optimal pour le cube et un affichage du cube clair
- Début de la documentation du cube: A permis de mieux comprendre le système proposé par monsieur Bitter. Ce système est implémenté dans le simulateur. 
- Début de la documentation du cube
A permis de bien comprendre le système de coordonnées proposé par monsieur Bitter et de ce familiariser avec le cube.
 
- Analyse Script python. 
Le script exampleCube.py ne fonctionnait pas avec la deuxième partie du simulateur. En effet, il ne prenait pas en compte le fait que la deuxième partie du cube écoute sur le port 6555 pour simuler que le cube réel n'est pas mapper sur la même adresse ip. 
- Modification du script modification du script exampleCube.py pour le faire fonctionner avec la deuxième partie du simulateur. En effet, le cube fonctionne en local sur l'adresse 127.0.0.1, la deuxième partie du cube (ToitVitre) fonctionne sur le port 6455 (la première partie fonctionne (CaseCheminee) est sur le port 6454) exampleCube.py

- Analyse Simulateur
Les ledstrips sont implémenté "à la main dans unity". Les leds pour chaque ledstrip sont implémentées avec un script qui s’exécute au lancement du simulateur. La créations des leds et leur mappage suit le fichier json des coordonnées de monsieur Bitter.
Le simulateur est fortement couplé avec le système de coordonnées présent dans le fichier json, il repose uniquement dessus pour mapper les leds.  

- Avance sur le simulateur

Mappage des ledstrips coté CaseCheminee. Le mappage été fait en respectant le système de coordonnées proposé par monsieur Bitter. Il y une erreur dans le mappage des leds ce qui fait crasher le simulateur. Plusieurs leds possèdent la même adresse. L'erreur est documenté [[https://github.com/LukasCH09/cubeSimulator/issues/1]]

- Test implémentation simulateur.
A chaque implémentation d'une nouvelle rangé de ledstrip un test est effectué avec le script exampleCube.py pour s'assurer du bon mappage des leds. A permis de trouver l'erreur de chevauchement des leds dans la deuxième partie du cube.
Il faut implémenter un autre script pour tester plus que les rangés de ledstrips, une fois le simulateur corrigé.

- Création d'un script python pour trier les coordonnées pas universe et channel. Cela permet de plus facilement de voir si il existe une logique dans le mappage des leds
- Analyse des résultats du script de tri. Il y a parfois une suite logique dans la mappage des ledstrips vertical. Elles peuvent ce suivre de bas en haut sur 3 rangé. Pour les ledstrips horizontal elles sont parfois regroupées dans des zones mais il peut y avoir des troues. Elles ne suivent pas vraiment de logique dans les zones. En conclusion il n'y a pas de suite logique dans le mappage des leds.
   
--------


## Observations:

# Semaine 2, 25.02.2019 - 03.03.2019
- Rédaction cahier des charges
- Début élaboration planning
- Test Simulateur
- Correction procès-verbal
- Correction cahier des charges
--------


## Observations:


# Semaine 1, 18.02.2019 - 24.02.2019
- Lecture du projet 
- Discussion avec madame Magali Fröhlich assistante de recherche
- recherche sur DMX/artnet, OLA
- Réunion de début de projet
- Séance de début de projet avec le mandant 
- Début d'analyse des scripts python
--------


## Observations:
Beaucoup de chose ont été évoquées. Regarder pv 22.02.2019 