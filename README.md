Le projet est un jeu de plateau en boucle où le joueur avance sur des cases en lançant un dé, déclenche des événements, et participe à des mini-jeux pour collecter de l'or. L'objectif final est d'atteindre 100 pièces d'or pour faire fortune.



Architecture des niveaux

Le projet est composé de 3 niveaux (scènes) :



Niveau principal "Plateau" - Le jeu de plateau principal

Mini-jeu "Cache-Cache" - Infiltration avec IA ennemie

Mini-jeu "Dé à Coudre" - Saut et esquive





Le niveau Plateau

Structure des cases

Toutes les cases du plateau sont des variations d'un modèle de base appelé BP\_Case. Chaque case possède un tag qui définit son type et sa couleur :



Dialogue (bleu) : Affiche des dialogues avec des personnages

Combat (rouge) : Enlève des ressources au joueur

Soin (vert) : Redonne des ressources au joueur

Trésor (jaune) : Donne de l'or

Mini-jeu Cache-Cache (rose) : Lance le premier mini-jeu

Mini-jeu Dé à Coudre (violet) : Lance le second mini-jeu



Mécanique de déplacement

Le joueur lance un dé virtuel qui génère un nombre aléatoire entre 1 et 6. Ce nombre détermine de combien de cases le joueur avance. Chaque lancer de dé consomme des PV (aussi appelés ressources).



Mini-jeu 1 : Cache-Cache

Objectif

Aller d'un point A (départ) à un point B (trésor) sans se faire attraper par l'intelligence artificielle ennemie.

Fonctionnement de l'IA

L'IA patrouille de manière autonome entre des points de patrouille placés dans la scène. Elle choisit ces points de manière aléatoire.

Lorsque l'IA détecte le joueur grâce au système de perception (AI Perception), elle le poursuit. Si le joueur entre dans la zone d'attaque de l'IA (une zone de collision en forme de boîte), elle l'attaque.

Le système de perte de vue est déjà implémenté : si l'IA perd le joueur de vue, elle arrête de le poursuivre et reprend sa patrouille.

Victoire et défaite



Victoire : Atteindre le point B (trésor) → retour au plateau + gain d'or

Défaite : Se faire toucher par l'IA → retour au plateau + perte de ressources/PV





Mini-jeu 2 : Dé à Coudre

Principe

Une plateforme est positionnée en hauteur. En bas se trouve une piscine représentée par un carré divisé en 25 cubes (grille 5×5).

Mécanique de jeu



Le joueur saute de la plateforme vers la piscine

Là où il atterrit, un cube apparaît visuellement

Le joueur est immédiatement téléporté de retour sur la plateforme

Il doit sauter à nouveau en évitant les cubes déjà apparus



Système de cubes

Les 25 cubes sont déjà présents dans la scène mais sont invisibles et sans collision au départ.

Lorsque le joueur touche un cube :



Si le cube n'a jamais été touché : il devient visible, la collision s'active, et l'information "cube déjà touché" est sauvegardée → le joueur est téléporté sur la plateforme

Si le cube a déjà été touché : c'est la défaite immédiate



Victoire et défaite



Victoire : Faire apparaître tous les 25 cubes → gain d'or

Défaite : Toucher un cube déjà visible → perte de ressources





Système de sauvegarde entre niveaux

Le problème

Lorsque le joueur passe du plateau à un mini-jeu puis revient, il ne doit pas perdre sa progression : position sur le plateau, ressources restantes, or accumulé.

La solution : données persistantes (Game Instance)

Le projet utilise un conteneur de données persistantes (la Game Instance) qui conserve les informations importantes même lors des changements de niveau.

Variables sauvegardées



PV (ressources actuelles du joueur)

Or (pièces d'or collectées)

Case Index (numéro de la case où se trouve le joueur)



Processus de sauvegarde

Avant de lancer un mini-jeu :



La fonction "Sauvegarder État" est appelée

Elle copie les valeurs actuelles (PV, Or, Case Index) dans les données persistantes

Elle active un indicateur (booléen) qui signale qu'une sauvegarde existe

Le mini-jeu est lancé



Au retour sur le plateau (au démarrage) :



Le système vérifie si l'indicateur de sauvegarde est activé

Si OUI : Les variables du joueur sont remplacées par celles des données persistantes + le joueur est téléporté sur la case dont l'index correspond

Si NON : Comportement normal de début de partie



Ce système permet de :



Reprendre exactement où on s'était arrêté

Conserver les gains ou pertes des mini-jeux

Garder la continuité de l'expérience de jeu





Résumé du flux de jeu



Le joueur lance le dé et avance (dépense des ressources)

La case d'arrivée déclenche un effet (dialogue, combat, soin, trésor, ou mini-jeu)

Si c'est un mini-jeu : sauvegarde → changement de niveau → victoire ou défaite → restauration au retour

Le joueur continue jusqu'à atteindre 100 or (victoire) ou tomber à 0 ressources (défaite)

