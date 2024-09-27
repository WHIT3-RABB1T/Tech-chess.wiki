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
