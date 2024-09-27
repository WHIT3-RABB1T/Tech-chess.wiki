# 2024-09-23
_présent : Nathan Gorga, Pascal Gorga_

## Taille des bases des pièces
### Le problème
L'objectif premier de ce plateau, est que les pièces se déplacent "toutes seules" avec aise sur l'échiquier. Le problème qui surgit assez rapidement lorsqu'on y réfléchi, est qu'à l'inverse d'un jeu d'échec classique, les pièces ne pourront pas "survoler" les autres pour atterrir gentiment sur la case désirée (Exemple : le mouvement du cavalier). Les pièces ayant comme mouvement celui de saut OU de mouvement en diagonal, devront se faufiler parmi les autres pièces pour atteindre la destination voulue

Voilà donc l'énoncé auquel nous devons trouver une solution:
> Afin que les pièces puissent glisser sans obstruction sur le plateau, quelle devrait être la taille de ces bases pour éviter les collisions? Il est également souhaité que les tailles soit relativement cohérentes à l'importance de la pièce. (un pion ne devrait pas être plus gros qu'une tour, ou encore de même taille)

### La réflexion
Pour s'attaquer à ce problème, nous devons déjà comprendre et anticiper tous les mouvements qui vont se produire sur l'échiquier. Ces mouvements impliqueront ensuite la taille nécessaire des pièces.

Considérons la tour par exemple. La tour ne se déplace qu'en ligne droite. Elle n'aura donc pas besoin de se faufiler entre d'autres pièces pour ces déplacements normaux (je dis bien normaux, vous allez comprendre...). Nous pouvons donc conclure que le diamètre maximal d'une tour peut-être égal à la largeur d'une case. Ceci ne gênera en rien le déplacement de la tour.

![Mouvement Tour](https://github.com/user-attachments/assets/fb94b4c7-819b-435b-88bf-1e1be379a56c)

Nous voilà donc au moins avec une borne maximale pour le diamètre d'une pièce. Seulement, si on venait à utiliser cette taille pour la tour, cela viendrais strictement limiter la taille des autres pièces.

 Si par exemple, un fou souhaiterait se déplacer entre 2 tour côte-à-côte, nous pouvons assez facilement calculer la taille maximale de ce dernier afin qu'il passe sans problème.

![MOUVEMENT FOU ENTRE TOURS](https://github.com/user-attachments/assets/d724fb4d-e124-4dc4-ba40-c2b824b7833e)

> * Si nous considérons la taille d'une case étant égale à 1, sa diagonal vaut √2
> * Le diamètre d'une tour dans cette exemple est de 1, donc la diagonal qui reste non occupé par la pièces vaut (√2-1)/2
> * Nous multiplions ce résultat par 2, car c'est le même en face de l'autre tour : √2-1
> * Ce qui nous donne un espace de libre de √2-1 (≈0.41) permettant au fou de se déplacer entre les 2 tours

![espace entre 2 tours](https://github.com/user-attachments/assets/6df79f20-702d-4c21-bf8e-98bb6a575a7e)

Donc, si la tour venait à faire un diamètre de 1, toutes les pièces ayant des mouvements diagonaux (Pion, Cavalier, Fou, Dame, Roi) doivent avoir au **MAXIMUM** un diamétre 40% celui de la tour...

Ça n'est pas esthetiquement plaisant.

Aussi, rapellez vous. J'ai precedement parlé du déplacement normal de la tour car en réalité, la tour aura besoin de se déplacer diagonalement aussi. Et oui! Lorsqu'elle est en jeu, aucun problème. Cependant, lorsqu'une tour vient à être éliminée du plateau, elle doit faire son chemin **toute seule aussi** vers le cimetière. Ce chemin peut-être obstrué par d'autres pièces, nécessitant un déplacement diagonal pour arriver à destination.


***

## Mouvement des pièces

***

## Détection des pièces

***

## Cimetière

***

## Configuration du plateau

***

## Autres
