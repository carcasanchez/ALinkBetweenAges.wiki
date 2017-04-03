# Vertical Slice

## Link

Link could move in 8 directions and attack in 4. Pressing the right trigger, Link will dodge in the direction he is moving. He will not receive damage when move.
Also, he will decrease his stamina when attack or dodge. If the stamina reaches 0, Link won't be able to do any of those movements until the stamina recharges enough.

Link has three lifes. Every time he gets hit by an enemy, the life will decrease in 1. When life reaches 0, the player will respawn in at the begginig of the game (Link's house).

When Link talks with Zelda, she will give him an object that will change Link's age, increasing his stats.

## Enemies

The only enemy that will appear is a green swordsman soldier. This enemy will try to flank Link and attack it when it is aligned to him.
Initially, the soldiers will patrol the scenary and chase the player if he or she enters in his hostile radius (200 pixels, aprox).

![](https://camo.githubusercontent.com/c4b37009b9a0181cf6aa68f1e9f3945e92416a8e/68747470733a2f2f7a656c646177696b692e6f72672f696d616765732f612f61612f477265656e53776f7264536f6c646965722e706e67)


## NPCs

There will be 8 NPCs, 7 in Kakariko village and Zelda on Kakariko forest. The player can talk with them by pressing any of the attack buttons. 
Dialogue system is a non-branche dialogue and some of them will change when the player talks twice with them.

Zelda will appear in the forest, and she will tell you to go to the castle and clear the zone of soldiers.


## UI

Primitive UI with stamina and life display (only numbers) and pause menu (continue and exit game options).


## Maps

We will implement this maps:


### Kakariko village

![](https://i.gyazo.com/cc6de9daeef81fa3f7fcd8ed42e3f5a2.png)

The player will spawn in front of Link's house and must go to the forest zone. The map is built for the player to explore as much of this area as possible. Player can't enter the houses yet.


### Forest

![](https://i.gyazo.com/524e2c68b57a27df0abca55e9f894178.png)

This map is built to show the player our combat system and that explore have rewards. There will be big spaces to combat and trees to settle. Zelda is in the deepest zone.


### Outside Castle

![](https://i.gyazo.com/e477c1b7005a8c8913ce7c3153f75f79.png)

We decided to use the same level design here because It's totally compatible with our gameplay. Yellow rectangle represents a chest and left/right zones are now unaccessible.


### Castle

![](https://i.gyazo.com/568d4b975d90951b14d4443fb7af724c.png)

Only one type of enemy implemented (represented as red points). Vases can't be lifted up.

