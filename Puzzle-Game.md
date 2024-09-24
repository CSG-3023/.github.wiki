# Game Design Challenge : Puzzle Game :jigsaw:

In this assignment, you will design and develop a puzzle game that challenges players to solve non-combat events or a series of tasks to progress through levels. Your game should include two playable levels, a start scene, and an end scene, and it should take approximately 10 to 20 minutes to complete. Puzzles should require critical thinking and problem-solving, providing players with a satisfying sense of achievement upon completion.

### ASSIGNMENT CRITERIA

- **Puzzle Definition:** The game should feature puzzles that require players to complete tasks or actions to progress. Puzzles should not be combat-based.
- **Game Structure:** The game must include:
  - **Two Playable Levels:** Each level should present unique challenges.
  - **Start Scene:** Introduce the game concept and mechanics.
  - **End Scene:** Provide a satisfying conclusion to the game.
- **Art Assets:** You are allowed to use art assets that were not made in Unity. Import these assets to enhance your game's visual appeal.

### TIPS FOR CREATING PUZZLES

- **Simplicity:** Design puzzles that are easy to understand, with clear rules and controls.
- **Pattern Recognition:** Ensure that patterns within the puzzle are evident so players can identify the necessary steps to solve it. Consider using colors, shapes, and common object functions.
- **Navigation:** Implement a good user interface (UI) to facilitate smooth gameplay and puzzle navigation.
- **Reward:** Include mechanisms that allow players to improve their skills through repeated encounters with the puzzles.
- **No Mazes:** Avoid using mazes as they often lead to complications, especially in 3D environments. Think creatively about your puzzle design beyond traditional maze concepts.

### REQUIRED GAME MECHANICS

Your game must incorporate the following elements from your prior learning:

- **Using Input Axes:** Smoothly move the player character for navigating the puzzles.
- **Using Invoke():** Call a function after a specified delay to implement timed mechanics in your puzzles.
- **Time-Based Movement of GameObjects:** Consider timing elements that affect puzzle completion.
- **Randomizing Movement of GameObjects:** Introduce unpredictability in puzzles, such as moving platforms or characters.
- **Using a Timer to Track Best Time:** Implement a timer that tracks how long it takes for players to solve each puzzle. Display the best times on the screen, encouraging players to improve.
- **Working with Prefabs and Nested Prefabs:** Create reusable components for puzzle elements.
- **Using the LineRenderer Component:** Design trails for moving objects or visual indicators for puzzle solutions.
- **Converting a Collider to a Trigger:** Use triggers to sense player interactions with puzzle elements.
- **Using PlayerPrefs to Track Best Times:** Save the player's best completion times across multiple sessions.
- **Using Physics Layers:** Specify interactions between different GameObjects.
- **Using LateUpdate():** Control player movement limits in response to puzzle dynamics.
- **Spawning Obstacles at Random Positions:** Introduce non-combat challenges (like obstacles) to keep the player engaged.
- **Implementing a Start and End Screen with GUI Buttons:** Create a user interface with buttons for navigating the game, controlled by a menu manager.

# PROJECT STAGES & DELIVERABLES

This project will be completed in stages, each with its own required deliverable to ensure steady progress and iterative refinement. The stages and their associated deliverables are as follows:

## 1. Concept Stage: Idea Generation 💡

The first step in the game production pipeline is brainstorming and refining your game concept. During this stage, you will create a **game design brief** that serves as a roadmap for your puzzle game. This brief will summarize your overall design and highlight the essential elements that will be developed. It will help align the vision of the game among team members, ensuring clear communication and focus throughout the development process.

### Brainstorming Your Game

Begin by brainstorming ideas for your puzzle game. Consider the following guiding questions to help define your game’s concept:

- **What types of puzzles** will engage players and provide a meaningful challenge?
- **Who is the target audience** for this game? Who is the ideal player, and what will appeal to them?
- **What is the main objective** of your game? What actions must players take to succeed?
- **What are the win conditions**? How does a player achieve success and complete the game?

>[!TIP]
> Consider creating a **player persona** for your target audience. This optional step can help narrow the scope of your game by identifying who you're designing for. A player persona provides insight into the preferences, motivations, and behaviors of your ideal player.

### Focusing Your Game's Mechanics

To keep your design focused, **narrow your game down to one primary mechanic** (e.g., collecting items, moving objects, pattern recognition, etc.). Limiting your puzzle to a single core mechanic will help you create a more cohesive and manageable game.

### Creating the Game Design Brief

Once you've brainstormed and refined your concept, you will create a **game design brief** for the game. This is the first key deliverable, and it is due **4 weeks before the final game submission**. Your instructor will review your brief and provide feedback to ensure that the game's concept fits within the scope of the assignment.

The **game design brief** should be written as a **wiki page** on your project repository. Use the provided template and follow the instructions for creating a wiki page, which can be found on another page in your course materials.

**Deliverable:** A completed game design brief that outlines your game’s concept, core mechanic, target player, and objectives. This brief will serve as the foundation for the rest of your project.

### 2. Pre-Production: Planning 📋

   After reviewing the game design brief, the development team begins mapping out the core mechanics of your puzzle game using flow charts. Flow charts are visual diagrams that depict the sequence of steps and decisions within the puzzle-solving process. This structured approach ensures all aspects of the game mechanics are clearly understood and integrated, providing a solid foundation for development.

   Below are the flowcharts to illustrate the mechanics for the main puzzle elements in your game:
- **Puzzle Flowchart:** Visualize how players interact with puzzles.
   - **Obstacle Flowchart:** Map out how obstacles will be introduced and their effects on gameplay.
   - **Feedback Flowchart:** Outline how the game will provide feedback to players during puzzles.

### 3. Pre-Production: Prototyping 📐

   Once you have a solid understanding of how your puzzle game will work, it's time to start building! The goal of this phase is to focus on functionality, getting the core gameplay elements working smoothly and efficiently. Ensure that your game includes the following:

   - **Game Format:** The game must be designed in a 16:9 aspect ratio for optimal viewing.
   - **Export:** The game must be exported as a WebGL build.
   - **Two Playable Levels:** Each level should present unique puzzles that require different problem-solving approaches.
   - **Start Scene:** Introduce the game concept, mechanics, and how to play the puzzles.
   - **End Scene:** Provide a satisfying conclusion and possibly a summary of the player’s performance.

   Implement the required mechanics as listed previously.

### 4. pre-Production: Test Build

   After testing your puzzle game in the editor to ensure that everything works as intended, it’s time to create a test build of the project.

   - **Export your game as a WebGL build.**
     - Create a new Build folder in your GitHub project folder and set this folder as the build location.
     - Zip the contents of the Build folder (do not zip the folder itself).
