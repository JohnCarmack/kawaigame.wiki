## Cahier des charges

### Jeu vidéo multi-participants 

Vous devrez réaliser un jeu multi-participants en suivant les bonnes pratiques présentées dans le MOOC HTML5 partie 2, à savoir:
* Modèle objet pour le game framework,
* Animation basée sur le temps,
* Gestion des touches/souris/gamepad/touch à l'aide d'une variable d'état,
* Utilisation de requestAnimationFrame pour l'animation (sauf cas exceptionnel, pas de setInterval ou de setTimeout)
* Vous commencerez (ou pourrez rester) sur un jeu "géométrique" pour ne pas perdre trop de temps avec les graphismes.

**Le jeu est très simple:**

Les joueurs se connectent sur le site du jeu, ils voient la liste des parties en cours et le nombre de places restantes. 
Ils peuvent rejoindre une partie non pleine et non en cours à tout instant.

Un joueur peut à tout instant créer une partie.

Une partie se joue jusqu'à n joueurs simultanés (on commencera par 4 puis, 8 etc... on verra jusq'où le sevreur tient la charge)

Une fois dans la partie, soit on attend que le nombre maximum de joueurs soit atteint, soir un chronomètre démarre la partie quoiqu'il arrive au bout de 45 secondes, soit le créateur de la partie peut cliquer un bouton pour démarrer.

Quand la partie démarre les joueurs ont un temps limité pour atteindre la sortie. Si le temps est écoulé ou si tout le monde a atteint la sortie on passe au niveau suivant.

Les niveaux comportent une ou plusieurs sorties, qui peuvent être mobiles ou immobiles, de taille variable (éventuellement animée), les obstacles peuvent être fixes ou animés.
En cas de collision on est ralenti, replacé au début, on est repoussé, tout ceci sera à voir....

**Points relatifs au multi joueur:**

* Les joueurs non connectés seront remplacés par des ghosts si il y en a,
* Les scores seront centralisés (mongoDB à la rescousse)

Vous commencerez de manière incrémentale par un jeu se jouant sur une seule machine avec deux joueurs et deux groupes de touches, 

Puis vous ferez un jeu à trois, ou à 4, toujours sur la même machine, (vous devrez avoir un tableau de joueurs)

Puis vous ajouterez un chat au jeu et vous devrez pouvoir jouer et chatter

Puis vous ajouterez la possibilité de jouer à plusieurs en échangeant les positions et scores et états via le chat (Nice a déjà fait ça en TP)

Une fois que vous avez un prototype qui marche, on reprend tout à zéro, calmement:

* On passe en gestion de plusieurs parties simulténées (chat multi room)
* Modèle objet pour les niveaux, 
* Code pour la persistence dans MongoDB (scores)
* Outil de création de niveau,
* sons, musique, 

**Contraintes:**

Le jeu sera testé sur Desktop mais devra pouvoir fonctionner sur mobiles, s'il est responsif c'est encore mieux, par exemple comme le jeu développé dans le forum du MOOC: http://output.jsbin.com/fekakiy (retaillez la fenêtre, testez sur mobile, tournez le mobile)

On testera les différentes versions au fur et à mesure et ce serait bien que dans le groupe il y ait des spécialistes:
* Spécialiste HTML5 game mobile
* Spécialiste musique
* Spécialiste WebSockets
* Spécialiste MongoDB
* Spécialiste animation
* Spécialiste level design et outils


***

**Fonctionnalités non développées:**
* Il n'y a pas de limites de places dans une room
* Le nombre de places restantes dans les rooms
* Un joueur peut à tout instant créer une partie
* Les joueurs non connectés seront remplacés par des ghosts si il y en a (le principe des ghosts a été développé mais n'est pas utilisé dans cette logique)
* Le jeu n'est pas responsif (travail trop important compte tenu de la durée du projet)