- Narrative structure: Description of the background storyline for the game
- Analysis of each level: difficulty, items / powerups, enemies / bosses. Collision layout.
- Gameplay: Describe the mechanics of how the player actually plays the game. What rules
does the game implement? What objects need to be defined, what events need to be raised,
and what actions are fired for each event? It may be useful to break the objects down into
subcategories - player character, 'non-player characters' (e.g. 'monsters'), room objects
(walls, doors), scoring/health objects (treasure, fuel pellets, first aid kits etc.), controller
objects etc.
- Controls: Describe the user controls and how these relate to user actions
(keyboard/mouse/gamepad)

## Storyline
Many years in the future, the human race has finally figured out how to settle colonies in the space. Nevertheless, a mysterious virus attacks the primary computer operating the first mankind space station, causing all their automated machines and other humans to turn against them. 
The infected computer ends up attacking the Earth. Humans last hope remains in sending someone in the helm of an advanced fighting ship that is immune to getting this virus. 

## Alternative storyline
“It is the not too distant future. Humanity has created a utopian world based on industrialism and expansion... but it would not last. Politics and the need for power have corrupted the world's leaders, and invaders from other worlds have taken the opportunity to destroy the world. The once great human cities have been destroyed and only a few patches of human existence remain. Some freedom fighters still exist, and now they fly their ships into enemy territory to defeat the aliens and save the world.” *(Sub Sane, 2005)*

## Enemies
Sprite|Name|Level|Hits|Points|Description
------|----|-----|----|------|-----------
car_sprite|Unknown|1|1|100|Harmless enemies. They appear at the beginning of the level one. 
sprite_2|Unknown|1|1|points|This enemy does nothing but passing through the screen acting as an obstacle. 
sprite_3|Unknwon|1|hits|points|Travels along a sinusoidal trajectory, acts as an obstacle for the player. 
sprite_4|Lamella|1|hits|points|Appears in the middle of the screen to impact the player.
sprite_tank|Unknown|1|hits|points|The second boss of the first level. This tank two turrets, one bigger than the other, that shoot the player. It moves along the road in order to follow the player. 
sprite_5|Metal Bee|1|hits|points|This bee tracks your position in order to hunt the players.
sprite_6|Unknown|1|hits|points|Appears during the fight with the level one final boss. Chases the players in order to take you down. 
sprite_7|Unknown|1|hits|points|Level one final boss. It’s a metal half-skeleton robot that throws common projectiles, a laser beam from the crotch and also will try to tackle the players.
sprite|Unknown|2|hits|points|These ships come from the background and they will charge and try to crash into the player.
sprite|Unknown|2|hits|points|It does a zig-zag trajectory simulating an obstacle. 
s|Unknown|2|h|p|Spawns from the early ruins of level 2. They will try to collide into the players.
s|Unknwon|2|h|p|
s|Unknwon|2|h|p|
s|Unknwon|2|h|p|
s|Unknwon|2|h|p|


 



## Index

[Welcome page](Home)

[General analysis](Analysis)

[User interface](UI)

[Audio](Audio)

[Art](Art)

[How to extract sprites](HowTo)