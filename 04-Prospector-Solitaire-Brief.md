# Game Design Brief

**Title:** Prospector Solitaire

**Genre:** Shoot 'Em Up (SHMUP) , Sci-Fi  

**Platform:** PC/Web  

**Target Audience:** E10+, suitable for ages 10 and up.

## Game Concept

Space SHMUP is a fast-paced, action-packed shoot 'em up game where players control a hero ship navigating through waves of enemies. Drawing inspiration from classics like Galaga and Ikaruga, players must avoid enemy fire and strategically use a variety of weapons and power-ups to defeat enemies. The goal is to survive as long as possible, destroying enemy ships, collecting power-ups, and managing the hero’s shields to avoid destruction.

## Game Level Requirements

- **Endless wave-based gameplay** with increasing difficulty and random enemy spawn locations.
- **Heads Up Display (HUD)** that displays player health/shields, current weapon, and score.
- **Screen-bound movement:** The player’s ship is restricted within the screen boundary for continuous engagement.
- **Dynamic background** featuring a parallax scrolling starfield for visual depth.
- **Power-up system:** Enemies drop weapon and shield power-ups that the player can collect.
- **Menu and End Scenes** will be included in the final build.

## Game Objects

- **Hero Ship:** The main character controlled by the player, equipped with shields and weapons.
- **Enemy Ships:** Four distinct enemy types, each with different attack patterns, speed, and health.
- **Weapons:** Includes Blaster, Missile Launcher, Phaser, and Spreadshot, each with unique effects.
- **Power-ups:** Dropped by enemies; includes upgrades for weapons (Blaster, Spreadshot) and shield restoration.
- **Background:** A parallax starfield that scrolls continuously, enhancing the sense of motion and space.

## Game Controls
- **Movement:** WASD or Arrow Keys for navigating the hero ship on the horizontal and vertical axes.
- **Fire Weapons:** Spacebar to shoot weapons.
- **Weapon Selection:** Power-ups change the player’s current weapon automatically upon collection.
- **ESC Key:** Pauses or exits the game.

## Game Flow and Mechanics

- **Start Screen:** Includes a splash image, game title, instructions, and a start button to begin.

- **Main Gameplay:**
  - Players control the hero ship’s movement using `WASD` or `arrow` keys while avoiding enemy fire.
  - Firing weapons by pressing the space key; players can switch between different weapons based on the power-ups collected.
  - Players must defeat waves of enemies while collecting power-ups for upgraded weapons or shields.
  - When an enemy is hit by a projectile, it **blinks red**. Once an enemy’s shields/health are depleted, it is destroyed.
  - The player’s shield depletes as they are hit by enemy fire; when the shields are gone, the ship is destroyed, ending the game.
  - The game tracks the player’s score based on the number of enemies destroyed.

- **End Screen:** Displays the final score, number of shots used, and options to restart or quit.

## Game End Conditions

- The game ends when the hero ship’s shields are completely depleted and the ship is destroyed.
- Players aim to achieve a high score by destroying as many enemies as possible before their ship is destroyed.

## Sample Concept Art:
<img src="https://github.com/user-attachments/assets/2035fb16-f948-44e0-9676-bd10a92d2ddc" width="70%" height="auto" alt="Space SHMUP Concept Art"/>
