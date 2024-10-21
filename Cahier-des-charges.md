# Cahier des charges du jeu Centipede Reloaded
> SAE 2.1256 : Développement d'une application
> 
> Groupe C22 : Romain GUILLON, Julien RAVILLY, Quentin RAINAUD

<img src="https://l1nju.fr/img/logo-v1.png" height="100" alt="Lodo de Centipede Reloaded" />

## Présentation du jeu d'origine : Centipede


Centipede est un jeu d'arcade développé par Atari, Inc, sorti en 1981. Il est le premier jeu vidéo développée par une femme : Dona Bailey. Le jeu a connu un grand succès en étant l'un des jeux d'arcade les plus rentables en 1982 aux Etats-Unis et en devenant le deuxième jeu d'arcade le plus vendu d'Atari. Il est également l'un des premiers jeux d'arcade à attirer de nombreuses joueuses. Ce succès qu'a connu le jeu est probablement dû à l'aspect visuel qui s'est démarqué des autres de jeux grâce à des couleurs pastels et des animations simples et réussies.

**Concept et Gameplay :**
<br>
Dans "Centipede", le joueur contrôle un avatar situé en bas de l'écran. Le but est de détruire un centipède descendant du haut de l'écran vers le bas. Le centipède avance en serpentant à travers une série de champignons, et le joueur doit le tirer pour le détruire tout en évitant les obstacles et les ennemis.

**Ennemis et Obstacles :**
<br>
Outre le centipède principal, le joueur doit également affronter d'autres ennemis, tels que des araignées, des scorpions et des cafards, qui se déplacent à travers l'écran et peuvent causer des ennuis. De plus, les champignons qui tapissent le terrain peuvent servir de protection contre les tirs ennemis, mais ils peuvent également entraver les mouvements du joueur.

**Évolutions et Adaptations :**
<br>
"Centipede" a connu plusieurs suites et adaptations sur différentes plateformes au fil des ans. Il est devenu un titre emblématique dans l'histoire du jeu vidéo, ayant été inclus dans de nombreuses compilations de jeux classiques et réédité sur des consoles de jeux modernes.

**Public cible et Héritage :**
<br>
"Centipede" a été acclamé par les critiques et a connu un grand succès commercial lors de sa sortie. Il a contribué à populariser le genre du shoot 'em up et est devenu un symbole de l'ère des jeux d'arcade. Son gameplay simple mais addictif, combiné à ses graphismes colorés et son ambiance sonore caractéristique, en ont fait un favori des joueurs de tous âges.

### Mécaniques du jeu

**Contrôles :**
<br>
Le jeu se joue généralement avec un joystick pour déplacer le nain horizontalement et verticalement, ainsi qu'un bouton pour tirer. Le joueur ne pourra déplacé sont avatar que sur 1/6 de la hauteur de l'écran à partir du bas de l'écran.

**Tirs :**
<br>
Un nouveau tirs ne peut être déclenché uniquement lorsque la précédente balle n'apparait plus sur le terrain.

#### Obstacles et Ennemis:

- **Champignons :**
   - Les champignons sont les principaux obstacles du jeu. Ils tapissent le terrain de jeu et peuvent être détruits en tirant dessus. Cependant, les champignons doivent subir 4 tirs avant d'être détruit, cependant si le joueur est collée au champignon celui-ci est détruit presque instantanément, ce qui complique la navigation et peut bloquer les tirs du joueur.
   - Bien qu'ils offrent une certaine protection contre les ennemis et leurs tirs, trop de champignons peuvent rendre difficile la manœuvre du vaisseau spatial du joueur.

