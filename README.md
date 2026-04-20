Document de présentation : "L'Épreuve du Moussaillon"



Pitch

Vous êtes un moussaillon. Le Roi des Pirates vous convoque :

"Prouve ta valeur en amassant 100 pièces d'or... ou péris en mer !"

Objectif : Atteindre 100 pièces d'or avant de mourir.



Mécaniques de jeu

Le plateau

12 cases disposées en boucle circulaire

Types de cases : Combat, Trésor, Soin, Dialogue, Neutre

Déplacement

Clic sur "LANCER LE DÉ" → résultat aléatoire 1-6

Déplacement automatique du nombre de cases indiqué

La case d'arrivée déclenche son action

Ressources de déplacements :

Départ : 100

Or :

Départ : 0

Objectif : 100



Les cases

Case Combat : -20 ressources

Case Trésor : +30 Or (une seule fois)

Case Soin : +20 ressources

Case Dialogue : Affiche le message du Roi des pirates, update si on re-visite la case

Case Neutre : Aucun effet



Conditions de fin

VICTOIRE : Or ≥ 100

DÉFAITE : Ressources de déplacement ≤ 0

UPDATE DU README :



J'ai ajouté une case violette au loop hero qui mène a un mini jeu de cache cache simple.

Une Ia qui patrouille de point en point dans la scene aléatoirement,animation d'idle de walk et de run avec blend space.

Ia faites avec AI perception. 

Le mini jeu consiste à atteindre le trésor (cube jaune) et évité d'être touché par l'IA. Si trésor atteint +20 or si contacte avce l'ennemi -10 PV (ressource pour avancé sur le plateau).

J'ai également fait une game instance qui save les pv, or, case actuelle avant le lancement du mini jeu, ainsi qu'un code pour récupérer ces données là au begin play du plateau de jeu pour reprendre la progression. idem pour la revisite de case. 

Parfois, revenir au plateau ne lance pas les widget pour une raison que je n'ai pas encore réussi à trouver.

