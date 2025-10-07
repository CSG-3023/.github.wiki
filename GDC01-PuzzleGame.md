# Game Design Challenge: Puzzle Game :jigsaw:

In this assignment, you will design and develop a puzzle game that challenges players to solve non-combat events or a series of tasks to progress through levels. Your game should include two playable levels, a start scene, and an end scene, and it should take approximately 10 to 20 minutes to complete. Puzzles should require critical thinking and problem-solving, providing players with a satisfying sense of achievement upon completion.

## ASSIGNMENT CRITERIA
### Puzzle Definition
The game should feature puzzles that require players to complete tasks or actions to progress. Puzzles should not be combat-based.

### Game Structure
- **Two Playable Levels:** Each level should introduce a distinct puzzle concept or variation.
- **Start Scene:** Introduce the game concept and mechanics.
- **End Scene:** Provide a satisfying conclusion to the game.
- **Art Assets:** You may use pre-made art assets (from online sources or personal libraries) to enhance visual presentation.

### TIPS FOR CREATING PUZZLES
- **Simplicity:** Keep rules and objectives clear. Players should immediately understand what they can and cannot do.
- **Pattern Recognition:** Use patterns, colors, or spatial relationships to give clues toward the solution.
- **Reward:** Create a sense of progress through visual feedback, sounds, or animations when players complete objectives.
- **Avoid Mazes:** Avoid using mazes as they often lead to complications, especially in 3D environments. Think creatively about your puzzle design beyond traditional maze concepts.

## ⚙️ Required Game Mechanics

Your game must include the following mechanics and components from prior lessons:

### Player Setup
- Implement a `PlayerController` using the Unity Input System (old or new).
- Use the `MovableTransform` and/or `MoveRigidbody` for modular player movement.
- Prevent the player from passing through walls or obstacles using colliders.

### Object Behaviors
- Create behavior classes (e.g., for the player, crate, barrel, or goals) to handle logic such as collisions, triggers, and state changes.
- Each behavior class should coordinate between its components and manage object-specific interactions.
- Apply the **Single Responsibility Principle** — each script should have a clear and focused purpose.

### Movable Objects
- Include objects the player can push, pull, or move within the environment.
- Assign `Rigidbody` and `Collider` components for realistic physics interactions.
- Implement the `MovableTransform` and/or `MoveRigidbody` script to handle movement logic independently from the player.

### Puzzle Mechanics
- Design at least one puzzle that requires moving objects to specific target locations.
- Use triggers or collision detection to verify puzzle completion.
- Display a clear success indicator (e.g., UI message, sound, or visual cue).

## Collision Handling
- Ensure proper collision responses for **walls, objects**, and **goal** areas.
- The player should never clip through the environment or movable objects.

## 📝 Additional Requirements

Beyond the required game mechanics, your project must follow professional coding, documentation, and project management practices. These include:

