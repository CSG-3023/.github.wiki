# 📋 RUBRIC: Game Design Challenges 

### 1. Game Functionality:  
_Evaluates whether the systems, inputs, and logic work together correctly to create a playable and consistent experience._

#### Example Evidence                                                                                                                                                              
- Player can move and interact as intended without bugs
- Scoring and win/loss conditions trigger correctly
- No actions or inputs cause the game to freeze or crash
- Game state transitions occur as expected (menu → gameplay → results)
- Timers, cooldowns, or counters update correctly and consistently
- Collision, physics, or other system mechanics behave as designed

#

### 1.1 Code Quality: 
_Evaluates the readability, structure, and maintainability of the code, including adherence to modular design and clear separation of responsibilities (SRP)._
- Methods clearly responsible for a single task (SRP)  <br> - No nested if-statements beyond 2 levels
- Update loops or functions not cluttered with multiple unrelated tasks
- Separate methods for calculations or comparisons that return conditions
- Clear naming: nouns for classes, verbs for methods, questions for bools
- Encapsulation enforced (majority of variables private)
- Serialized fields with tooltips used for inspector-visible fields |












| Area                                      | Description                                                                                                                                                 | Example Evidence                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Game Functionality**                    | Evaluates whether the systems, inputs, and logic work together correctly to create a playable and consistent experience.                                    | - Player can move and interact as intended without bugs  <br> - Scoring and win/loss conditions trigger correctly  <br> - No actions or inputs cause the game to freeze or crash  <br> - Game state transitions occur as expected (menu → gameplay → results)  <br> - Timers, cooldowns, or counters update correctly and consistently  <br> - Collision, physics, or other system mechanics behave as designed                                                                              |
| **Code Quality**                          | Evaluates the readability, structure, and maintainability of the code, including adherence to modular design and clear separation of responsibilities (SRP). | - Methods clearly responsible for a single task (SRP)  <br> - No nested if-statements beyond 2 levels  <br> - Update loops or functions not cluttered with multiple unrelated tasks  <br> - Separate methods for calculations or comparisons that return conditions  <br> - Clear naming: nouns for classes, verbs for methods, questions for bools  <br> - Encapsulation enforced (majority of variables private)  <br> - Serialized fields with tooltips used for inspector-visible fields |
| **Documentation & Commenting**            | Code includes helpful inline comments and/or a brief readme explaining systems, setup, and dependencies.                                                    | - Documentation comments at the top of each file/class  <br> - All methods include `<summary>` and `<param>` tags when applicable  <br> - Serialized fields include tooltips in the editor  <br> - Comments for calculations, comparisons, or non-obvious logic                                                                                                                                                                                                                              |
| **Version Control**                       | Git or similar system used properly, with meaningful commit messages and logical commit history.                                                            | - Regular commits with descriptive messages (“Added scoring system” vs. “stuff”)  <br> - Separate branches for each feature or task *(e.g., `feature/player-controller`, `feature/movable-objects`, `feature/puzzle-logic`)*  <br> - Merge completed feature branches into the **main branch** after testing and review. <br> - Commit history shows logical progression of work and incremental changes  <br> - Use of tags, pull requests, or issue linking if applicable                  |
| **Implementation of Required Features** | All required elements of the assignment (specific systems, mechanics, or features) are implemented as described.                                            | [See Project Brief](Home)                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Build / Deployment**                  | Game builds successfully and runs in the target environment (e.g., Unity WebGL, PC, Itch.io, etc.).                                                         | - Playable build submitted (preferably as a web build)  <br> - Game uploaded to Itch.io and functions correctly in the browser  <br> - Itch.io page includes a clear and accurate description of the game  <br> - Thumbnail or cover image included on the Itch.io page  <br> - All required assets included and loading correctly                                                                                                                                                           | 
|                                           |                                                                                                             |           |
| **Game Mechanics**                        | The construct of all formal elements—predominantly the rules and procedures—intended to produce enjoyable gameplay.                                         | - Rules and procedures implemented as specified in the design document  <br> - Game loop clearly defined with player actions producing feedback and system responses  <br> - State machines or conditional logic enforce the rules consistently  <br> - Goals, win/loss conditions, and scoring systems operate according to design  <br> - Any required constraints, limitations, or resources are properly enforced                                                                        |
| **Gameplay Experience**                   | All player experiences, primarily the challenges, choices, and consequences that the player faces within the game.                                          | - Playtest feedback demonstrates that challenges, choices, and consequences were implemented as intended  <br> - Player actions lead to meaningful outcomes aligned with design goals  <br> - Game pacing, difficulty, and reward structure provide an engaging experience  <br> - Emergent behaviors or unexpected strategies enhance rather than break the experience  <br> - Feedback from multiple players shows the experience is understandable and motivating                         |

