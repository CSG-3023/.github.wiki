## Module Exercise 01

### Exercise Overview
For this exercise, we'll be working through the Apple Picker collection game in chapter 29. Before diving into the details of the game, let's apply the stages of game production to ensure that we have a clear understanding of the game requirements and deliverables. By doing so, you'll gain valuable insights into what makes a successful game project.

> [!NOTE]
> The **Collection Games** are less a game genre and more of a game objective. The core mechanics revolve around the act of collecting. Collection objectives can also appear as mini-games or sub-objectives within larger games, often motivating players to set personal goals for gathering rare items.

**By following these steps, you'll be able to:**
- Clearly define the goals and objectives of your game.
- Identify the key features and mechanics required for gameplay.
- Develop a plan for implementing those features and mechanics.

### 1. Concept Stage: Idea Generation
In the game production pipeline, one of the main deliverables of the Concept Stage is the **game design brief**. This document serves as a summary of the overall game design document, providing an overview of the key elements that need to be created and developed.

Before moving on to the Pre-Production stage, the development team should review the game design brief to ensure a clear understanding of what needs to be developed for the prototype.

---
# Game Design Brief
## Overview
**Title:** Apple Picker

**Genre:** Action / Collection

**Platform:** PC/Web

**Target Audience:** E for Everyone

## Game Concept:
Apple Picker is a 2D action game where players control a basket to catch falling apples from a moving apple tree. The objective is to catch as many apples as possible before any apple falls off the screen. This game is a simplified version of the classic *Kaboom!*, featuring a single endless level and a limited number of baskets.

## Game Level Requirements:
- Minimum of 1 game level.
- Heads Up Display (HUD) that displays both high and current scores.
- Menu and End Scene will also be included in the final game build.
- Golden Apple: a special collectible that is worth 200 points.
- Good Flow: levels have a logical progression and follow an s-curve challenge flow.

## Game Objects:
- **Baskets**: Controlled by the player using mouse movements, these catch falling apples and contribute to the player’s score.
- **Apples**: Dropped from the apple tree, they fall straight down. Apples that fall off the screen cause all other apples to disappear and result in losing a basket.
- **AppleTree**: Moves left and right randomly while dropping apples at regular intervals.

## Game Controls:
- **Mouse Movement**: Controls the horizontal movement of the baskets.
- **ESC Key**: Quits the game.

## Game Flow and Mechanics:

1. **Start Screen**: 
   - Features a splash image, instructions, and a start button to begin the game.

2. **Main Gameplay**:
   - The apple tree randomly moves left and right, and drops apples at regular intervals.
   - The player moves the baskets left and right with the mouse to catch the falling apples.
   - Each apple caught increases the player's score.
   - If an apple falls past the bottom of the screen, all apples currently on the screen disappear, and one basket is lost.
   - The player has three baskets. When all are lost, the game transitions to the end screen.

3. **End Screen**: 
   - Displays the final score, high score, and options to play again or quit.

## Game End Conditions:

The game ends when the player loses all three baskets.

## Sample Concept Art:
![Concept art for ApplePicker](https://github.com/user-attachments/assets/7c55e6d7-4689-40f9-b380-848159396dbe)

---

### 2. Pre-Production: Planning

After reviewing the game design brief, the development team begins mapping out the core game mechanics using flow charts. **Flow charts** are visual diagrams that depict the sequence of steps and decisions within a system. This structured approach ensures all aspects of the game mechanics are clearly understood and integrated, providing a solid foundation for development.

Below are the flowcharts provided in the text that illustrate the mechanics for the main game objects in our game. 

| **Basket** | **Apple** | **Apple Tree** |
|--------|-------|------------|
|<img src="https://github.com/user-attachments/assets/ef5d8843-2028-4f59-8ea0-f2f5ddd3eac8" width="65%" height="65%" alt="Basket Flowchart"/>|         <img src="https://github.com/user-attachments/assets/8b4ecc1e-87da-4656-9134-4d11a990e300" width="65%" height="65%" alt="Apple Flowchart"/> | <img src="https://github.com/user-attachments/assets/94cb0101-f6d4-4860-a0d8-754725fc7d8b" width="50%" height="50%" alt="Apple Flowchart"/>|

### 3. Pre-Production: Prototyping

Once we have a solid understanding of how our game will work, it's time to start building! The goal of this phase is to focus on functionality, getting the core gameplay elements working smoothly and efficiently.

As you progress through this stage, keep in mind that additional features can be added later if time permits. This might include enhanced graphics or sound effects to further enhance the gaming experience.

> [!IMPORTANT]
> Before starting this project read through the [**ASSIGNMENT GUIDELINES**](https://github.com/csg-utulsa/.github/wiki/ASSIGNMENT-GUIDELINES).

