# Game Design Challenge: Arcade Shooter Game :joystick:

Design and develop a classic arcade-style shooter that focuses on s**hooting as the core mechanic**. Players must navigate through levels by overcoming obstacles or interacting with elements in the environment using the shooting mechanic. The game should include more than two levels, each offering new challenges and increasing difficulty.

### ASSIGNMENT CRITERIA

- **Shooter Definition:** The game should feature ranged projectiles or abilities that allow players to interact with the environment, spawned objects, and other challenges.
- **Game Structure:** The game must include:
  - **Three Playable Levels:** Each level should be progressively more challenging
  - **Start Scene:** Introduce the game concept and mechanics.
  - **End Scene:** Provide a satisfying conclusion to the game.
- **Art Assets:** You are allowed to use art assets that were not made in Unity. Import these assets to enhance your game's visual appeal.

### Theme & Core Mechanics
- **Shooting mechanics do not have to involve violence**
  - Example: You are an animal trainer capturing magical creatures.
     - Use beams of energy to catch and guide them to a sanctuary.
     - Shooting is used to interact with creatures and solve puzzles, not for combat.
- **Extras**: Consider incorporating additional gameplay elements such as: 
    - Avoiding obstacles
    - Collecting power-ups
    - Timing-based challenges

### REQUIRED GAME MECHANICS

Your game must incorporate the following elements from your prior learning:
- **Player Controls:**
  - **Using Input Axes**: Smoothly move the player character using the mouse or arrow keys.
  - **Using Vector Math**: Implement projectile firing or object movement based on player input direction.

- **Timed Events:**
  - **Using Invoke()**: Create timed actions (e.g., spawning power-ups or obstacles) by calling functions after a specified delay.
  - **Time-Based Movement of GameObjects**: Integrate moving platforms or timed obstacles to enhance gameplay dynamics.

- **Randomization:**
  - **Randomize Object Movement**: Introduce variability by randomizing the movement or spawning positions of game elements like power-ups or obstacles.

- **Score Tracking:**
  - **Display Scores**: Show the player's score and high score on-screen to encourage competition.
  - **Using PlayerPrefs**: Track and save high scores across sessions for replayability.

- **Collision Handling:**
  - **Using Physics Layers**: Define interactions between different GameObjects (e.g., bullets, obstacles) using Physics Layers.
  - **Trigger Colliders**: Convert colliders to triggers for sensing interactions, level completion, or progress.

- **Prefabs:**
  - **Working with Prefabs**: Create reusable components (e.g., bullets, enemies) using prefabs and nested prefabs for flexibility.

- **Visual Elements:**
  - **Using the LineRenderer Component**: Create visual trails for projectiles or indicators for gameplay elements.
  - **Setting Texture Coordinates**: Display specific parts of images for UI elements (e.g., health bars, indicators).
  - **Custom Resolution Settings**: Set custom resolutions for the game pane to improve player experience.

- **Level Progression:**
  - **Tracking Level Progression**: Implement systems to track and manage player progression across multiple levels.
  - **Using LateUpdate()**: Limit player movement within defined boundaries using LateUpdate() to respond to game dynamics.
  - **Spawning Obstacles**: Randomly spawn obstacles at intervals to maintain challenge levels.
  - **Detecting Level Completion**: Use colliders converted to triggers for detecting level completion or transitions.

- **Data Handling:**
  - **Using Enums**: Create Enums for categorizing game states (e.g., player states, level types)
  - **Use ScriptableObjects**: Create ScriptableObjects for managing configurable game data (e.g., enemy stats, level configurations).
  - **Parsing JSON Data (Optional)**: Load player or level data dynamically by parsing JSON data files for advanced game features.

- **User Interface:**
  - **Create a HUD (Heads Up Display)** that will display useful information to the player. 
  - **Implementing a Start and End Screen with GUI Buttons:** Create a user interface with buttons for navigating the game, controlled by a menu manager.

## :bangbang: DELIVERABLES
This project will be completed in stages, each with its **own required deliverable** to ensure steady progress and iterative refinement. The deliverables include: 
- **Game Design Brief**
- **Gameplay Flowchart**
- **Game Prototype**

Details on each of the deliverables are outlined in the stages below, look for the :star: for specific details.

---

## 1. Concept Stage: Idea Generation 💡

The first step in the game production pipeline is brainstorming and refining your game concept. During this stage, you will create a **game design brief** that serves as a roadmap for your arcade shooter game. This brief will summarize your overall design and highlight the essential elements that will be developed. It will help align the vision of the game among team members, ensuring clear communication and focus throughout the development process.

### A. Brainstorming Your Game

Begin by brainstorming ideas for your arcade shooter game. Consider the following guiding questions to help define your game’s concept:
- **Who is the target audience** for this game? Who is the ideal player, and what elements will engage them?
- **What creative themes or narratives** can you explore that incorporate the shooting mechanic?
- **What is the main objective** of your game? What actions must players take to succeed?
- **How will entities (such as targets, obstacles, or characters) spawn and interact with the player?** What behaviors will they exhibit, and how will players use the shooting mechanic to respond?
- **What are the win conditions?** How does a player achieve success and complete the game?
- **What additional gameplay elements** (such as power-ups, obstacles, or collectibles) can you include to enhance the player experience?

