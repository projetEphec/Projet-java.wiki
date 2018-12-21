                                        Introduction

Dans le cadre notre apprentissage au cours de développement informatique avancé, il nous a été demandé de réaliser un projet au choix (application ou jeux) selon un canevas défini par nos enseignants respectant des consignes et des contraintes.
Commencé le 26 octobre 2018 avec deux membres Joël Yepgang,Nadia Mbarushimana sous l’encadrement de Arnaud Dewulf.
Nous avons opté pour la création d’un jeu très connu et apprécié par toutes les générations : Le jeux de Dame. 
Il se joue au maximum  avec 2 joueurs à l’aide d’un damier composé de 100 cases.


                                      I-	Etapes de réalisations 
Les étapes ci dessous  décrivent la procédure suivie tout le long de notre projet.
* Choix de groupe
* Pour diversifier notre travail de groupe , nous avons opté au début du projet de travailler d'une manière autonome.  
* Création d’un bureau de collaboration (github)

                        https://github.com/projetEphec/Projet-java/wiki

Dans le souci d’interagir et de mieux collaborer, nous avons opté de le faire sur  la plateforme Github en créant un lien qui comportait deux branches (Joël, Nadia) et une branche master accessible par tous.
     
* Cahier de charge 
 A ce niveau, nous avons élaboré le contexte et la définition du problème, l’objectif à atteindre, le descriptif 
* 	Répartition des tâches
 Chaque membre s’est vu attribué une tâche précise et éventuellement à travers de multiples rencontres pour faire une mise en commun, nous avons apporté des modifications spécifiques sur chaque travail.
Ceci dans  le but d’avoir une visibilité plus claire du projet et ainsi maîtriser notre état d’avancement.
Comme tâche réalisées nous avons établi le diagramme UML, le squelette de nos différentes classes,, des tests unitaires et procéder au développement du jeu. 
  
                                         
                              II-	Diagramme UML


                                    Description du Diagramme UML

  ![](https://github.com/projetEphec/Projet-java/blob/master/UML-final.jpg) 
* Classe Partie  qui contient l'identifiant de chaque joueur et les différents joueurs ainsi que le plateau.
* Classe Joueur qui contient le nom, prénom de chaque joueur, la liste des pièces , la liste des pièces prise ,... 
* Classe Plateau sur lequel le jeux s'effectue et contient les cases de différentes couleurs.	
* Classe Case  qui nécessite les coordonnées,les dimensions, l'orientation géographique
* Classe Coordonnée associé à la classe Case qui  initialise la liste des coordonnées x, y 
* Classe Piece  abstraite  ayant des classes filles qui contient la couleur de la pièce, le propriétaire de la pièce ,et la position de la pièce dans la case .	
* Classe Pion  qui hérite de la classe Piece 
* Classe Dame qui hérite de la classe Piece 
* Interface Bouge qui est implémenté dans la classe Pièce .



                                    III-	Description fonctionnelle et Modèle view

                                           1- Interface du jeux et Console
 
![](https://github.com/projetEphec/Projet-java/blob/master/imageDamier.PNG) 
![](https://github.com/projetEphec/Projet-java/blob/master/lancementServeur.PNG) 
![](https://github.com/projetEphec/Projet-java/blob/master/client1.PNG)
![](https://github.com/projetEphec/Projet-java/blob/master/client2.PNG)

Pour les différentes étapes de connexion sont les suivantes.
premièrement,il faut activer la connexion au serveur,ce qui permettra par la suite aux différents joueurs de s'y connecté.
le premier client une fois connecté se verra affecté une vue et idem pour le second joueur.
parallèlement, il est possible de voir ce qui passe au niveau des différentes consoles.

                                          2- Principe de fonctionnement

Pour jouer au jeu de dame, il vous faut :
initialiser le damier composé de 100 cases (10 sur 10)
2 x 20 pions de couleurs rouges et bleu
***
pour Commencer une partie de jeu de dame :
 Les 2 joueurs (A et B) sont créer et les  pions sont placés sur leurs 4 premiers rangs respectifs mais uniquement sur les cases foncées.
Le joueur ayant les pions de couleur bleu commence alors la partie.

Les possibilités de déplacements et d’attaques du jeu de dames :

Un pion se déplace uniquement vers l’avant, en diagonale et d’une rangée à l’autre. Si bien que les pions seront durant toute la partie du jeu sur les cases foncées.
Pour prendre un pion à son adversaire, le pion du joueur A doit passer par dessus le pion du joueur B seulement si celui-ci est diagonalement collé en sachant qu’il est obligatoire que la case derrière soit libre. Si c’est le cas, le joueur A enlève du damier le pion adverse.
***
Attention ! Une prise de pion est obligatoire !

***
Il est également possible de prendre plusieurs pions d’un seul coup. Pour cela, Il vous suffit à chaque fois d’avoir une case de libre derrière et d’être collé diagonalement à un pion adverse après chaque saut.
***
Comment obtenir une dame :
Pour obtenir une dame, le pion du joueur A doit arriver sur l’une des cases du dernier rang du joueur B. Quand cela arrive, on ajoute alors un pion enlevé au préalable du damier lors d’une précédente attaque pour le placer par dessus le pion.

Une dame peut se déplacer librement (en avant et en arrière), franchir plusieurs cases vides et changer de direction tant qu’elle trouve une case vide derrière le pion adverse.  Elle peut donc supprimer plusieurs pions adverses d’un seul coup.
***
Comment gagner une partie de dames :
Le joueur déclaré gagnant est celui qui a réussi à prendre tous les pions de son adversaire.
Il arrive que les 2 joueurs n’arrivent pas à prendre tous les pions adverses. La partie est alors considérée comme nulle, sans gagnant. Ne reste plus alors aux 2 joueurs de recommencer une partie !


                                             IV-	Code java
*       While - for
* 	Switch – if – else if – else
*       Threads 
*       SWT (GUI)
* 	Sockets 
* 	Getters & Setters
* 	Scanner
* 	MVC en général

                                        V-	Difficultés rencontrées

Modèle :
•	Boucles While tournant à l’infini. Lorsqu’un joueur pioche une carte, alors qu’il n’en a plus dans son Deck, la boucle cherche infiniment une carte sans s’arrêter.
•	Static – La plupart des objets créés ne fonctionnent qu’en étant Statiques.
•	Bug résolu - Les joueurs utilisaient le même Deck, lorsqu’un joueur posait une carte, l’autre joueur la posait automatiquement. Résolu en dédoublant les Deck, 2 fois plus d’objets créés. 
•	Bug résolu - Cast d’une méthode sur un mauvais type de carte, résolu en posant des conditions juste avant de Cast, pour être sûr qu’il n’y a pas d’exceptions.
•	Les autres bugs du modèle sont mineurs et la plupart ont été résolus.
Vue Console :
•	Mauvaises informations dans la console, juste à cause de System.out mal placé.
•	Aucunes difficultés en plus.
Vue GUI :
•	Problèmes d’update de la GUI. Résolu en exécutant ça manuellement, à chaque action utilisateur.



                                             VI-  CONCLUSION

	


Ce projet s’est révélé très enrichissant dans la mesure où il a consisté en une approche concrète du métier d’informaticien. En la prise d’initiative, le respect des délais et le travail en équipe a été un des points très remarquables ce qui sont des aspects essentiels de notre futur métier.
De plus, il nous a permis d’appliquer les connaissances apprises au cours de nos différents travaux pratiques en classe et du cours théoriques inginious.
Cependant malgré les difficultés rencontres nous restons sereins et prêt à apprendre d’avantage. 
