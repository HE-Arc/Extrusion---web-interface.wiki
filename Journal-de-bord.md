# 203 Extrusion web interface

# Semaine 20 22.07.2019 - 26.07.2019

## Vendredi

Finalisation projet et dépôt dans le répertoire de l'école.

## Jeudi

Finalisation Manuel utilisateur, Manuel d'installation. Création pdf pour la documentation technique. Correction du rapport et ajouts annexes.

## Mercredi

Finalisation documentation. Création documentation technique. Ajouts de commentaires au code. Correction rapport.

## Mardi

Ajout des fonctionnalités de changement d'adresse IP et de port à l'API, Création du formulaire dans l'interface de gestion pour configurer les paramétres réseau de l'API. Il a fallu repartir de la classe ArtNetGroup et créer plusieurs fonctions pour rendre cette opération possible. En effet, elle n'était pas prévue à la base. Application des règles de sécurités. Comme la partie développement est terminée, les routes ne sont désormais accessible qu'avec un token valide. Changement de la base de données pour mysql et postgresql. Impossible de faire fonctionner l'API avec mysql. Aucun problème par contre avec postgresql. Test de la procédure de déploiement. Test de l'API en local, tout fonctionne correctement.

## Lundi

Correction du rapport, orthographe et français. Ajouter à l'API la route /fps qui permet de gérer le fps de l'API. Ajout de la gestion du fps avec un slider dans l'interface d'administration.

# Semaine 19 15.07.2019 - 21.07.2019

## Vendredi