- **Le Centipède :**
   - Le centipède est l'ennemi principal du jeu. Il se déplace de gauche à droite de l'écran ou inversement, lorsqu'il rencontre un obstacle tels qu'un champignon celui-ci fait de mi tours un descendant d'une rangé de champignon.
   - Il possède une tête et des tronçons de corps. Lorsqu'il est touché par les tirs du joueur au niveau d'un de ses tronçons de corps, le centipède se divise en deux segments plus petits, chacun poursuivant son propre chemin. Ces segments lorsqu'ils sont détruits, crée ainsi un nouveaux champignon en accordant des point au joueur, chaque tronçon possédant alors une tête. Cependant, si il est touché à la tête le centipède disparaitra totalement.
   - Lorsque le centipède arrive en bas de l'écran celui-ci se mettra à remonter sans jamais dépasser le haut de la zone du joueur selon le même paterne que pour descendre. Puis une fois en hauts de la zone du joueur le centipède se mettra à redescendre.

- **Les Araignées :**
   - Les araignées apparaissent de manière sporadique sur l'écran et se déplacent de manière erratique.
   - Elles peuvent descendre rapidement vers le bas de l'écran et causer des problèmes au joueur si elles ne sont pas détruites à temps.

- **Les Scorpions :**
   - Les scorpions se déplacent latéralement sur l'écran et tirent occasionnellement des projectiles venimeux.
   - Ils ajoutent un défi supplémentaire en obligeant le joueur à éviter à la fois leurs mouvements et leurs tirs.

- **Les Puces :**
   - Les Puces sont rapides et agiles, se déplaçant de manière imprévisible sur l'écran.
   - Elles peuvent être difficiles à toucher en raison de leur vitesse et de leur comportement aléatoire.

**But du jeu:**
<br>
Il faut gagner le plus de points tout en survivant à chaque niveau. Dans chaque niveau, le centipède descend progressivement depuis le haut de l'écran pour essayer de toucher le joueur. **Attention !** Si le centipède vous touche, vous perdez une vie. Le jeu se termine quand vous n'avez plus de vies.

