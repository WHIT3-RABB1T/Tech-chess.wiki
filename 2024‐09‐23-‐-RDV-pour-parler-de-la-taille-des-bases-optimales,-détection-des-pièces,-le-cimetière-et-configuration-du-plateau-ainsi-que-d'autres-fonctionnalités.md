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

Nous voilà donc au moins avec une borne maximale pour le diamètre d'une pièce. Seulement, si on venait à utiliser cette taille pour la tour, cela viendrait strictement limiter la taille des autres pièces.

Si par exemple, un fou souhaiterait se déplacer entre 2 tours côte à côte, nous pouvons assez facilement calculer la taille maximale de ce dernier afin qu'il passe sans problème.

![MOUVEMENT FOU ENTRE TOURS](https://github.com/user-attachments/assets/d724fb4d-e124-4dc4-ba40-c2b824b7833e)

> * Si nous considérons la taille d'une case étant égale à 1, sa diagonal vaut √2
> * Le diamètre d'une tour dans cet exemple est de 1, donc la diagonal qui reste non occupée par la pièce vaut (√2-1)/2
> * Nous multiplions ce résultat par 2, car c'est le même en face de l'autre tour : √2-1
> * Ce qui nous donne un espace libre de √2-1 (≈0.41) permettant au fou de se déplacer entre les 2 tours

![espace entre 2 tours](https://github.com/user-attachments/assets/6df79f20-702d-4c21-bf8e-98bb6a575a7e)

Donc, si la tour venait à faire un diamètre de 1, toutes les pièces ayant des mouvements diagonaux (Pion, Cavalier, Fou, Dame, Roi) devraient avoir au **MAXIMUM** un diametre 40% celui de la tour...

Ça n'est pas esthétiquement plaisant.

Aussi, rappelez-vous. J'ai précédemment parlé du déplacement normal de la tour, car en réalité, la tour aura besoin de se déplacer diagonalement aussi. Et oui! Lorsqu'elle est en jeu, aucun problème. Cependant, lorsqu'une tour vient d'être éliminée du plateau, elle doit faire son chemin **toute seule aussi** vers le cimetière. Ce chemin peut-être obstrué par d'autres pièces, nécessitant un déplacement diagonal pour arriver à destination.

Donc, si nous pouvons déterminer la taille maximale d'une pièce qui permet à toutes les autres de passer dans sa diagonal **ainsi qu'elle même**, nous aurons alors le diamètre maximal qu'une pièce peut-être sur le plateau afin que tout mouvement ne soit pas gêné. Calculons donc la taille qui permettrait à une pièce de passer entre elle-même.

> * Prenons la pièce P de diamètre x
> * Comme expliqué précédemment, l'espace libre entre deux pièces est égal à √2-x dans ce cas-ci
> * Maintenant, nous voulons assurer que x puisse passer, nous établissons donc cette relation : √2-x = x
> * Après une simple manipulation, nous nous retrouvons avec **x = √2/2 ≈ 0.71**

Et voici! La plus grande pièce peut faire 70% la taille de la case afin que chaques autres pièces puisse passer. Pour assurer une harmonie visuelle, nous prendrons des tailles légèrement plus petites pour les autres pièces afin de respecter leurs importances relatives.

### Conclusion
Après argumentation et calcul, voici les tailles définies pour les bases des pièces:

* **Tours : 70% de la case**
* **Dames & Rois : 65% de la case**
* **Cavaliers et Fous : 60% de la case**
* **Pions : 55% de la case**

***

## Mouvement des pièces
### Le problème
Si les pièces doivent se déplacer toutes seules, nous avons comme l'impression qu'elles ne le feront pas par magie. Nous devons concevoir un moyen pour elles de faire ainsi.

Voici donc le problème auquel nous faisons face:
> Quel système devons nous utiliser pour que les pièces se déplacent toutes seules? Prenons en compte, la facilité de construction, le coût, la facilité de développement ainsi que l'ergonomie et la jouabilité du plateau.

### La réflexion
3 systèmes sont immédiatement évidents lorsqu'on souhaite résoudre ce problème.

1. Des pièces robotiques qui se déplaceraient indépendamment
2. Un bras robotique à l'extérieur du plateau qui effectuerait le mouvement sur des pièces inertes
3. Un électroaimant se déplaçant sous le plateau avec un système de rails

Analysons chaqune de ces solutions pour trouver la meilleur.

La première, des pièces robotiques qui se déplacent indépendamment semblent tout de suite bien trop complexe. Chacune des pièces nécessiterait un moteur, une batterie, un module Bluetooth ou wifi pour communiquer avec l'ordinateur et plein d'autres composants de la sorte. Elles auraient toutes besoin d'être chargées pour pouvoir jouer et si une tombe en panne ou est a cours de batterie, le jeu est forcé de s'arrêter. Cela coûterais bien trop cher, sans parler de la complexité de développement pour gérer l'échange d'informations et le déplacement de 32 robots simultanément.

Numéro deux, le bras robotique. Un petit peu plus raisonnable. C'est quand même 31 robots en moins à gérer ! L'utilisation d'un bras articulé pourrait s'avérer intéressante malgré plusieurs inconvénients. Premièrement, il serait encombrant. Pour avoir la possibilité d'attendre tout le plateau, il faudrait soit un système de rails suspendus au-dessus de l'échiquier avec une "main" en lévitation au-dessus, ou un bras articulé ancré au bord du plateau. Il nécessiterait tout deux de plusieurs moteurs précis et de calcul de cinématique inverse. L'esthétique robot est intéressant, mais l'encombrement qui vient avec est un gros désavantage, à l'inverse de la dernière solution, qui est bien plus discrète.

Troisième solution, un électroaimant placé sur un système de rail sous le plateau déplaçant des pièces aimantées. Ce système serait discret. Avec un chariot pouvant se déplacer à toutes les coordonnées du plateau, il suffirait d'allumer ou d'éteindre l'aimant afin d'engager ou désengager une pièce et la manipuler sur la surface du plateau. Le problème est que l'aimant doit être suffisamment puissant et proche des pièces pour fonctionner. Aussi, lors d'un déplacement, une pièce pourrait venir d'avoir des rotations aléatoires sur elles même, ce qui serait étrange visuellement. Chaque pièce devrait être équipée d'un aimant ou objets sujets aux effets magnétique. Cette solution, en comparaison avec les autres proposées est bien plus simple et répond mieux aux attentes.

### Conclusion

Après l'argumentation présentée ci-dessus, le choix du déplacement des pièces sera fait par un électroaimant se déplaçant à l'aide de rail sous le plateau de jeu.

***

## Détection des pièces
### Le problème

Le problème de détection des pièces n'est pas un qu'on est obligé d'abordé si nous voulons utiliser le Tech CHESS **uniquement** pour joueur aux échecs dit "classique". La raison pour ça, est que le plateau nécessite de savoir **OÙ** sont les pièces, pas forcément **QUELS** sont les pièces. Dans une partie classique, le plateau commence tout le temps de la même manière. Il suffit donc simplement de connaître la position initiale de chaque pièce et de suivre un a un leurs mouvements pour savoir où elles sont. Cependant, nous voulons faire en sorte que Tech CHESS soit le plus flexible possible, permettant aux joueurs de faire des modes de jeux différents ou jouer à des puzzles d'échecs par exemple. Pour cela, nous devons pouvoir communiquer au processeur, non seulement la position des pièces, mais aussi leurs identités. Voici donc le problème que nous essaieront de résoudre dans cette section :
> Afin que le plateau puisse savoir la position tout comme l'identité des pièces qui occupent les cases, Quels systéme de détection devont nous employer pour la position **ET** l'identité?

### La réflexion

Comme expliquais dans l'introduction de cette section, le problème est en deux parties. La détection et l'identification. Commençons d'abord par la détection.

Pour la détection des pièces, il suffit de connaitre la présence ou non d'une pièce sur une case. Pour se faire, il y a plusieurd moyen, mais la décision majeur va en venir au choix du capteurs utilisé pour cette detection. Voici toutes les possibilités:

1. Capteur de pression sous la case
2. Contact sec exposé sur la case
3. Capteur de lumière (LDR) sous la case
4. ILS (Reed switch) sous la case
5. Camera au dessus du plateau
6. QR code sous chaque pièce avec lecteur dous la case
7. Capteur de magnetisme (effect hall)

Voici les 7 types de capteurs auquels nous avons réfléchis pour survenir à ce besoin de détection.
***

## Cimetière

***

## Configuration du plateau

***

## Autres
