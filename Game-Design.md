## **Genres**
Party game, local co-op tank fighter.

## **Core Principles**
* This is a party game. it should be easy to pick up and hectic to play. (Keep systems simple)
* The core of the game is to build a robot, and fight with it. Everything else is secondary. 
* All attachments should feel impactful

## Target Audience
Casual, couch gaming types are the primary demographic, but the weapons system should ideally be sophisticated enough to attract players who would want to explore its intricacies on a deeper level.

## First 5 Minutes
When the players first start the game, they will first encounter a bold, brightly coloured but simple menu in which they can choose to adjust the settings, play, or quit. The Settings tab in the menu should showcase the game's controls, as well as allow Player 1 to change various in-game and UI elements, such as screen brightness, volume, text and image size, number of rounds per game, the inclusion or exclusion of certain weapons from the pool, amount of hazards in each arena, which arenas to include or exclude from the game, etc. Changing the settings should not take more than a few minutes, and is entirely optional, as players can simply hit play and immediately begin. Upon entering the actual game, the player will enter a lobby space, with a large central platform. In this lobby, up to 4 players can join the game. Players do not have weapons yet in the lobby. Once two or more players move onto the central platform, a countdown will begin, urging any additional players to move onto the area or be excluded from the game. No further players can join after the countdown ends. Every round begins with a construction segment, in which players get to choose a weapon from a randomised pool and attach it to their bot. This is done in order of the player with the least to most points. Once a player chooses a weapon from the set, that weapon disappears, leaving the other players to scrounge over what is left. After picking a weapon, players then select which side of the bot upon which to attach it. Each side of the bot corresponds to a specific button, and the orientation of each weapon can drastically change how that weapon is used. For example, attaching a saw to the front of the bot might make it an effective tool for ramming into opponents, but on the side, it would work more defensively as a deterrent to incoming melee attacks. Gameplay should feel clunky, yet satisfying, with a not-insignificant amount of the fun coming from the kinds of wacky shenanigans that naturally arise through the physics engine. The round ends when all but one player is left standing, and should be over fast. The entire game may even be over within those first 5 minutes. The appeal of the game, and what should keep people playing, is the drive to "get back" at other players for perceived unfair play, and to try out other weapons they didn't get to use the first time.

## **Game Flow**

Round based: Initial Selection phase -> Combat phase -> Repeat until victory

### **Selection phase**
Players take turns selecting weapons to attach to their robots from the same pool of (players+1) attachments. Players pick in reverse point order with the leading players picking last.
During the initial pick phase the order is random.


### **Arena** 
Arenas will be mostly open with scattered hazards and varying terrain. The layout will change every round.


## **Weapon Design**
Weapons breakdown into generally 2 types, passive and active, with active breaking down into multiple sections
* Passive - Passive means that there is no activation for the weapon, and its impact in game play heavily relies on how the user interacts with it, for example, a knife would be passive, there is no way to activate a knife, but if a player with a knife were to collide into a player without one, then it would do damage
* Active - An active weapon requires an activation for it to be fully utilized, this does not mean that the weapon itself has no passive effect, but that the weapon can also activate it to affect the game in another way. Take for example a buzz saw, passively it may do damage, but when activated (spinning) it will do more.
  * Spawn - The ways in which weapons activate is covered here, and mainly involves spawning something
    * Stationary - A stationary spawn does not refer to the how it move when spawned but how it spawns in relation to the player, a stationary spawn is attached to the player and so will move with them. Returning to the buzz saw example, a buzz saw would be a stationary spawn, as the hit box that it spawns will be attached and move with the player
    * Moving - Then there is the Moving spawn, which is not attached to the player, it spawns a separate object to the player that is not influenced by the player outside of regular collisions, an example would be a gun, a gun will shoot a bullet that the player character has no control over, it does not move with the player, it behavior is self dictated
      * Detonate - A part of moving is detonation, after a weapon has been activated there may be an additional activation that the weapon can perform before returning to its regular fire for example, a grapple hook would be a weapon that detonates as once shot there will be an additional activation that the hook can perform that will pull the player to where the hook is.