### Gameplay du jeu Centipede:
[![Gameplay Centipede on Atari](http://img.youtube.com/vi/V7XEmf02zEM/0.jpg)](https://www.youtube.com/watch?v=V7XEmf02zEM "Gameplay Centipede")

## Vision produit

Notre version du jeu reprendra le jeu d'origine et le remettra au bout du jour pour correspondre à la demande du client. Nous améliorerons l'aspect général et ajouterons de nouvelles fonctionnalités pour que le jeu puisse plair à la nouvelle génération :
- Dans un premier temps, l'affichage évolura en un affichage plus moderne et réaliste pour que les jeunes retrouvent un jeu dans l'air du temps actuel. Le "plateau" de jeu de base, lui, restera tel quel mais tous les assets, quant à eux, seront refaits.
- Le jeu accueillera un système de "power-ups" pour rendre le gameplay plus dynamique et startégique.
- De nouveaux menus de jeu seront mis en place pour une meilleur facilité et compréhension de l'interface utilisateur.

# Présentation de la version 1

**Le menu:**
<br>
Au lancement du jeu, le joueur arrive sur le menu dans lequel se trouve un bouton "Play" pour lancer une partie.
<br>
<img src="https://l1nju.fr/img/1.png" height="200" alt="Image du menu" />

**But du Jeu:**
<br>
Il faut gagner le plus de points tout en survivant à chaque niveau. Dans chaque niveau, le centipède descend progressivement depuis le haut de l'écran pour essayer de toucher le joueur. **Attention !** Si le centipède vous touche, vous perdez une vie. Le jeu se termine quand vous n'avez plus de vies ou quand le joueur tue le centipède.

**Fonctionnement du joueur:**
<br>
Le joueur évolue dans une zone prédéfinie en bas de l'écran. Le joueur peut se déplacer verticalement et horizontalement dans sa zone et peut tirer des projectiles afin de détruire les champignons ou d'attaquer le centipède. Si le joueur est touché par le centipède, il perd une vie.
La zone de déplacement du joueur mesure 1/5 de la hauteur de l'écran et 100% de sa largeur.
<br>Image du joueur:
<br>
<img src="https://l1nju.fr/img/tondeuse_gardena.png" height="200" alt="Image du joueur" />

**Fonctionnement des champignons:**
<br>
Les champignons apparaissent aléatoirement sur le plateau de jeu lors du lancement d'une partie ou quand le centipède est touché. Quand un champignon est touché par un projectile, il s'endommage. Si le champignon est trop endommagé, il disparait et récompense le joueur par des points. Un champignon doit prendre au total 4 tirs pour disparaître. Un champignon détruit rapporte 4 point. Le champignon ne peut pas apparaitre sur l'emplacement du joueur.
<br>
<img src="https://l1nju.fr/img/champi.png" height="200" alt="Image d'un champignon" />

**Fonctionnement du centipède:**
<br>
   - Il se déplace de gauche à droite de l'écran ou inversement. 
   - Lorsqu'il rencontre un obstacle comme un champignon, il fait demi-tour en descendant d'une case et détruit le champignon s'il y en a un.
   - Il possède une tête et des tronçons de corps. Lorsqu'il est touché par les tirs du joueur au niveau d'un de ses tronçons de corps, le centipède se divise en deux segments plus petits, chacun poursuivant son propre chemin. Ces segments lorsqu'ils sont détruits, créent un nouveau champignon en accordant des points au joueur. Chaque tronçon possède alors une tête. Cependant, si il est touché à la tête le centipède disparait totalement.
   - Lorsque le centipède arrive en bas de l'écran celui-ci se met à remonter sans jamais dépasser le haut de la zone du joueur. Puis une fois en haut de la zone du joueur le centipède se met à redescendre. Il continue cela en boucle.
<br>
<img src="https://l1nju.fr/img/centipede.png" alt="Image du centipede" />

 **Plateau de jeu:**
<br>
Le plateau de jeu est découpé en petites cases. Il mesure 31 cases de haut et 30 cases de large. Sur le plateau de jeu se trouvent le joueur, les champignons et le centipède. Le joueur apparaît dans sa zone, un certain nombre de champignons apparaissent partout sur le plateau de jeu à des emplacements aléatoires.
<br>
<img src="https://l1nju.fr/img/Game.png" height="200" alt="Image du plateau de jeu" />

**Affichage tête haute:**
<br>
L'affichage tête haute comprends: l'affichage du nom du jeu le score du joueur, le nombre de vie restante, et son score actuel.

**Fin de jeu:**
<br>
Ses écran son seulement composé d'un texte noir avec écrit "WIN" ou "GAME OVER" sur fond blanc. Au bout de quelque seconde l'écran change, et revient à l'écran de démarrage.

**V1 - Déroulement d'une partie gagnante**
<br>
Un centipède apparaît en haut de l'écran et vous essayez de lui tirer dessus. Les champignons vous gênent mais vous parvenez quand même à toucher le centipède. Vous touchez son corps et il se sépare en deux, laissant 2 centipèdes derrière lui. Vous touchez un centipède à la tête et il disparaît laissant un champignon derrière lui. Vous attaquez le deuxième centipède mais vous touchez son corps plusieurs fois et il se sépare à chaque fois. Vous êtes débordé et les centipèdes gagnent du terrain. Un centipède finit par vous toucher et vous perdez une vie. Les centipèdes disparaîssent et le centipède d'origine réapparaît en haut de l'écran. Cette fois ci, vous arrivez à le tuer et vous gagnez la partie.
<br>

**V1 - Déroulement d'une partie perdante**
<br>
Un centipède apparaît en haut de l'écran et vous essayez de lui tirer dessus. Les champignons vous gênent mais vous parvenez quand même à toucher le centipède. Vous touchez son corps et il se sépare en deux, laissant 2 centipèdes derrière lui. Vous touchez un centipède à la tête et il disparaît laissant un champignon derrière lui. Vous attaquez le deuxième centipède mais vous touchez son corps plusieurs fois et il se sépare à chaque fois. Vous êtes débordé et les centipèdes gagnent du terrain. Un centipède finit par vous toucher et vous perdez une vie. Les centipèdes disparaîssent et le centipède d'origine réapparaît en haut de l'écran. Vous réessayez mais vous perdez une seconde vie. Vous essayez encore mais vous vous faites encore toucher. La partie se termine alors et votre score s'affiche. Vous appuyez sur un bouton "Retour au menu" et le menu du début s'affiche.
<br>

# Présentation de la version 2

Cette deuxième version possède les mêmes caractéristiques que la première, mais elle comporte du contenu supplémentaire. 

**Ajout d'un système de niveau:**
<br>
La difficulté augmente progressivement à chaque niveau, la vitesse du centipède change et différents insectes peuvent apparaître selon le niveau. Le centipède apparaît en haut de l'écran au début de chaque niveau et débute sa descente pour essayer de tuer le joueur. Chaque niveau se termine lorsque le joueur tue le centipède. A la fin de chaque niveau, tout disparaît sauf les champignons et le joueur.

#### Ajout des araignées
Les araignées mesurent 1 case par 1 case et apparaissent à tout moment à partir du second niveau. Au début du niveau l'araignée a 5% de chance d'apparaître et, tant qu'elle n'apparaît pas, l'araignée gagne 5% de chance d'apparaître en plus toutes les 5 secondes jusqu'à atteindre 100% de chance d'apparition au bout de 1 minute et 35 secondes. Chaque seconde, l'araignée a une opportunité d'apparaître. Une fois que l'araignée apparaît, elle apparaît sur le côté droit du terrain à la même hauteur que le joueur et l'apparition d'araignées est mis en pause tant que l'araignée qui vient d'apparaître est toujours en vie. L'araignée se déplace ensuite sur la partie où le joueur peut se déplacer (1/5e en bas de l'écran) en allant verticalement vers le haut jusqu'à arriver au maximum d'où elle peut aller ou rencontrer un champignon. À ce moment là, l'araignée s'arrête pendant 1 seconde avant de repartir en diagonale vers le bas à gauche jusqu'à à nouveau atteindre la limite de sa zone de déplacement ou rencontrer un champignon pour s'arrêter de nouveau et repartir verticalement comme précédemment. Quand l'araignée s'arrête sur un champignon, elle a 1 chance sur 2 de détruire le champignon. Lorsque l'araignée entre en contact avec le bord du terrain, elle a 40% de chance de s'enfuir du terrain, c'est-à-dire qu'elle disparaîtra du jeu. L'araignée peut aussi être tué par le joueur si celui-ci la touche L'apparition d'araignées reprendra selon le même principe expliqué précédemment à partir de 5% de chance.

**Ajout d'un arrière plan:**
<br>
Dans le but d'améliorer le visuel du jeu

**Ajout d'un "How to play":**
<br>
Une aide pour pour le joueur accessible depuis le menu principal.

**Ajout d'une bande sonore:**
<br>
Thème du menu, thème de partie, effets sonores de tir, de toucher du centipède, de mort du centipède et de toucher de champignon.

**Modification de maquettes existantes:**
Ajout d'un fond style jardin et changement de la couleur de la police sur les maquettes de victoire et de défaite du jeu.

#### Maquette de la version 2:
<img src="https://l1nju.fr/img/Menu_demarrage.png" height="200" alt="Image du menu démarrer" />

<img src="https://l1nju.fr/img/How_to_play.png" height="200" alt="Image du menu how to play" />

<img src="https://l1nju.fr/img/Game.png" height="200" alt="Image de jeu v2" />

<img src="https://l1nju.fr/img/Game_Over.png" height="200" alt="Image du game over" />

<img src="https://l1nju.fr/img/Win.png" height="200" alt="Image de victoire" />

**V2 - Déroulement d'une partie gagnante**
<br>
Un centipède apparaît en haut de l'écran et vous essayez de lui tirer dessus. Vous n'arrivez pas à toucher le centipède à cause des champignons qui gènent. Une araignée apparaît au bord de l'écran pas loin au dessus de vous et elle se met à bouger de manière inpredictible. Vous finissez par la toucher et elle disparaît. Vous tuez le centipède en le touchant à la tête et vous passez au niveau suivant.
<br>

**V2 - Déroulement d'une partie perdante**
<br>
Un centipède apparaît en haut de l'écran et vous essayez de lui tirer dessus. Vous n'arrivez pas à toucher le centipède à cause des champignons qui gênent. Une araignée apparaît au bord de l'écran pas loin au dessus de vous et elle se met à bouger de manière imprédictible. Vous êtes pris de court par l'araignée et elle vous touche. Vous perdez une vie et le niveau recommence.
<br>

# Présentation de la version 3
Cette troisième version possède les mêmes caractéristiques que la précédente avec quelques ajouts

**Ajout de powerups:**
<br>
Liste des powerups :
- Rafale : Le joueur tire automatiquement à une vitesse de 4 balles par seconde pendant 5 secondes.
- Balles transperçantes : Pendant 5 secondes, les tirs du joueur passent à travers tout et disparaissent uniquement lorsqu'ils atteignent le haut de l'écran. Il infligent 1 point de dégat à tout ce qu'ils rencontrent sur leur chemin.
- Herbicide : Le prochain tir du joueur est une bouteille d'herbicide qu'il envoie tout droit et qui explose au premier obstacle rencontré sous la forme d'un cercle infligeant des dégâts graduels de 4 points en son centre, et qui diminuent selon la distance comme sur le schéma ci-dessous :

<img src="https://l1nju.fr/img/Circle-5x5.png" height="200" alt="Image du cercle descriptif des dégâts" />

<br>
Les powerups peuvent apparaître quand le joueur casse un champignon. Lorsqu'un powerup apparaît, il descend lentement vers le bas de l'écran. Si il rencontre un champignon, il s'arrête et le joueur doit casser le champignon pour faire tomber le powerup. Une fois le champignon cassé, le powerup continue sa route et descend lentement vers le bas de l'écran. Pour activer le powerup, le joueur doit le toucher.
Un powerup disparait lorsqu'il atteint le bas de l'écran avant que le joueur ne le touche ou si il n'est pas récupéré au bout d'une minute. Il ne peut y avoir que 3 powerups en même temps sur le plateau de jeu.
Quand un powerup possédant une durée est activé, une barre sur le côté de l'écran indique le temps restant avant la fin du powerup.
<br>
<img src="https://l1nju.fr/img/gamev3.png" height="200" alt="Image du jeu v3" />

**Changement du déroulement des parties:**
<br>
Quand une partie se termine, le tableau des scores est affiché puis le joueur retourne au menu.

**Le tableau des scores:**
<br>
A la fin de chaque partie, le pseudo du joueur est demandé et le tableau des scores est mis à jour. Le tableau des scores est affiché à la fin de chaque partie et est aussi accessible depuis le menu.
Comporte un bouton pour retourner au menu. Permettra d'afficher les 10 meilleurs joueurs.
Les données du leaderboard sont stockées dans une base de donnée.
<br>
<img src="https://l1nju.fr/img/Leaderboard.png" height="200" alt="Image du jeu v3" />

**Changement du menu:**
<br>
Ajout d'un bouton "Leaderboard" permettant de visualiser le tableau des scores. Symboliser par une coupe.
<br>
<img src="https://l1nju.fr/img/Menu_demarrage_v3.png" height="200" alt="Image du jeu v3" />

**Ajout d'une fonctionnalité pour mettre en pause les parties:**
<br>
Bouton "Echap" pour mettre en pause ou reprendre la partie.
<br>
✅ Ajout d'un bouton retour vers le menu

✅ Ajout d'un bouton de retour vers le menu à sur les écrans de fins du jeu

**V3 - Déroulement d'une partie**
<br>
Vous arrivez à un niveau élevé, le centipède est très rapide et les araignées sont nombreuses. Vous êtes capable d'esquiver les araignées et de viser le centipède. Mais le centipède est déjà très bas sur l'écran et des champignons vous bloquent. En cassant un champignon, un power-up apparaît. Il s'agit d'un power-up "Balles transperçantes" que vous récupérez. Vos balles passent désormais à travers les champignons ! Vous parvenez à toucher le centipède à la tête à travers un champignon et vous passez au niveau suivant.


