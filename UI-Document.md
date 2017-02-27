# Our UI

The original UI is formed by a start screen and a game selector to load your progress. The HUD is quite simple: it only shows your life, some stackable items, the current object and the "magic" bar on the top of the screen. Also it have a menu which shows your objects and equipment. Pressing Y, the world map is shown.

We are keeping the start screen, the load game selector and the map, adapted to our game. However, we will change the in-game HUD. 
"Magic" bar will be moved and replaced by a stamina bar under the life. The pause menu will be different: instead of the show/select item menu, an options selector (with save, load and quit options) will replace it, making it simpler.

***

# Menu Diagram
We are keeping the original menu flow which is this:

![flow diagram](http://subirimagen.me/uploads/20170227105541.png)

***

# HUD

![hud](https://github.com/HeladodePistacho/SuperAwesomeScroller/blob/master/newui2.png)

* **1**: Life and Stamina Bar
* **2**: Stackable items such as arrows, rupees and bombs
* **3**: Actual selected item

In the image it can be seen a dialog box which we won't change it's elements like the font and size of the words and the golden box.

###Pause Menu:

![PauseMenu](http://subirimagen.me/uploads/20170224180430.png)

This menu stops the game and gives the player some information about his items, the game controls and options to select.
To select between the options use the arrows.You can't interact with the items panel.

* **Resume**: Returns to the Game
* **Save**: Saves the game.
* **Save** and quit: Saves and close the game.
* **Load**: Load another game.
* **Quit**: Close the game

### Maps:

If the player is outdoors and you press Y, the world map will show [THIS IS NOT THE DEFINITIVE MAP]:

![worldmap](https://github.com/HeladodePistacho/SuperAwesomeScroller/blob/master/Map.png)

As you can see, the map shows player position and objective with link's head and a X respectively. This map has no interactions with the player.
Our map will show Link's position, but no his objective.


If the player is indoors, the Dungeon map will be shown [THIS IS NOT THE DEFINITIVE DESIGN]:

![indormap](https://github.com/HeladodePistacho/SuperAwesomeScroller/blob/master/Map_indoors.png)

This map shows the Link's position and the dungeon layers but, in this case, the player can move throught the layers with the arrows. Our dungeon map will be simplified, only showing the current stage of the dungeon and player's position, and with the possibility of change between floors with the bumpers.


***

# Technical Workflow

### Pause Menu Flow

![PauseFlow](https://github.com/HeladodePistacho/SuperAwesomeScroller/blob/master/Pause_menu_flow.png)

### Maps Flow

![MapsFlow](https://github.com/HeladodePistacho/SuperAwesomeScroller/blob/master/Maps_flow.png)

## Art

![Atlas](http://subirimagen.me/uploads/20170224181539.png)


***

[Next >](https://github.com/carcasanchez/TheLinkedProject/wiki/Audio-Bible)
