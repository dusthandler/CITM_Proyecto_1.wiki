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

## Pick-up items
Picture|Name|Description
-------|----|-----------
sprite|H-Power|This power-up gives the player missiles.
sprite|L-Power|This powe-up gives the player lasers.
sprite|G-Power|This powe-up gives the player bombs.
sprite|S-Power|This pick-up boosts player's movement.
sprite|Z-Power|This pick-up slows down the player's movement. 



## Enemies
Picture|Name|Stage|Hits|Points|Description
------|----|-----|----|------|-----------
car_sprite|Unknown|1|1|100|Harmless enemies. They appear at the beginning of the level one. 
sprite_2|Unknown|1|1|points|This enemy does nothing but passing through the screen acting as an obstacle. 
sprite_3|Unknwon|1|hits|points|Travels along a sinusoidal trajectory, acts as an obstacle for the player. 
sprite_4|Lamella|1|hits|points|Appears in the middle of the screen to impact the player.
sprite_tank|Unknown|1|hits|points|The second boss of the first level. This tank two turrets, one bigger than the other, that shoot the player. It moves along the road in order to follow the player. 
sprite_5|Metal Bee|1|hits|points|This bee tracks your position in order to hunt the players.
sprite_6|Unknown|1|hits|points|Appears during the fight with the level one final boss. Chases the players in order to take you down. 
sprite_7|Brucken|1|hits|points|Level one final boss. It’s a metal half-skeleton robot that throws common projectiles, a laser beam from the crotch and also will try to tackle the players.
sprite|Unknown|2|hits|points|These ships come from the background and they will charge and try to crash into the player.
sprite|Unknown|2|hits|points|It does a zig-zag trajectory simulating an obstacle. 
s|Unknown|2|h|p|Spawns from the early ruins of level 2. They will try to collide into the players.
s|Gustav|2|h|p|This snakelike enemy will seek the player. Its head is its only weakness.
s|Unknwon|2|h|p|Acts as a blocker that can shoot. 
s|Unknwon|2|h|p|These enemies are small turrets located in the walls that are able to shoot. 
s|Unknwon|2|h|p|This mini tank shoots autotargeted missiles. 
s|Unknwon|2|h|p|This enemy supports the level two final boss and casts grenades that seek the player.
s|Unknwon|2|h|p|Level two final boss. It has cannons and a big flamethrower. 
s|Unknwon|3|h|p|Follows a sinusoidal trajectory, acts as a collider. 
s|Unknwon|3|h|p|This submarine shoots autotargeted missiles and its equipped with small turrets. It moves along the water to follow the players ship. 
s|Unknwon|3|h|p|This enemy spawn from the level two submarine, jumping into the air and shooting the player.
s|Unknwon|3|h|p|This enemy jump seeking the player and explodes. 
s|Unknwon|3|h|p|This boss from the level three has only one weakness and it occurs when he opens its eye and shoots a laser beam burst. 
s|Unknwon|3|h|p|Level three final boss.  In the first stage the player fights against the robot’s leg which has its weakness on its knees which also shoot a laser beam and autotargeted missiles, also has a gun that shoots bomber ships. The second stages consist on the robot’s upper side, it shoots autotargeted missiles from the chest and opens its eye which is its only weakness point. 
s|Unknwon|4|h|p|These enmies walk towards the player and jumps into him.
s|Unknwon|4|h|p|Acts as a blocker to the player and shoots lasers breams when it opens.
s|Red Bug|4|h|p|Move towards the player, when they are close enough they act as a turret. 
s|Unknwon|4|h|p|This enemy has laser turrets attached all over its surface.
s|Unknwon|4|h|p|Obstacle that moves up and down. 
s|Unknwon|4|h|p|This mine will pursuit the player until it is nearby to explode. 
s|Unknwon|4|h|p|Level four boss. It moves over the walls and has its weakness located in the center where it shoots laser beams. 
s|Unknwon|4|h|p|Level four final boss. It is a clamlike robot that spreads plasma bubbles, autotargeted laser beams and common projectiles. When it opens, it shows its weakness points.
s|Unknwon|5|h|p|These enemies move around, when they are nearby the player they shoot.
s|Unknwon|5|h|p|When spawns remains inmobile shooting laser beams. 
s|Unknwon|5|h|p|Act as an obstacle.
s|Unknwon|5|h|p|Appears like a wall and shoots, act as a blocker as well. 
s|Unknwon|5|h|p|This enemy is a huge ship equipped with a lot of static turrets along its surface. Also shoots huge laser beams and huge missiles. 
s|Unknwon|5|h|p|Level five final boss. This boss is supported by a mass of turrets and shoots a laser beam that spreads into eight lasers. 

## Gameplay
*Last Resort* has five divided levels. Each level is loaded immediately with action. The player has to break through tons of enemis, including mini-bosses and obstacles, in order to reach the final boss of each level. As well as the enemies, the player has to move properly around the enviroment in order to survive. 

The *High Orbital Unit* helps the main character fight the enemies along the whole game, this orbital unit has its own behavior or can be static depending the player's decision. The ship can be upgraded taking the pick-up items that some enemies drop, the upgrade will depend on which pick-up the player has taken. 


## Controls 
Each player has one joystick and two buttons to play. The joystick allows the player to move. Pressing the button "A" allows the player to shoot and it the button is hold the ball will get charged to release it's power. Finally, the button "B" manages the player to attach or dettach the ball from the ship.




 



## Index

[Welcome page](Home)

[General analysis](Analysis)

[User interface](UI)

[Audio](Audio)

[Art](Art)

[How to extract sprites](HowTo)