                                        Introduction

Dans le cadre notre apprentissage au cours de développement informatique avancé, il nous a été demandé de réaliser un projet au choix (application ou jeux) selon un canevas défini par nos enseignants respectant des consignes et des contraintes.
Commencé le 26 octobre 2016 avec deux membres Joël Yepgang,Nadia Mbarushimana sous l’encadrement de Arnaud Dewulf.
Nous avons opté pour la création d’un jeu très connu et apprécié par toutes les générations. Le jeu de dame se joue au maximum  avec 2 joueurs à l’aide d’un damier composé de 100 cases.

                                      I-	Etapes de réalisations 
Les étapes ci dessous  décrivent la procédure suivie tout le long de notre projet.
* 	Choix de groupe
* Pour diversifier notre travail de groupe , nous avons opté au début du projet de travailler d'une manière autonome.  
* 	Création d’un bureau de collaboration (github)
Dans le souci d’interagir et de mieux collaborer, nous avons opté de le faire sur  la plateforme Github en créant un lien qui comportait deux branches (Joël, Nadia) et une branche master accessible par tous.
     https://github.com/projetEphec1/projet-java
* Cahier de charge 
 A ce niveau, nous avons élaboré le contexte et la définition du problème, l’objectif à atteindre, le descriptif 
* 	Répartition des tâches
 Chaque membre s’est vu attribué une tâche précise et éventuellement à travers de multiples rencontres pour faire une mise en commun, nous avons apporté des modifications spécifiques sur chaque travail.
Ceci dans  le but d’avoir une visibilité plus claire du projet et ainsi maitriser notre état d’avancement.
Comme tâche réalisées nous avons établi le diagramme UML, le squelette de nos différentes classes,, des tests unitaires et procéder au développement du jeu.                                             
                           II-	Diagramme UML
 lien


                     Description du Diagramme UML

*Classe Partie  qui contient l'identifiant de chaque joueur et les différents joueurs ainsi que le plateau.
*Classe Joueur qui contient le nom, prénom de chaque joueur, la liste des pièces , la liste des pièces prise ,... 
* Classe Plateau sur lequel le jeux s'effectue et contient les cases de différentes couleurs.	
* Classe Case  qui nécessite les coordonnées,les dimensions, l'orientation géographique
* Classe Coordonnée associé à la classe Case qui  initialise la liste des coordonnées x, y 

* Classe Piece  abstraite  ayant des classes filles qui contient la couleur de la pièce, le propriétaire de la pièce ,et la position de la pièce dans la case .	
* Classe Pion  qui hérite de la classe Piece 
* Classe Dame qui hérite de la classe Piece 
* Interface Bouge qui est implémenté dans la classe Pièce .



                                    III-	Description fonctionnelle et Modèle view

                      1-	Interface de configuration

