## Exercise 02

### Overview

For this exercise, we'll be working through the Mission Demolition physics-based game in this chapter. Before diving into the details of the game, let's apply the stages of game production to ensure that we have a clear understanding of the game requirements and deliverables. By doing so, you'll gain valuable insights into what makes a successful game project.

> [!NOTE]
> **Physics-based games** are characterized by their reliance on real-world physics principles to drive gameplay mechanics. The core focus is on using physics interactions, such as projectile motion and collision detection, to create engaging and often challenging experiences.

By following these steps, you'll be able to:

- Clearly define the goals and objectives of your game.
- Identify the key features and mechanics required for gameplay.
- Develop a plan for implementing those features and mechanics.

### 1. Concept Stage: Idea Generation

In the game production pipeline, one of the main deliverables of the Concept Stage is the game design brief. This document serves as a summary of the overall game design document, providing an overview of the key elements that need to be created and developed.

Before moving on to the Pre-Production stage, the development team should review the game design brief to ensure a clear understanding of what needs to be developed for the prototype.

---

# Game Design Brief

**Title:** Mission Demolition  
**Genre:** Physics-Based Action/Puzzle  
**Platform:** PC/Web  
**Target Audience:** E for Everyone  

## Game Concept

Mission Demolition is a physics-based action game where players use a slingshot to launch projectiles at castles, aiming to hit a target area to advance to the next level. The game draws inspiration from popular physics games like Angry Birds, Crossbows and Catapults, and Worms. The objective is to strategically demolish the castle structures with limited shots.

## Game Level Requirements

- Minimum of 1 level featuring a castle structure.
- Heads Up Display (HUD) that displays the number of shots taken and remaining.
- Camera management to track the projectile and castle.
- Randomized cloud positions for added variety between attempts.
- A goal area (green box) that must be hit to progress.
- LineRenderer to display the projectile's trail.
- Menu and End Scenes will be included in the final build.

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

--- 

### 2. Pre-Production: Planning

After reviewing the game design brief, the development team begins mapping out the core game mechanics using flow charts. Flow charts are visual diagrams that depict the sequence of steps and decisions within a system. This structured approach ensures all aspects of the game mechanics are clearly understood and integrated, providing a solid foundation for development.

Below are the flowcharts provided in the text that illustrate the mechanics for the main game objects in Mission Demolition:

- **Slingshot Interaction:** Flowchart detailing how the slingshot responds to mouse input and launches the projectile.
- **Projectile Trajectory:** Flowchart showing the projectile's path and how it interacts with the castle and goal area.
- **Level Progression:** Flowchart outlining how the game tracks shots taken, handles level transitions, and manages the HUD.

### 3. Pre-Production: Prototyping

Once we have a solid understanding of how our game will work, it's time to start building! The goal of this phase is to focus on functionality, getting the core gameplay elements working smoothly and efficiently.

As you progress through this stage, keep in mind that additional features can be added later if time permits. This might include enhanced graphics or sound effects to further enhance the gaming experience. For Mission Demolition, this might include adding aesthetic elements like the slingshot's glow or the projectile’s trail.