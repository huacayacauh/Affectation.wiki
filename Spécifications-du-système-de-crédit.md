## Qu'est ce que le système de crédits ?
Nous avons décidé de nous pencher sur une méthode alternative à la méthode basique d’affectations des options (algorithme de mariage stable) car plusieurs membres du groupe se sont retrouvés affectés à une matière qu’ils ne souhaitaient avoir dans les années antérieurs.
Le système de crédits a pour but de traiter deux cas de figures différents : 

1. Soit un étudiant veut absolument suivre une UE et les autres UE ne lui plaise pas plus que cela, il pourra faire le choix de mettre la majorité de ses crédits « 70% » sur l’UE de son choix. Il sera certes très avantagé sur son premier choix dû au grand nombre de crédits mais il sera défavorisé sur ses autres choix. 

1. Dans un second cas, l’étudiant est assez ouvert sur plusieurs UE qui lui sont proposées dans ce cas cet étudiant pourra répartir ses crédits de manière plus homogènes. Ainsi ses chances seront réparties de manière équitable sur les UE qu’il a choisi. 

Si nous avons un nombre « n » d’UE, l’étudiant se verra attribuer la somme de 
« 2*n » crédits.

Les crédits ne peuvent pas être répartie n’importe comment. 
-    Au plus 70% des crédits peuvent être placer sur une UE.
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
Étape 1 : Pour TOUS les étudiants Etu regarder le premier choix C1.

	Soit L, la liste correspondant à l'UE C1
	Regarder dans L la position P de Etu

	Si P < effectif restant de L
		Alors Etu est affecté à C1
		Supprimer Etu de toutes les listes d'UE*
		Réduire de 1 l'effectif de L

	Sinon rien faire, on passe à l'étudiant suivant.

Si on a affecté au moins 1 étudiant, recommencer l'étape 1**

Étape 2 : Pour TOUS les étudiants Etu regarder le deuxième choix C2.
Même chose que l'étape 1 sauf qu'on regarde le choix 2.
Si on fait une affectation on repasse à l'étape 1 pour les places potentiellement libérées.

Etc... pour le choix 3, 4, ... n
Tant qu'il nous reste des étudiants à affecter

* L'étudiant n'ayant plus à être affecté on le supprime pour faire "remonter" d'une position les élèves pas encore affecté

** Si au cours de la première étape au moins un étudiant a été affecté ça signifie que d'autres étudiants pas encore affecté ont pu "remonter" dans cette liste.
```