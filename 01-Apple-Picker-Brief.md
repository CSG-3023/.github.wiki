# Game Design Brief
## Overview
**Title:** Apple Picker

**Genre:** Action / Collection

**Platform:** PC/Web

**Target Audience:** E for Everyone

## Game Concept:
Apple Picker is a 2D action game where players control a basket to catch falling apples from a moving apple tree. The objective is to catch as many apples as possible before any apple falls off the screen. This game is a simplified version of the classic *Kaboom!*, featuring a single endless level and a limited number of baskets.

## Game Level Requirements:
- **Minimum of 1 game level**.
- **Heads Up Display (HUD)** that displays both high and current scores.
- **Menu and End Scene** will also be included in the final game build.
- **Golden Apple:** a special collectible that is worth 200 points.
- **Good Flow:** levels have a logical progression and follow an s-curve challenge flow.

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