Implémentation de l'envoi des séquences dans l'application de démonstration. Aucun problème particulier rencontré. Emploi de [Vue Primse Editor](https://vuejsexamples.com/a-dead-simple-code-editor-with-syntax-highlighting-and-line-numbers/) pour avoir un éditeur de code. Ce package ne prends pas en compte le langage python. Utilisation de [ce scripte](http://www.multipetros.gr/posts/1486-python-syntax-add-on-for-prismjs-highlighter/) pour avoir un highlight de la syntaxe python. Rédaction du rapport.

## Jeudi

Rédaction du rapport. 

## Mercredi

Implémentation des autres faces dans l'application de démonstration. Cela n'a posé aucune problème grâce à la flexibilité de Vue.js. Une fois le premier algorithme pour envoyer les bons ordres à une face créé, le modifier pour les autres faces n'est pas complexe. Rédaction du rapport.

## Mardi

Rédaction du rapport.

## Lundi

Rédaction du rapport.

# Semaine 18 08.07.2019 - 14.07.2019

## Vendredi

Rédaction du rapport.

## Mercredi

Rédaction du rapport.

## Mardi

Début de la création de l'application de démonstration. Développement d'un composant vuejs pour gérer les faces du jeu de l'application de démonstration. Le composant nécessite beaucoup d'algorithmie pour faire fonctionner le canvas html avec les coordonnées du cube. On peut maintenant faire fonctionner une face avec les requêtes ajax correspondantes. Rédaction du rapport.

## Lundi 

Création de la page d'administration du cube. On peut maintenant allumer et éteindre le cube, changer son mode et allumer l'envoi de séquences. Mise à jour de la fonction stop du cube. La fonction cube ne marchait pas tout le temps car le cancel du timer ne marche que si le cube est en attente. Maintenant, le cube n'entre pas dans l'état stop si la fonction cancel arrive lorsque le timer n'est pas en attente. Il faut relancer la fonction si le cube ne s'est pas éteint. Création d'un login pour accéder aux fonctions du superuser. Création du projet vuejs pour l'application de démonstration. Mise en place du router et de la page de base.

# Semaine 17 01.07.2019 - 07.07.2019

## Vendredi

Continuation du développement du simulateur. Résolution du problème de fps. Il faut baisser le fps de l'API pour arriver à quelque chose de convenable. Il faut aligner unity au fps de l'api. L'api envoie 45 paquets x fois par seconde selon la configuration. Si on traite 45 paquets par update de l'affichage de unity, le fps baisse à 10 minimum. Il faut donc baisser l'API à 5 paquets maximum par seconde pour éviter le bourrage. Si le temps le permet, il faut revoir l'implémentation du simulateur pour éviter ce problème en employant des shaders au lieu de la couleur pour afficher une led. Rédaction du rapport.

## Jeudi

Continuation du développement du simulateur. Modification de l’implémentation des leds. Certaines Ledstrips n'affichaient pas les leds dans le bon sens. Implémentation de la deuxième partie du cube avec le nouveau système de coordonnées. Certaines ledstrips n'étaient pas visibles même allumées. Il a fallu les repositionner à la main car elles étaient dans la structure.

## Mercredi

Mise à jour du simulateur. Mise à jour du système d'acquisition des paquets ArtNet dans le simulateur. Le système vérifie maintenant l'op code et la version du protocole. Mise à jour du nom des ledstrips dans unity. Le système de coordonnées du simulateur se base sur le nom des ledstrips, il a donc fallu renommé les ledstrip de unity en fonction du système xyz en ajoutant un boolean pour savoir si le sens dans unity suit celui du système xyz. Implémentation des scripts pour récupérer les données du système xyz. On reprend le fichier xyz.csv de l'API. Dans l'ancien système, on ne prenait pas en compte de paramètres comme le sens des leds ou le fait qu'un ledstrip peut être sur plusieurs univers. Il a aussi fallu trouver une technique pour accorder le sens des ledstrips. En effet, dans unity les ledstrips sont dans un sens arbitraire et ne correspondent pas au système xyz .Il a donc fallu refaire entièrement le système d'acquisition des données et de création des ledstrips. Le simulateur est maintenant identique au cube. Le système d'acquisition des données est trop lent par rapport à l'envoi permanent de données par l'API, trop de paquets à traiter s'accumulent et le simulateur ne suit plus. Il faut essayer de trouver un moyen pour atteindre au moins 30 fps .Rédaction du rapport.

## Lundi

Amélioration de la gestion de la file. On peut maintenant bouger les séquences dans la queue et deleter une séquence. Pour éviter de mélanger les deux modes d'envoi au cube, le cube est maintenant soit en mode direct, où seuls des ordres en direct peuvent être envoyés, soit en mode séquence où on peut manager les séquences. Les séquence ont un système ON/OFF. Si on revient au mode direct, la séquence en cours est terminée et les séquences sont stoppées. Si on stoppe le cube, la file est vidée et le cube revient en mode direct et l'envoi de séquences est stoppé. Création des routes et des parsers pour la gestion des séquences. Création des routes et des parsers pour le changement de mode. Création d'une queue manager pour centraliser les fonctionnalités de gestion de la queue. L'implémentation d'un mutex de gestion des séquences a été tenté mais n'a rien donné de concluant. Pour l'instant, c'est un sleep dans le deamon qui empêche l'application de rester dans la boucle infinie du deamon. Correction orthographe du pv du 26.06.2019.


# Semaine 16, 24.06.2019 - 30.06.2019

## Vendredi

Création de l'ui pour gérer les tokens. On peut désactiver un token, en créer de nouveau et les supprimer depuis l'ui. Il faut encore faire des tests pour vérifier le fonctionnement. Il faut encore faire un login pour accéder à l'ui de gestion de la sécurité. Toutes les requêtes sont asynchrones, l'ui peut donc être stocké sur une autre app que l'API elle-même. L'utilisation des tokens pose un problème si le token est employé en javascript et directement présent dans le code, on perd la notion de sécurité.

## Jeudi

Fin de l’implémentation de la sécurité. On peut maintenant révoquer un token. Les tokens sont stockés en mémoire pour plus de rapidité lors de la vérification de la révocation d'un token. Création des décorateurs pour les routes accessibles en superuser et en master. Création d'un mode superuser. Certaines routes d'administration des tokens doivent être seulement accessibles par un super user. 

## Mercredi

Préparation de la séance avec les mandants. Séance et Rédaction du pv.

## Mardi

Début de l'implémentation de la sécurité. Création de la base de données et du modèle pour gérer les tokens. Création des routes pour la sécurité. On peut maintenant créer un token et l'effacer. Tests à la case à chocs. Tout fonctionne correctement. Début de tests de performance. 

## Lundi

Implémentation du système de séquence avec le langage python modifié (solution proposée par Monsieur Yoan Blanc). La solution a été facilement implémentée et incorporée à l'API en suivant l'exemple proposé. Implémentation du système de trace pour interrompre un thread. Solution trouvée [ici](https://www.geeksforgeeks.org/python-different-ways-to-kill-a-thread/). Le problème posé par l'utilisation du langage python est que le script fourni par l'utilisateur est exécuté avec la commande exec, il est donc impossible de fournir un variable de stop au thread. Le système de trace résout ce problème. On peut maintenant arrêter un thread qui exécute le script python de séquence. Changement du tableau de coordonnées et du tableau d'objet des coordonnées xyz numpy.ndarray (comme proposé par Monsieur Yoan Blanc). Permet dans le futur de passer d'un système 3d à 1d si besoin. Création des parsers pour les routes de l'API et implémentation de la logique de retour des routes de l'API. Toutes les routes ont maintenant des paramètres bien définis [ici](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/api/resources.py). Implémentation des routes d'état de l'API et de d’arrêt d'une séquence en cours. On peut maintenant passer en mode user ou master (master peut envoyer des commandes en direct et des séquences, user peut envoyer des séquences). L'état state est mis à jour si le cube reçoit une séquence et remis à free si aucune séquence n'est dans la queue. Implémentation du système de producteur-consommateur pour les séquences [ici](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/api/package/sequence/sequence_manager.py). Utilisation d'une queue bloquante. L'envoi de séquences à l'API produit et l'envoi de la séquence au cube consomme. Utilisation d'un thread deamon au démarrage de l'API pour consommer les séquences. Modification des routes stop et reset pour prendre en compte le nouveau système. Utilisation du mutex de la queue pour vider la queue et éviter des problèmes de concurrence. Début de l'écriture du rapport.

# Semaine 15, 17.06.2019 - 23.06.2019

## Vendredi

Fin du remplissage du sens pour les adresses. Implémentation de l'accès aux leds pour les 2 systèmes de coordonnées. Les deux systèmes emploient la même classe [led](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/api/package/cube/led.py). Il y a beaucoup de conditions dans le constructeur. Optimisation du constructeur de la class Led. Tests et correction de l'algorithme d'accès aux leds. Le schéma d'accès a été corrigé grâce aux tests. Patch des fonctions d'accès aux ledstrips pour tenir compte de la présence du sens des leds. Modification des fonctions de l’interpréteur du langage de séquences pour tenir compte de la présence du sens dans l’adressage et l'accès aux leds. Tests de l'accès aux leds et du langage de séquence, tout fonctionne correctement, il faut maintenant faire des tests sur le cube.

## Jeudi

Fin de l'implémentation du système de coordonnées xyz. Finalement on crée une classe dédiée car plus facile pour gérer les leds. Changement de l'API flask. Les routes pour lesquelles il faut fournir des données sont passées en ressource du module flask_restful. On peut maintenant employer le système de parser des données de flask_resful qui est très pratique. Remplissage des tableaux du 2ème système de coordonnées [ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Syst%C3%A8me-de-coordonn%C3%A9es-2-(x,y,z)). Tous les fichiers de données de l'adressage sont passés en .csv car plus pratiques pour mettre les données dans l'application. Update du script de lecture des fichiers pour employer les .csv et pour le système 1, puis création du script pour le système 2. Il a fallu définir un sens d'affichage des leds pour les 2 systèmes, le wiki à été mis à jour pour expliquer le sens [ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/D%C3%A9pliage--et-Syst%C3%A8mes-de-coordonn%C3%A9es). Remplissage du sens pour les 2 systèmes.

## Mercredi

Remplissage des tableaux de coordonnées avec les informations récoltées à la Case a Chocs. Premier système complètement connu [ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Syst%C3%A8me-de-coordonn%C3%A9es-1-(face,-square,-ledstrip,-led)). Tests de l'adressage, il y avait un problème d'indice quand une face comportait 12 squares. Le problème est résolu avec une condition sur la face traitée. Début de l'implémentation du 2ème système de coordonnées xyz. Hésitation entre la création d'une classe dédiée et la mise des coordonnées directement dans la classe cube.


## Mardi

Création d'un deuxième launcher et interpréteur. En effet, il est plus simple de stocker le code de la séquence que de se limiter à le transformer en list de tuple, évite d'avoir des débordements de type. Patch des routes start, stop et reset pour prendre en compte le changement de l’interpréteur. Chaque thread possède maintenant sa variable d’arrêt, si on reset les séquences ou si on stoppe l'artnet, la séquence en cours n'est plus reprise si on redémarre l'envoi d'artnet. Test pour l'adressage à la Case à Chocs (normalement l'adressage est connu). Tests API à la Case à Chocs. L'envoi en direct et l'envoi de séquences fonctionnent sur le cube.   

## Lundi

préparation et remplissage du [système de coordonnées 2](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Syst%C3%A8me-de-coordonn%C3%A9es-2-(x,y,z)). Préparation de séquences et des commandes pour les tests à la Case à Chocs.

# Semaine 14, 10.06.2019 - 16.06.2019

## Vendredi

Implémentation des fonctions dans le langage de séquence. Beaucoup de difficultés à implémenter le scope des variables. Création d'un dictionnaire {name: {var:data}} pour faire office de scope [nouvel interpréteur](https://github.com/HE-Arc/Extrusion---web-interface/tree/master/sequence). Intégration du nouveau système de séquence dans l'API et tests. Fonctionne avec Artnetominator.

## Jeudi

Implémentation du système de séquence. Utilisation de l’interpréteur pour lancer une séquence. Création d'un launcher pour la sorite de l’interpréteur, disponible [ici](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/api/package/sequence/sequence_launcher.py). Les séquences sont lancées dans des thread_séparer. Une file de launcher est prévue pour stocker les séquences. On peut maintenant lancer une séquence, fonctionne avec Artnetominator. Si on stoppe l'envoi de artnet au cube, on n'a pas le temps de remettre le cube à 0, il a donc fallu ajouter une fonction au cube pour qu'il le blackout. Maintenant, lorsqu'on stoppe l'API, le cube est blackout et la séquence en cours est arrêtée. Il faudra prévoir d'autres barrières de thread pour tout le système. Création des routes pour envoyer une séquence et pour reseter la file de séquence.

## Mercredi

Finalisation de l'implémentation du premier système de coordonnées [ici](https://github.com/HE-Arc/Extrusion---web-interface/tree/master/api/package/cube). Création d'un script pour prendre les informations sur les coordonnées directement dans un fichier. [Le Script](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/api/package/import_data/transform_data.py) est fonctionnel mais mérite un bonne dose d'améliorations lorsque toutes les coordonnées seront connues. Le système est testé avec Artnetominator et fonctionne. Création des routes pour atteindre toutes les parties du cube. 

## Mardi

Création d'un deuxième système de coordonnées. Le premier système est très compliqué lorsqu'on veut mettre de la logique (implémentation de jeu). Le deuxième système suit des coordonnées mathématiques [deuxième système](https://github.com/HE-Arc/Extrusion---web-interface/wiki/D%C3%A9pliage--et-Syst%C3%A8mes-de-coordonn%C3%A9es). Implémentation du jeu snake avec le deuxième système de coordonnées [snake système 2](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/documentation/snake_coord_2.py). Le snake a été bien plus simple à implémenter. Conception de l'application de démonstration [disponible ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Conception-Application-de-d%C3%A9monstration). Début de l'implémentation de l'API. Création des routes de gestion des faces. Installation des packages déjà créés (sequence, artnet, cube). Début de l'implémentation des classes du cube.

# Semaine 13, 03.06.2019 - 09.06.2019

## Vendredi

Mise au propre des informations sur l'adressage des leds à la Case à Chocs [résultats](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Protocole-de-test-leds). Création de l'exemple du serpent pour l'utilisation de l'envoi de commandes en direct, code disponible [ici](https://github.com/HE-Arc/Extrusion---web-interface/blob/master/documentation/snake.py). On remarque que le système de coordonnées choisi n'est pas des plus évidents à utiliser pour créer des applications telles qu'un seprent. Mise à jour de la conception avec le nouveau langage de séquences et les exemples d'utilisation [conception](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Conception).

## Jeudi

Création du lexique, du parser et de l’interpréteur pour le langage de séquence, [implémentation](https://github.com/HE-Arc/Extrusion---web-interface/tree/master/sequence). L’interpréteur est fonctionnel, il peut nécessiter des améliorations comme permettre de faire des conditions ou d'utiliser des variables hors des boucles. Création des exemples d'utilisation du système de séquence. Tests pour l'adressage des leds à la Case à Chocs, résultats [ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Protocole-de-test-leds). Incorporation et tests du langage de séquence dans l'API flask de test. Le langage est parfaitement interprété dans l'API de test.    

## Mercredi

Création de la grammaire pour le langage de séquence. Des envois de commandes et une boucle for semble suffisants pour réaliser un grand nombre d'animations (inspiration [ici](https://openclassrooms.com/fr/courses/2778161-programmez-vos-premiers-montages-avec-arduino/3285193-tableaux-et-jeux-de-lumiere-avec-plusieurs-led)).

## Mardi

Début de la conception du système de séquence. Conception du système de stockage des séquences et tests. L'idée est de stocker les séquences dans des tuples (fonction, arguments). Les tests montrent qu'il est possible de stocker les instructions dans les tuples. Début de la conception de la file de séquence. Les séquences sont une liste de tuples. Les séquences sont stockées dans un buffer (file) de séquences.

## Lundi

Fin de la conception du système de sécurité et des tests sur la mini API. Les tests sont concluants, le système JW token est validé. Début de la conception du système de gestion des tokens. Pour le système de gestion, l'idée est de proposer un interface web. Modification de l'API pour incorporer le système de sécurité. Ajout des pages de gestions. Création d'une API flask de test et tests de Jw token dans l'API. Le JW token est très simple à implémenter et fonctionnel.

# Semaine 12, 27.05.2019 - 02.06.2019

## Mercredi

Fin de la conception du mode multi-utilisateur. Séparation des fonctionnalités entre Master et user normal. Début de la conception de la sécurité. Recherche sur le JW token et tests sur une petite API. Les tests sont concluants et le système ne ralentit que légèrement l'API test (2 ms). 

## Mardi

Rédaction du rapport des tests effectués le lundi soir. Le résultat des tests est disponible [ici]https://github.com/HE-Arc/Extrusion---web-interface/wiki/Protocole-de-test-R%C3%A9seau. Les tests sont très concluants et permettent de faire un pas en avant dans le projet en sachant comment communiquer avec le cube. Début de la conception du mode multi-utilisateur.

## Lundi

Démarrage de la conception de l'API. Début du découpage en pages et séparation des fonctionnalités. Tests des tests pour être à 100% fonctionnel lors des tests live. Tests Case à Chocs résultats:[ici](https://github.com/HE-Arc/Extrusion---web-interface/wiki/Protocole-de-test-R%C3%A9seau) 

# Semaine 11, 20.05.2019 - 26.05.2019

## Vendredi

Conception du système de stockage. Ecriture du diagramme de classe pour la sauvegarde des données et tests.

## Jeudi

- Début conception système de coordonnées et stockage des données. Essai de plusieurs systèmes de stockage et de l'envoi de paquets en streaming en changeant les données à la volée. Ecriture de plusieurs fonctions d'animation pour essayer le changement à la volée. Tout à l'air de se passer correctement.

## Mercredi

- Rendre les tests 100% fonctionnels et création du protocole de tests pour les leds. Création d'une animation pour allumer une seule partie de l'univers. Création de toutes les commandes à lancer pour les tests. Création des documents à remplir lors des tests.
- Rédaction du planning. 

## Mardi

- Tests et corrections des tests. Beaucoup de choses comprises avec l'écriture des premiers tests. Modification des tests pour fonctionner avec ArtNetominator et éviter les ArtSync conflits. Il ne faut pas de pause après l'envoi du premier ArtSync sinon il y a un conflit.

## Lundi

- Ecriture des animations et des tests dynamiques. Pour synchroniser le envois de paquets avec artsync, 2 classes ont été créées (ArtNetGroup et ArtSyncGroup). Ces deux classes permettent de faire toutes les opérations d'envoi et de synchronisation sur tout les objets StupipArtNet et StupidArtSync instanciés pour l'envoi.
- Vérification des tests avec ArtNetominator. A permis de corriger des bugs sur la synchronisation des animations des tests. 


-----------------------------------------------------------------------------

# Semaine 9, 22.04.2019 - 18.04.2019

- Implémentation des tests pour la partie réseau en suivant le protocole de tests réseau. Beaucoup de difficultés pour envoyer en continu des paquets avec un artSync. Création de la classe SychronizerArtSync pour résoudre le problème.
- Implémentation d'un système de logs pour les tests. Il manque encore des informations, il faut compléter les logs pour avoir une meilleure représentation de ce qui se passe.

# Semaine 8, 08.04.2019 - 14.04.2019

- Tests sur le matériel de la Case à Chocs. Après plusieurs essais, il est toujours impossible d'envoyer correctement des données aux leds. Au bout d'un moment, le node n'est plus détecté sans raison particulière, les tests n'ont donc pas pu être continués.
- Rédaction protocole de tests pour la partie réseau. C'est une marche à suivre pour tester le cube à la Case Chocs. Si elle est faite en entier, elle peut prendre beaucoup de temps.
- Début implémentation des tests. Création de la classe pour envoyer des ArtSync, les paquets ArtSync envoyés ont été comparés avec ceux de madmapper et sont identiques, donc la classe fonctionne.

# Semaine 7, 01.04.2019 - 07.04.2019

- Liste des tâches dans un ordre cohérent. Pour plus de clarté, la liste des tâches a été mise dans l'ordre hypothétique de leurs réalisation.
- Mise au propre de la page dépliage et système de coordonnées. Mise au propre pour request of comments. Ajout d'une photo réelle du cube pour mieux comprendre le dépliage.
- Mise au propre de la documentation Réseau. Le schéma du réseau a été changé pour faire apparaître les différents échanges avec leurs protocoles, cela permet une meilleure compréhension des échanges Réseau.
- Mise au propre de la documentation de cube. Ajout d'un schéma de l'infrastructure pour une meilleure vue d'ensemble de l'installation. Ajout d'une photo du rack Artnet/DMX de la Case à Chocs pour se donner une idée de l'installation.
- Rédaction des spécifications détaillées. Faire un résumé des diverses fonctionnalités que le projet doit fournir et d'avoir un vision d'ensemble des fonctionnalités.
- Premier tests avec le matériel de la Case à Chocs. 



# Semaine 6, 25.03.2019 - 31.03.2019

- Rédaction tableau des tâches. A permis de prioriser les tâches du projet et d'avoir une vue d'ensemble des tâches pour le projet et de ne plus avancer dans tous les sens.
- Mise au propre sur github du système de coordonnées et du dépliage pour demander des commentaires sur le slack.
- Début de l'analyse pour l'application de démonstration. Les recherches se concentrent sur une application web et les diverses fonctionnalités que pourraient implémenter l'application.


# Semaine 5, 18.03.2019 - 24.03.2019

- Corriger pv livetesting. Création d'une liste de bugs et des éventuelles idées de correction. Plus de clarté sur l'état de fonctionnement du cube et des scripts.
- Prise en main de MadMapper et observer le mapping. Dans le mapping de MadMapper, il y a une logique pour l'adressage des leds. Après une comparaison avec le fichier json fourni pour les scripts python, on remarque qu'il y a des adresses qui ne correspondent pas. En corrigeant les erreurs, ça peut peut-être corriger l'erreur de chevauchement dans le simulateur.
- Trouver un système de coordonnées 

# Semaine 4, 11.03.2019 - 17.03.2019

- Rédaction pv du livetesting [lien](https://github.com/HE-Arc/Extrusion---web-interface/wiki/PV-s%C3%A9ance-06.03.2019-Livetesting-Case-%C3%A0-Chocs)
A permis de mettre en avant les nombreux bugs sur le cube et lors de l'envoi de paquets. Il faut mettre en place un protocole de tests pour arriver à un mappage correct et pouvoir envoyer des ordres au cube par le réseau sans erreur ou latence.
- Analyse des scripts python pour comprendre comment les paquets sont envoyés. A permis de comprendre et de prendre en main les technologie DMX512 et ArtNet et de comprendre comment sont formés et envoyés les ordres au cube sur le réseau. Il faut regarder en détails ce que fait StupideArtNet, pas sûr qu'il respecte entièrement les normes ArtNet, surtout au niveau du séquençage des paquets. Il faudrait aussi essayer OLA ArtNet pour voir les différences.
- Analyse des captures WireShark prisent lors du livetesting. En comparant les deux captures réseau (Script(StupidArtNet)MadMapper), on a pu observer des différences entre les deux envois et ce qui se passe physiquement. Çà a permis de mieux comprendre le Protocole ArtNet et ses spécificités et de commencer à réfléchir au protocole de tests.
- Début dépliage du cube. Mettre en place plusieurs façons de déplier le cube pour se le représenter en 2D. Il est difficile de savoir comment représenter ce cube à plat, car il est extrudé. Cette première partie de dépliage garde les faces du cube dans un même block. Il n'est pas facile avec les blocks de trouver une bonne représentation. Il faut penser à utiliser un autre système que de garder la face en blocks. Avec le dépliage actuel, on peut déjà voir quelques systèmes de coordonnées intéressants. 


# Semaine 3, 04.03.2019 - 10.03.2019

- Correction cahier des charges: 
Ajouts des tâches: 
Définir des représentations du cube, Analyser plusieurs systèmes de coordonnées pour le cube.
Ces tâches permettront de fournir un système de coordonnées le plus optimal pour le cube et un affichage du cube clair
- Début de la documentation du cube: A permis de mieux comprendre le système proposé par monsieur Bitter. Ce système est implémenté dans le simulateur. 
- Début de la documentation du cube
A permis de bien comprendre le système de coordonnées proposé par monsieur Bitter et de se familiariser avec le cube.
- Analyse Script python. 
Le script exampleCube.py ne fonctionnait pas avec la deuxième partie du simulateur. En effet, il ne prenait pas en compte le fait que la deuxième partie du cube écoute sur le port 6455 pour simuler que le cube réel n'est pas mappé sur la même adresse ip. 
- Modification du script. 
Modification du script exampleCube.py pour le faire fonctionner avec la deuxième partie du simulateur. En effet, le cube fonctionne en local sur l'adresse 127.0.0.1, la deuxième partie du cube (ToitVitre) fonctionne sur le port 6455 (la première partie (CaseCheminee) fonctionne sur le port 6454) exampleCube.py.
- Analyse Simulateur
Les ledstrips sont implémentés "à la main dans unity". Les leds pour chaque ledstrip sont implémentées avec un script qui s’exécute au lancement du simulateur. La création des leds et leur mappage suit le fichier json des coordonnées de monsieur Bitter.
Le simulateur est fortement couplé avec le système de coordonnées présent dans le fichier json, il repose uniquement dessus pour mapper les leds.  
- Avance sur le simulateur

Mappage des ledstrips coté CaseCheminee. Le mappage a été fait en respectant le système de coordonnées proposé par monsieur Bitter. Il y une erreur dans le mappage des leds, ce qui fait crasher le simulateur. Plusieurs leds possèdent la même adresse. L'erreur est documentée [[https://github.com/LukasCH09/cubeSimulator/issues/1]]

- Test implémentation simulateur.
A chaque implémentation d'une nouvelle rangée de ledstrips, un test est effectué avec le script exampleCube.py pour s'assurer du bon mappage des leds. A permis de trouver l'erreur de chevauchement des leds dans la deuxième partie du cube.
Il faut implémenter un autre script pour tester plus que les rangées de ledstrips, une fois le simulateur corrigé.
- Création d'un script python pour trier les coordonnées pas universe et channel. Cela permet de plus facilement voir s'il existe une logique dans le mappage des leds.
- Analyse des résultats du script de tri. Il y a parfois une suite logique dans la mappage des ledstrips verticaux. Elles peuvent se suivre de bas en haut sur 3 rangées. Les ledstrips horizontaux sont parfois regroupées dans des zones, mais il peut y avoir des trous. Elles ne suivent pas vraiment de logique dans les zones. En conclusion, il n'y a pas de suite logique dans le mappage des leds.
   
--------

## Observations:

# Semaine 2, 25.02.2019 - 03.03.2019

- Rédaction cahier des charges.
- Début élaboration planning.
- Tests Simulateur
- Correction procès-verbal.
- Correction cahier des charges.

--------

## Observations:

# Semaine 1, 18.02.2019 - 24.02.2019
- Lecture du projet. 
- Discussion avec madame Magali Fröhlich assistante de recherche.
- recherche sur DMX/artnet, OLA.
- Réunion de début de projet.
- Séance de début de projet avec le mandant. 
- Début d'analyse des scripts python.

--------

## Observations:

Beaucoup de choses ont été évoquées. Voir pv 22.02.2019 