>[!TIP]
> Consider creating a **player persona** for your target audience. This optional step can help narrow the scope of your game by identifying who you're designing for. A player persona provides insight into the preferences, motivations, and behaviors of your ideal player.

#### Focusing Your Game's Mechanics
To keep your design focused, **ensure that your shooting mechanic is well-developed and functions as the core gameplay element**. Once you've established a solid foundation, you can consider adding additional mechanics (e.g., avoiding obstacles, collecting items, or activating switches) to enhance the gameplay. Keeping the focus on shooting will help you create a more cohesive and manageable game while allowing for creative expansions.

### :star: B. Creating the Game Design Brief
1. **Brainstorm and Refine Your Concept**
   - Generate and refine ideas for your game to establish a clear concept.
2. **Develop Your Game Design Brief as a Wiki Page**
   - Complete a [**game design brief using the following template**](https://github.com/csg-utulsa/.github/wiki/Game-Brief-Template)
   - Write this brief as a [**wiki page**](https://github.com/csg-utulsa/.github/wiki/Github-Wikis) in your project repository. [**See wiki instructions here**](https://github.com/csg-utulsa/.github/wiki/Github-Wikis). 
3. **Submit for Review**
   - The **game design brief is due 4 weeks** before the final game prototype
   - Your instructor will review the brief and provide feedback to **ensure that your game concept aligns with the assignment's scope**.
4. **Reference the Game Design Brief**
   - Use the completed game design brief as a roadmap, guiding every aspect of your development process. 
   - It should inform your decisions and help ensure consistency as you move forward.

## 2. Pre-Production: Planning 📋
After reviewing the game design brief, the development team begins mapping out the core mechanics of your game using flow charts. Flow charts are visual diagrams that depict the sequence of steps and decisions within the game process. This structured approach ensures all aspects of the game mechanics are clearly understood and integrated, providing a solid foundation for development.

### :star: A. Creating the Main Gameplay Flowcharts
1. **Outline the Core Gameplay Mechanics**
     - **Identify Core Shooting Mechanic**
         - Define how the shooting system works, including how the player fires projectiles and interacts with the environment or obstacles.
         - Include how player controls (movement and firing) are integrated into gameplay.
     - **Spawn and Interaction Flow**
         - Outline the logic for spawning enemies or obstacles.
         - Show how objects will interact with the player and how the player can overcome them through shooting or evasion.
     - **Timed Events and Randomization**
         - Consider how timed events (e.g., waves of enemies or power-ups) are triggered.
         - Integrate random elements to ensure variety, such as randomly spawning obstacles or power-ups.
     - **Progression and Level Structure**
         - Show how the player progresses through levels, including level transitions and difficulty scaling.
         - Plan for tracking player progress, score, and game state (e.g., winning or losing conditions).
     - **User Interface and Feedback**
         - Highlight how feedback is given to the player, such as score display, health, and level progress.
         - Include any start/end screens and the flow for navigating through menus.

2. **Use Draw.io for Flowchart Creation**
   - Use [**draw.io**](https://www.draw.io/) to create visual flowcharts that represent your puzzle game’s mechanics.
   - Ensure the flowcharts are clear, simple, and represent the player's journey and puzzle-solving process.

3. **Create Key Flowcharts**
   - **Puzzle Flowchart:** Visualize how players interact with puzzles and the step-by-step progression.
   - **Obstacle Flowchart:** Map out how obstacles appear in the game, their triggers, and their effects on gameplay.
   - **Feedback Flowchart:** Outline how and when the game provides feedback (e.g., visual cues, sounds) to players during puzzles.
   
4. **Document Flowcharts in the Wiki**
   - Post your flowcharts in a dedicated [**wiki page**](https://github.com/csg-utulsa/.github/wiki/Github-Wikis)  titled **"Gameplay Flowcharts"**.
   - Include a brief description of each flowchart and how it fits into the overall game design.

5. **Use Flowcharts to Guide Development**
   - Refer to these flowcharts during the development process to ensure that the gameplay mechanics are correctly implemented.
   - Adjust the flowcharts as necessary if gameplay elements evolve during prototyping.

6. **Submit for Review**
   - The **gameplay flowchart is due 3 weeks** before the final game prototype
   - Your instructor will review the flowchart and provide feedback to **ensure that your game concept aligns with the assignment's scope**.

7. **Reference the Gameplay Flowchart**
   - Use the completed game design brief guide in the development process. 
   - It should identify classes and methods that need to be implemented. 

## 3. Pre-Production: Prototyping 📐

Once you have a solid understanding of how your puzzle game will work, it's time to start building! The goal of this phase is to focus on functionality, getting the core gameplay elements working smoothly and efficiently. Ensure that your game includes the following:

1. **Implement Required Game Mechanics**
   - These mechanics should drive core gameplay and puzzle interaction.
   - See [**required game mechanics**](Puzzle-Game#required-game-mechanics) above

1. **Design in 16:9 Aspect Ratio**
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
   - Following the [**Submitting to Itch.io**](https://github.com/csg-utulsa/.github/wiki/WebGL-Itch.io-Submission) criteria
   - Ensure that the **proper setting and requirements are met** for the itch.io submission
   - Ensure that the game page is **public**

5. Submit the following in the course LMS:
   - **GitHub URL** to the main branch.
   - **Itch.io URL** to the WebGL game.




