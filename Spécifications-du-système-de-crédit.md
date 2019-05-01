## Qu'est ce que le système de crédits ?
Nous avons décidé de nous pencher sur une méthode alternative à la méthode basique d’affectations des options (algorithme de mariage stable) car plusieurs membres du groupe se sont retrouvés affectés à une matière qu’ils ne souhaitaient avoir dans les années antérieurs.
Le système de crédits a pour but de traiter deux cas de figures différents : 

1. Soit un étudiant veut absolument suivre une UE et les autres UE ne lui plaise pas plus que cela, il pourra faire le choix de mettre la majorité de ses crédits « 70% » sur l’UE de son choix. Il sera certes très avantagé sur son premier choix dû au grand nombre de crédits mais il sera défavorisé sur ses autres choix. 

1. Dans un second cas, l’étudiant est assez ouvert sur plusieurs UE qui lui sont proposées dans ce cas cet étudiant pourra répartir ses crédits de manière plus homogènes. Ainsi ses chances seront réparties de manière équitable sur les UE qu’il a choisi. 

Si nous avons un nombre « n » d’UE, l’étudiant se verra attribuer la somme de 
« 2*n » crédits.

Les crédits ne peuvent pas être répartie n’importe comment. 
-    Au plus 70% des crédits peuvent être placés sur une UE.
-    50% des UE doivent avoir au minimum un crédit. 
-    La totalité des crédits doit être répartie sur l’ensemble des UE.

## Comment ça fonctionne ?

Comment l'application procède-t-elle pour affecter rapidement et justement les étudiants selon leurs choix et les limites imposées ?

On définit le terme d'option comme un ensemble d'UE dans lesquelles une seule doit être choisi et affecté à un étudiant.
Pour chaque option, chaque étudiant émet ses vœux sous la forme de crédit pour chaque UE. Au plus il y a de crédits pour une UE au plus il a de chance de se voir attribuer ladite UE.
Le premier choix correspond à l'UE dans laquelle il y a le plus de crédits etc...

En cas d'égalité entre plusieurs UE pour un étudiant, les choix seront ordonnés selon l'ordre des UE donné par l'enseignant (Par exemple on a autant de crédit sur l'UE 2 et 5, l'UE 2 dans l'ordre des choix sera devant l'UE 5).

Fonctionnement de l'algorithme d'affectation :

Pour chaque option on doit affecter une liste d'étudiant au mieux selon leur choix.

Soit n notre nombre d'UE, on va avoir n liste d'étudiants correspondant chacune à une option, initialement classé par ordre alphabétique.
On va trier chacune de ces listes par ordre de crédits décroissant que les étudiants ont choisi pour l'option correspondante.
Par exemple la liste 1 aura en première place l'étudiant ayant "mis" le plus de crédits pour l'UE 1.
Tous les étudiants dans cette liste qui se trouvent en dessous de la première place ont forcément mis soit autant, soit moins de crédits pour cette UE.
Même chose pour la liste 2 sauf qu'elle sera triée selon les crédits de l'option 2.
Le raisonnement reste le même pour les n options.

C'est à ce moment qu'on fait intervenir la touche d'aléatoire pour rendre les choses équitables.
Dans toutes ces listes on va mélanger entre eux tous les étudiants qui ont le même nombre de crédits.


Après ça on a tout ce qui faut pour lancer l'algorithme d'affectation.

```
Pour i de 1 jusqu'à n le nombre d'UE
	
	Pour tout les étudiants pas affecté on va regarder leur choix numéro i, Ci
	Soit L, la liste de l'UE correspondant à l'UE Ci
	Regarder dans L la position P de Etu

	Si P < effectif restant de L
		Alors Etu est affecté à Ci
		Supprimer Etu de toutes les listes d'UE*
		Réduire de 1 l'effectif de L

	Sinon rien faire, on passe à l'étudiant suivant.

	Si on a affecté au moins 1 étudiant, on modifie pas i. **
	Sinon on incrémente normalement i.

Fin de la boucle pour.

```

\* L'étudiant n'ayant plus à être affecté on le supprime pour faire "remonter" d'une position les élèves pas encore affecté

** Si au cours de l'affectation au moins un étudiant a été affecté ça signifie que d'autres étudiants pas encore affecté aient pu "remonter" dans les listes.

L'objectif de l'algorithme est d'affecter les premiers en priorité tant que c'est possible.
Lorsque sur les premier choix on arrive plus a affecter qui que ce soit, on va passer aux seconds choix etc...
Ainsi peut importe l'ordre dans lequel on regarde nos étudiants, pour n'importe quelle option on a seulement deux possibilités : 
- Il est assez haut dans la liste pour qu'on lui affecte l'option
- Il n'est pas assez haut mais le sera peut être sur une autre itération pour ce choix.

L'ordre importe peu on va donc simplement parcourir notre liste selon l'ordre donné dans le fichier d'entrée.

Dans le cas où l'on devrait faire une affectation de plusieurs options, il faut vérifier que l'étudiant ne peux pas être affecté 2 fois à la même UE sur plusieurs options.
Pour palier a ce cas de figure ce qu'on fait c'est qu'a chaque affectation pour une option:
On regarde si l'étudiant a déjà été affecté sur une autre option.
Si c'est le cas on regarde si l'étudiant a mis des crédit dans une UE ou il est déjà affecté et on va répartir tous les crédits de l'UE dans les autres crédits selon l'ordre de ses choix.