## L'éditeur

Pour réaliser les niveaux du jeu **Kawaigame**, nous avons utilisés **Tiled Map Editor**.


Pour l'installer, cliquez sur le lien: http://www.mapeditor.org/download.html

Une fois installé et lancé, vous visualisez la page suivante:
![](https://github.com/JohnCarmack/kawaigame/blob/master/public/images/wiki/Capture(6).PNG)
Pour créer un niveau, cliquez sur le bouton comme indiqué ci-dessus.
Vous voyez apparaître la fenêtre suivante:
![](https://github.com/JohnCarmack/kawaigame/blob/master/public/images/wiki/Capture(5).PNG) 

Respectez bien les dimensions comme ci-dessus.

Ensuite vous pouvez ajouter des images, qu'on appelle "_Tiles_", comme ci-dessous:
![](https://github.com/JohnCarmack/kawaigame/blob/master/public/images/wiki/Capture(7).PNG)
**Attention**, les images utilisées pour construire votre map doivent êtres **obligatoirement** dans le dossier "public/images/" du jeu et non pas dans un répertoire local, sinon des erreurs de lectures seront affichées dans la console.

Vous commencez par créer un calque de Tiles pour placer les images dans la map:
![](https://github.com/JohnCarmack/kawaigame/blob/master/public/images/wiki/Capture(8).PNG)
* Pour définir l'objet qui représente la fin, vous devez créer un calque d'objet que vous nommez "fin".
* Pour définir les objets qui empêchent le joueur de passer dessus, vous devez créer un calque d'objet que vous nommez "objetCollision".
* Pour définir les objets qui replacent le joueur au début de la map, vous devez créer un calque d'objet que vous nommez "retourDebut".
* Pour définir les objets qui ralentissent le joueur, vous devez créer un calque d'objet que vous nommez "ralentisseur".
* Vous pouvez voir des exemples sur l'image ci-dessus.

Son utilisation est très facile, si besoin, des tutoriaux sont disponibles sur le lien suivant : http://www.gamefromscratch.com/post/2015/10/14/Tiled-Map-Editor-Tutorial-Series.aspx

### Exporter la map 

Lorsque vous avez fini votre map, il faut l'exporter **impérativement** au format **JSON**. Comme cela, votre map pourra être lue et afficher dans le jeu kawaigame. Le niveau devra porter le nom suivant : "level+numéro du niveau".

Fichier -> exporter -> format JSON.

Vous devez le placer dans le répertoire "public/map/" du jeu.