## Class and Asset Standards
- Use the **CSG script template** for creating new classes.
- Update **documentation comments** on each class to explain its purpose and usage.
- Include **proper inline comments** to clarify logic in methods.
- Name classes according to **[C# class naming conventions](https://getcreativetoday.com/naming-c-classes-conventions-patterns-and-best-practices/)**.
- Name assets (prefabs, sprites, materials, etc.) consistently using **[game asset naming guidelines](https://getcreativetoday.com/consistent-game-asset-naming-a-cross-engine-guide/)**.
- Follow the **[Unity C# coding standards](https://getcreativetoday.com/student-friendly-guide-to-game-development-script-standards/)** for readability and maintainability.

## Version Control
- Use a **Git repository** for your project.
- Create **individual branches** for each feature or major change  
  *(e.g., `feature/player-controller`, `feature/movable-objects`, `feature/puzzle-logic`)*
- Merge completed feature branches into the **main branch** after testing and review.
- Include **meaningful commit messages** describing changes clearly.

---

# 1. Pre-Production: Game Design Brief 🧾 

Before starting development, complete a **Game Design Brief** to outline your game concept.  

1. **Develop Your Game Design Brief as a Wiki Page**
   - Complete a [**game design brief using the following template**](https://github.com/csg-utulsa/.github/wiki/Game-Brief-Template)
   - Write this brief as a [**wiki page**](https://github.com/csg-utulsa/.github/wiki/Github-Wikis) in your project repository. [**See wiki instructions here**](https://github.com/csg-utulsa/.github/wiki/Github-Wikis). 
   - **[Example Game Brief](https://github.com/CSG-3023/.github/wiki/01-Apple-Picker-Brief)**

2. **Submit for Review**
   - The **game design brief is due before** the final game prototype
     - *See Harvey for Due Date*
   - Your instructor will review the brief and provide feedback to **ensure that your game concept aligns with the assignment's scope**.
---
## 2. Pre-Production: Prototyping 📐

Once you have a solid understanding of how your puzzle game will work, it's time to start building! The goal of this phase is to focus on functionality, getting the core gameplay elements working smoothly and efficiently. Ensure that your game includes the following:

1. **Implement Required Game Mechanics**
   - These mechanics should drive core gameplay and puzzle interaction.
   - See [**required game mechanics**](GDC01-PuzzleGame#%EF%B8%8F-required-game-mechanics) above

2. **Design in 16:9 Aspect Ratio**
   - Your game **must be designed in a 16:9 aspect ratio** to ensure optimal viewing across different screen sizes.

3. **Two Playable Levels**
   - Your game must have **two distinct playable levels**.
     - Each level should introduce unique puzzles or challenges that require different problem-solving approaches from the player.
     - Ensure that these levels progressively increase in difficulty or complexity, offering a variety of puzzle mechanics.

4. **Start Scene**
   - Create a **Start Scene** that introduces the player to the game, its concept, and basic controls.
     - Include instructions on how to navigate the puzzles and what the player's objectives are.

5. **End Scene**
   - Implement an **End Scene** that provides a satisfying conclusion to the game.
     - You may include a summary of the player’s performance, such as the total time taken to complete the puzzles or a completion percentage.
---

## EXPORTING WEBGL BUILD

1. **Open File > Build Settings…** in Unity
   - Ensure that the `Start_SplashScreen` scene is in the first (0) position in the build list. 
   - Choose WebGL as the platform and click `Switch Platform` to load the WebGL settings
   - Open the Build Settings and set the **resolution** to
     - Minimum of **640x385** or a Maximum of **1280x720** to ensure a 16:9 format that fits the webpage. 
   - Choose `Build and Run` to build and preview the game
     - Create a `WebGLBuild` folder to save the build files, **this should be outside the Unity project folder**
   - Test the game in the run preview, **verifying that all features are working correctly**.

> [!NOTE]
The first scene in the build list must be the game's starting scene, which in our case is `Start_SplashScreen`. This will load by default. Since scene navigation is handled dynamically by referencing scene names, the order of the remaining scenes in the build list is irrelevant. You can reorder scenes by simply dragging and dropping them. Additionally, remove any unneeded scenes from the build list to optimize performance and reduce file size.

2. Zip the contents of the `WebGLBuild` folder
   - Open `WebGLBuild` folder
   - Select all the contents of the folder, including the internal `Build` folder and other files. 
   - Zip the selected content, and name the zip using the assignment naming standards. 
     - For example, if you completed the project on Oct 15th and your last name is Dent, then the zip file should be named `2024-10-15_Dent_PuzzleGame.zip`

> [!Warning]
> Build files are typically large and not suited for GitHub. Unity’s `.gitignore` also excludes build files by default. Usually, these builds are saved elsewhere, but for this small project, we're placing the `WebGLBuild` folder in the root of the repository to keep related files together. This bypasses the ignore rule, though it’s not recommended. Additionally, when compressing for itch.io, avoid zipping the entire folder, as Windows creates an extra subfolder that itch.io won’t recognize. Instead, select the folder’s contents before zipping.

## SUBMITTING THE EXERCISE
3. **Push changes to GitHub:**
   - Test the game by running it and **verifying that all features are working correctly**.
   - Push final commits and ensure all branches have been **merged** back into `main`.

4. Upload the game to itch.io 
   - Following the [**Submitting to Itch.io**](https://sites.utulsa.edu/csg/assignments/itch-io/) criteria
   - Ensure that the **proper setting and requirements are met** for the itch.io submission
   - Ensure that the game page is **public**