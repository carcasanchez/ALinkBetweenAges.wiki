# Vertical Slice

## Link

Young Link moves in four directions, dodges in four directions and attacks with normal sword.

Life and stamina system implemented.

|     HP        |   DAMAGE             
| ------------- | -------------
|    3          |     1


## Enemies

Green soldier implemented with basic IA. Can cause and recive damage.



|     HP        |   DAMAGE             
| ------------- | -------------
|    2          |     1

![](https://camo.githubusercontent.com/c4b37009b9a0181cf6aa68f1e9f3945e92416a8e/68747470733a2f2f7a656c646177696b692e6f72672f696d616765732f612f61612f477265656e53776f7264536f6c646965722e706e67)


## NPCs

One generic NPC will appear in the initial zone, and the player can talk to him by pressing any of the attack buttons. The NPC will tell him that there were a lot of enemies in the zone, and the player must kill all of them.


## UI

Primitive UI with stamina, life and pause menu (continue and exit game options).


## Maps

We will implement this maps:


### Kakariko village

![](https://i.gyazo.com/cc6de9daeef81fa3f7fcd8ed42e3f5a2.png)

The player will spawn in front of Link's house and must go to the forest zone. The map is built for the player to explore as much of this area as possible. Player can't enter the houses yet.


### Forest

![](https://i.gyazo.com/524e2c68b57a27df0abca55e9f894178.png)

This map is built to show the player our combat system and that explore have rewards. There will be big spaces to combat and trees to settle. You can talk with Zelda.


### Outside Castle

![](https://i.gyazo.com/e477c1b7005a8c8913ce7c3153f75f79.png)

We decided to use the same level design here because It's totally compatible with our gameplay. Yellow rectangle represents a chest and left/right zones are now unaccessible.


### Castle

![](https://i.gyazo.com/568d4b975d90951b14d4443fb7af724c.png)

Only one type of enemy implemented (represented as red points). Vases can't be lifted up.

