# Game Design Brief

**Title:** Mission Demolition  
**Genre:** Physics-Based Action/Puzzle  
**Platform:** PC/Web  
**Target Audience:** E for Everyone  

## Game Concept

Mission Demolition is a physics-based action game where players use a slingshot to launch projectiles at castles, aiming to hit a target area to advance to the next level. The game draws inspiration from popular physics games like Angry Birds, Crossbows and Catapults, and Worms. The objective is to strategically demolish the castle structures with limited shots.

## Game Level Requirements

- **Minimum of 3 level** featuring a castle structure of different materials.
- **Heads Up Display (HUD)** that displays the number of shots taken and remaining.
- **Camera management** to track the projectile and castle.
- **Randomized cloud** positions for added variety between attempts.
- **A goal area** (green box) that must be hit to progress.
- **LineRenderer** to display the projectile's trail.
- **Menu and End Scenes** will be included in the final build.

## Game Objects

- **Slingshot:** Glows when the mouse pointer is in range and is used to launch the projectile.
- **Projectile:** Controlled by the player’s mouse drag, following the pointer while remaining within a fixed range of the slingshot.
- **Castle:** The target structure that players aim to demolish by launching projectiles.
- **Goal Area:** A green box inside the castle that must be hit to proceed to the next level.
- **Clouds:** Randomly positioned clouds to create visual variety in the background.

## Game Controls

- **Mouse Movement:** Drag and release to control the aim and fire the projectile.
- **Left Mouse Button:** Click and hold to stretch the slingshot; release to fire.
- **ESC Key:** Quits the game.

## Game Flow and Mechanics

- **Start Screen:** Includes a splash image, game title, instructions, and a start button to begin.

- **Main Gameplay:**
  - The slingshot glows when the mouse pointer hovers over it.
  - Players click and drag to aim the projectile and release to fire.
  - Projectiles follow a parabolic path based on mouse movement and slingshot tension.
  - The player’s goal is to demolish the castle and hit the goal area with limited shots (3 shots per level).
  - A white line trail is shown to indicate the projectile's previous path to assist with subsequent shots.

- **End Screen:** Displays the final score, number of shots used, and options to restart or quit.

## Game End Conditions

- The game ends when the player has used all 3 shots without hitting the goal area.
- The player wins if they hit the goal area within the shot limit, progressing to the next level.

## Sample Concept Art:

![concept-MisionDemolition](https://github.com/user-attachments/assets/5e84bf17-b9bf-44df-82cc-d7a7000a90e2)
