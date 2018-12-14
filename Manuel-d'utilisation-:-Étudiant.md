##  Utilisation par un étudiant
![](http://sebastien.lamblin.etu.perso.luminy.univ-amu.fr/site/image/Utilisation_etudiant.png)

En tant qu'étudiant, vous aurez accès au formulaire de choix des options dès que celui-ci est disponible.

## Distribution des points

Vous avez la possibilité de distribuer vos points parmi les options disponible selon quelques règles :

	- Plus une option possède de points, plus vous aurez de chance d'y être affecté.
 	- Vous ne pouvez pas placer plus de 70% de vos points sur une seule option.
 	- Vous devez distribuer tous vos points avant de valider la distribution
 	- Au moins la moitié des matières doivent recevoir au moins un point

Une fois la distribution terminée, appuyez sur "Envoyer" pour valider votre distribution. Il ne vous reste plus qu'à attendre de recevoir les résultats !

![](http://sebastien.lamblin.etu.perso.luminy.univ-amu.fr/site/image/formulaire.png)

## Comment ça fonctionne ?

Comment l'application procède-t-elle pour affecter rapidement et justement les étudiants selon leurs choix et les limites imposées ?

On définit le terme d'option comme un ensemble d'UE dans lesquelles une seule doit être choisi et affecté à un étudiant.
Pour chaque option, chaque étudiant émet ses vœux sous la forme de crédit pour chaque UE. Au plus il y a de crédits pour une UE au plus il a de chance de se voir attribuer ladite UE.
Le premier choix correspond à l'UE dans laquelle il y a le plus de crédits etc...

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

Première étape : Pour TOUS les étudiants on va regarder leur premier choix.
    On repère la position de l'étudiant dans la liste correspondant a son premier choix
    Si la position de l'étudiant < effectif restant pour cette UE  
        Alors, on va affecter cette UE à l'étudiant.
        On va ensuite enlever l'étudiant de TOUTES les listes correspondant aux UE (L'étudiant n'ayant plus à être affecté on le supprime pour faire "remonter" d'une position les élèves pas encore affecté).
        On décrémente de 1 l'effectif restant pour l'UE.
     Sinon on ne fait rien pour le moment, on va juste regarder l'étudiant suivant.

Si au cours de la première étape au moins un étudiant a été affecté ça signifie que d'autres étudiants pas encore affecté ont pu "remonter" dans cette liste.
On va donc recommencer la première étape tant qu'on arrive à affecter au moins un étudiant.
