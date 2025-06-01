
# Project Overview

## Game Title: Edelstein Labyrinth  
**Start Date:** January 20, 2025  

## Team Department and Team Members  
| Role        | Game Design  | Game Play   | Tester    | SFX       | Asset       |
|------------ |------------ |------------ |---------- |---------- |------------ |
| **Leader**  | Laguio      | Francisco   | Miranda   | Leuterio  | Lao         |
| **Members** | Crespo      | Bernat      | Samonte   | -         | Espinosa    |
|            | Santos      | Luceño      | Luceno    | -         | Escaret     |
|            | Palma       | Penit       | -         | -         | Burgos      |
|            | Nicolas     | Sebastian   | -         | -         | Solis       |
|            | Tacuyan     | Fernandez   | -         | -         | Quindao     |
|            | Guido       | -           | -         | -         | Adriano     |
|            | Saylon      | -           | -         | -         | Lorenzo     |
|            | Oania       | -           | -         | -         | Campos      |
|            | Romero      | -           | -         | -         |            |


---

## Game Concept  

**Edelstein Labyrinth** is a top-down action RPG where players take on the role of mages from **Edelstein Academy**, venturing into a mysterious labyrinth teeming with monsters. Seeking battle experience and magical research materials, players must survive relentless hordes of enemies using an array of powerful spells.  

As they progress, they can:  
- Enhance their abilities  
- Discover ancient relics  
- Uncover the secrets hidden within the labyrinth  

Strategic spellcasting and quick reflexes are key to survival in this ever-changing, magic-filled adventure.

---

## Development Milestones  

### Task Tracking

#### Features Implemented  
#### February 14, 2025
- **Basic Character Movement** – Half Done (prototype)  
  - The character is facing where the mouse cursor is, whereas it should be facing where the joystick is pointing.  

- **Basic Projectile** – Half Done (prototype)  
  - The basic projectile is manually shot, whereas it should be automatically fired when an enemy is nearby.  

#### February 16, 2025
- **Level 3 Map Design** - Room 1 - Room 10 Added (prototype)
#### February 17, 2025
- **Added Enemies and Sorting Layer** - Half Done (Prototype)
  - The enemies should spawn at a random location in the room rather than being present from the start.
- **Projectile** - Half Done
  - Projectile should be homing instead of directional. (Depends on the weapon)
#### March 24, 2025
- **Leveling System Added**
  - Experience (EXP) tracks progress toward leveling up. Killing mobs increases EXP, and reaching the required amount triggers a level-up.
  - **Moderate Bug Listed in Bug section**
- **Health Bar**
  - The health bar represents the player's current vitality or life. It decreases when the player takes damage and is restored through healing or other 
    means. When it reaches zero, the player typically dies or loses the game.
  - **Since the asset team has nothing to provide at the moment for the hit indicator animation, the health bar serves as the other indicator for this issue.**

#### June 1, 2025
- **Level 6 Map Design** - Room 1 - Room 10 Added

###### For Game Design
- The Togepi sprites should include a running animation.
- Some parts of the terrain, especially the elevated area, look like they can be walked on but shouldn't be. The player should stop at the edge of the elevation rather than further inside it. The current boundary should be adjusted to better align with the base of the elevated terrain.
[Terrain Image](https://github.com/user-attachments/assets/66062e41-ebf8-446e-a488-cd512feddaab)

#### Features in Progress  
### Game Design
- **Map Tiles** - In Progress  
- **Map Design** – In Progress 
- **Other Map in progress...**



### Game Play

## Bugs/Issues  
#### March 11, 2025
### Game Play
- 🟡 **Togepi Damage - Status ( Mild )** 
  - The Togepi can deal damage to the player, but there is no animation or visual indicator to show that the player has taken damage.
#### March 23, 2025
- 🟡 **Main Menu Music Overlays in Gameplay - Status ( Mild )**
  - When inside the main menu, the background music plays clearly and smoothly. However, after pressing the Play button and transitioning to Level 1, the 
    main menu music continues to play, causing an audio overlay with the in-game sounds.
#### March 24, 2025
- 🟠 **Attacks Deal Damage Even When Missing Mobs - Status ( Moderatew )**
  - When the player attacks in a certain direction, the mob takes damage even if the attack does not visually connect with it. This suggests that the 
   attack hitbox might be larger than intended or misaligned with the player's actual attack animation.
- 🟡 **MainMenu Music Overlaying To Gameplay - Status ( Mild )**
   - When inside the main menu, the background music plays clearly and smoothly. However, after pressing the Play button and transitioning to Level 1, 
     the main menu music continues to play, causing an audio overlay with the in-game sounds.
#### March 30, 2025
-  🟠 **Experience bar - Status ( Moderate )**
   - When the player reaches level 6, the experience bar follows the player's movement. When the player moves left, the experience decreases, but when 
      the player moves right, the experience increases.

#### Bug Demonstration 1:

https://github.com/user-attachments/assets/dcf063b5-c87a-4294-8118-68aa28bddce9

-   🟡 **Togepi Pass walls**
    - The togepi or mob to pass through terrain and walls where it shouldn't, causing unintended movement through obstacles.

#### Bug Demonstration 2:

https://github.com/user-attachments/assets/d115d0a9-8ced-44d9-beaf-9a2725b8c27f

### Game Design
- 🟡 **Terrain - Status ( Mild )**
  - Some parts of the terrain, especially the elevated area, look like they can be walked on but shouldn't be. The player should stop at the edge of the elevation rather than further inside it. The current boundary should be adjusted to better align with the base of the elevated terrain.

#### Bug Demonstration: 

[Terrain Image](https://github.com/user-attachments/assets/66062e41-ebf8-446e-a488-cd512feddaab)