![](https://github.com/projetEphec1/projet-java/blob/joel/fig2.png)
 
* 	Noms des Joueurs : Indiquez le nom du Joueur 1 et du Joueur 2
* Mana de Départ : Faites glisser le curseur pour choisir la quantité de mana que vous aurez au commencement du jeu. (Défaut : 0)
* Mana Maximum : Faites glisser le curseur pour choisir la quantité de mana Maximum que vous pouvez avoir. (Défaut : 10)
* 	Points de vie : Choisissez le nombre de points de vie en début de partie. (Défaut : 50)
* 	Nombres de cartes Max dans le Deck : Choisissez le nombre de cartes dans votre Deck au début de la partie. (Défaut : 50)
* 	Nombre de cartes limites en main : Choisissez le nombre de cartes limite que vous pouvez avoir en main. (Défaut : 10)
* 	Places sur le plateau : Choisissez le nombre de places que le plateau peut contenir. (Défaut : 10)
* NB : Si rien n'est choisi, le jeu prendra les valeurs pas défaut.
* Cliquez sur le bouton Valider pour valider les choix et passer à la création de Deck

                      2-	Construction d’un Deck

![](https://github.com/projetEphec1/projet-java/blob/joel/fig3.png)
 
Mettre une carte dans le Deck :
•	Sélectionner une ligne dans le tableau de gauche, puis appuyez sur le bouton Mettre dans le Deck pour mettre la carte choisie dans le Deck.
Enlever une carte du Deck :
•	Sélectionner une ligne dans le tableau de droite, puis appuyez sur le bouton Enlever du Deck pour enlever la carte choisie du Deck.



Remplissage du Deck
•	La barre de remplissage vous indique la progression du remplissage du Deck.
•	Le Deck peut atteindre jusqu’à 100 cartes. Vous pouvez choisir le nombre via le menu de configuration.
Valider
•	Valider votre choix à l'aide du bouton Valider
•	Si vous n'avez pas rempli votre Deck au maximum


                                  3- Interface jeux
 
![](https://github.com/projetEphec1/projet-java/blob/joel/fig4.png)



Sélection (1) : 
•	Champ « Sélectionner le numéro de carte » utilisable pour choisir une créature alliée pour qu’elle frappe.
•	Champ « Sélectionner le numéro de la carte ciblée » utilisable pour choisir le numéro d’une cible de vos sorts, de vos créatures ou de vos pouvoirs héroïques. (Le numéro du héros adverse est -1)
Sélection (2) :
•	Bouton Radio « Frapper avec une carte » lorsque vous voulez attaquer une autre créature avec une de vos créatures sur le plateau.
•	Bouton Radio « Frapper sur le héros adverse avec une carte » lorsque vous voulez attaquer le héros adverse avec une de vos créatures sur le plateau.
•	Bouton Radio « Utiliser le pouvoir héroïque » lorsque vous voulez utiliser votre pouvoir héroïque. (N’oubliez pas de spécifier une cible au besoin)
•	Valider l’action voulue à l’aide du bouton Valider
Points de vie (3) :
•	Barre affichant les points de vie restants de chaque joueur, celui qui joue est à gauche et celui qui attend son tour est à droite.
•	Points de vie >= 30 (vert)
•	Points de vie >= 10 & < 30 (jaune)
•	Points de vie < 10 (rouge)
•	Aucunes interactions possibles avec cet endroit.
Pouvoirs Héroïques (4) :
•	Le pouvoir héroïque change aléatoirement chaque tour, il sera affiché dans une case mentionnant son nom, son cout et sa description.
•	Il est affiché en rouge si vous ne pouvez pas l’utiliser et en vert si vous le pouvez.
•	Aucunes interactions possibles avec cet endroit.
Passer le tour (5) :
•	La seule chose à faire quand vous voulez terminer votre tour, c’est cliquer ici.




Le tableau « Main » (6) :
•	Les cartes que vous avez dans votre main sont affichées dans ce tableau.
•	Pour jouer une carte de votre main, cliquez sur la ligne de la carte correspondante, et la carte sera immédiatement jouée.
•	Les cartes affichées en bleu sont jouables. Les autres sont trop chères pour vous !
•	La jauge au-dessus du tableau indique le remplissage de votre main, faites attention à ne pas arriver à une main trop remplie, car sinon, vous perdrez toutes les cartes que vous piocherez.
Le tableau « Deck » (7) :
•	Les cartes que vous avez dans votre Deck sont affichées dans ce tableau.
•	Les cartes ont différentes couleurs en fonction du type de celle-ci. 
•	Aucunes interactions possibles avec cet endroit.
Le tableau « Plateau allié » (8) :
•	Les cartes que vous avez sur votre plateau sont affichées dans ce tableau
•	Les créatures en rouges ne peuvent pas frapper, celles en vertes le peuvent. 
•	Vous pouvez cliquer sur une ligne d’une carte pour la mettre automatiquement dans le champ « sélectionner le numéro de carte » Voir (1).
Le tableau « Plateau ennemi » (9) :
•	Les cartes que l’autre joueur possède sur son plateau sont affichées dans ce tableau
•	Pas de couleurs spécifiques.
•	Vous pouvez cliquer sur une ligne d’une carte pour la mettre automatiquement dans le champ « sélectionner le numéro de carte cible » Voir (1).
La barre de Mana (10) :
•	Barre indiquant votre mana.
•	Aucunes interactions possibles avec cet endroit.


                                             IV-	Code java
* While - for
* 	Switch – if – else if – else
*       Threads (1)
*       SWT (GUI)
* 	Sockets (Peu de contenu)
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
