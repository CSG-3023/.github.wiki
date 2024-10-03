# INSTRUCTIONS - Space SHMUP Exercise

## PROJECT SETUP

1. **Accept the GitHub classroom assignment** in the course LMS.

2. Using GitHub Desktop, **clone assignment repository** to begin work.

## COMPLETE CHAPTER 31-32 :orange_book:

> [!CAUTION]
> **DO NOT FOLLOW THE BOOK EXACTLY**. Read through the assignment instructions carefully before starting. Some steps and requirements have been revised or added to the original exercise in the book. You must follow the instructions provided here to complete the assignment correctly. Skipping these instructions or solely relying on the book may result in missing key details and losing points. Make sure to check all requirements to ensure your work meets the updated criteria.

### :bangbang: STARTER FILE
1. The provided **starter file includes all the components completed up to Code Listing 31.7: Enemy.cs**.
   - **Begin this exercise** by reading the _**Using Bitwise Operators with System section.Flags Enums**_ section. This section provides essential insights that will be beneficial for understanding the upcoming code.
   - Once you have finished the reading, **proceed to work on `Code Listing 31.8: BoundsCheck.cs`.** This code listing will help you implement boundaries for game objects effectively.

> [!NOTE] 
> ### Book Package
> The imported package that comes in the book has been placed inside the **`3rdParty`** folder. This folder is designated for external packages, keeps these separate from original game assets in the project. 
>

### REMEMBER :memo:
1. Subscribe and refer to the **instructor's book notes in green**, which outline the required changes and specific instructions.

2. **Apply proper organization** of assets in folders and naming conventions.

3. Use the `CSG Template > C# Script with Comments` for the base script template. 
   - Make sure to include all required script comments properly updating them throughout.


***


> [!TIP] 
> ### Pink Materials Issue
>
> The imported package that comes with the book uses materials that were not made with the **URP** render settings.
> 
>**This issue has already been resolved in the starter files**. 
>
> However, if you encounter this in any other project, use the following steps to remedy: 
> 1. Select all materials in the project
> 2. Choose `Edit` then `Rendering` > `Materials` > `Convert Selected Built-In Materials to URP`
>  <img alt="pink materials" src="https://github.com/user-attachments/assets/7eb2bb30-2fb4-4498-8fc7-78818f33176c" width="auto" height="60%">
>

*** 

## IMPLEMENT VERSION CONTROL :octocat:
> [!IMPORTANT]
> ### Starter File
> The starter file includes a few existing branches, in addition to the default `main` branch. 
>
> These additional branches include `01-art` `02-hero` and `03-enemy`. 
>
>The `main` branch is up-to-date with `03-enemy`.

4. **Create a new branch based on the `main` and name this branch `04-spawnEnemy`.**
   - Complete all pages relevant to creating spawning enemies for the prototype.
   - **Save and push commits** often using descriptive comments in the following format: `[Task Name]: [Comments include page numbers]`. 
      - For example, `"Space SHMUP Completed: [Code Listing 31.17 Hero.cs] "`.

5. **Push changes to GitHub:**
   - Test the game by running it and **verifying that all features are working correctly**.
   - Push final commits and then **merge the `04-spawnEnemy` branch back into the `main`**.

6. **Create a new branch based on the `main`, and name it `05-shooting`.**
   - Complete the rest of the chapter. **Ensure you reference the instructor notes throughout**.
   - **Save and push commits** often using descriptive comments in the following format: `[Task Name]: [Comments include page numbers]`. 
     - For example, `"Space SHMUP Completed: [Code Listing 31.20 Enemy.cs] "`.

7. **Push changes to GitHub:**
   - Test the game by running it and **verifying that all features are working correctly**.
   - Push final commits and then **merge the `05-shooting` branch back into `main`**.

> [!IMPORTANT]
> Remember to **COMMIT AND PUSH changes frequently**. Once you you have **completed a section without any errors**, go back to the `main` branch and **MERGE** the branch you were last working on into the `main` branch. This will keep the `main` branch constantly updated. 

8. Continue this process by completing the book chapter breaking each section into the following branches:
- **Chapter 31**
   - **01- art** 
   - **02-hero**
   - **03-enemy**
   - **`04-spawnEnemy`** (Start by createing this new branch) 
   - **05-shooting**
- **Chapter 32** 
   - **06-otherEnemies**
   - **07-weapons**
   - **08-damage**
   - **09-powerUps**
   - **10-complexEnemy**
   - **11-tuning**
  
> [!IMPORTANT]
> #### Update Revision History
>
> The starter file includes several scripts that have already been completed.
>
> When updating and making changes to these scripts make sure to **Update Revision History**
>
> <img alt="Revision History" src="https://github.com/user-attachments/assets/eddd62b5-b2de-4c44-9be0-ce81cc318ec2" width="70%" height="auto">
>




## CREATE A START AND END SCENE :desktop_computer:
1. **Create a new branch based on the `main` and name this branch `12-scenes`.**

2. Create a **splash scene** by creating a new scene in the `scenes` folder named `Start_SplashScreen`.

> [!NOTE]
> UI elements require a **Canvas** and **Event Listener**. Choose `Create > UI > Canvas` to add a canvas to the scene, an **Event Listener** will be auto-created when a Canvas is added to the scene.

3. **Create a `Canvas` with UI Elements**
   - Add a splash image.
   - Add a `Start` **UI button**
   - Add a `Quit` **UI button** 
   - Add text instructions

4. Create a `MenuManager` script
   - Create a `NextScene()` method to transition to the next scene
   - Create a `Quit()` method to quit the application
   - Add an `Update()` method to check if the `ESC` key is pressed
     - if true run the `Quit()` method 
   - Attach `MenuManger` to the `Canvas`

> [!TIP]
> The `MenuManger` is used to mange the transition between scenes. To manage scenes the script will require the `using UnityEngine.SceneManagement;` import. The `NextScene()` method should call `SceneManager.LoadScene("LevelName");` method. The **onClick** component on the button will need to be added to reference the **Canvas** and the NextLevel **method**.  

6. **Open `File > Build Settings…`** in Unity and add the `Start_SplashScreen` to the build settings.
   - Test the game by running it and **verifying that all features are working correctly**.
   - **Save and push commits** often using descriptive comments in the following format: `[Task Name]: [Comments include page numbers]`. 
     - For example, `"Start Screen: Added image and functional button"`.

7. Create an **end scene** by creating a new scene in the `scenes` folder named `End_GameOver`.

8. **Create a `Canvas` with UI Elements**
   - Add a splash image.
   - Add a `RePlay` **UI button**
   - Add a `Quit` **UI button**

> [!TIP]
> You can create a new Canvas, or **copy the Canvas and Event Listener from the start scene** and modify it as needed. The 'MenuManager' class can be used for both the start and end scenes; however, instead of hardcoding the level name in the script, use a `public string LevelName` variable to store the name of the level to load.

9. Update the `MenuManager` script
   - Create a method to output the `PlayerPrefs` for `GameShotsTaken` and `FewestShotsTaken` to the text boxes.
   - Create a variable to record the textbox for which they will output to, on the `End_GameOver` level.

10. **Open `File > Build Settings…`** in Unity and add the `End_GameOver` scene to the build settings.
    - Test the game by running it and **verifying that all features are working correctly**.
    - Save and push commits often using descriptive comments in the following format: `[Task Name]: [Comments include page numbers]`. 
      - For example, `"End Screen: Added Game Shots Taken"`.

11. **Push changes to GitHub:**
    - Test the game by running it and **verifying that all features are working correctly**.
    - Push final commits and then **merge the `07-scenes` branch back into the `main`**.

## ADD Additional Weapons :gun:

1. **Create a new branch based on the `main` and name this branch `13-enhancements`.**

2. Define a **new weapon type** in the `Weapon` script 
  - Define the damage-over-time behavior for the weapon:
  - Create a firing mechanic (e.g., holding down the fire button for sustained damage).
  - Adjust projectile visuals and behaviors to reflect the new weapon's behavior

3. **Open File > Build Settings…** in Unity, and ensure `Level_01` scene is added to the build settings.
   - Test the game by running it and **verifying that all features are working correctly**.
   - Save and push commits often using descriptive comments in the following format: `[Task Name]: [Comments include page numbers]`. 
     - For example, `"Enhancements: Added castles"`.

4. **Push changes to GitHub:**
    - Test the game by running it and **verifying that all features are working correctly**.
    - Push final commits and then **merge the `08-enchancements` branch back into the `main`**.

## ADD Audio Clips :sound:

1. **Create a new branch based on the `main` and name this branch `14-audio`.**

2. Open the `Level_01` scene.

3. **Import the audio clips**:
   - Import or create **two audio clips**: one for each weapon fire
   - Save the audio clips in an `Audio` folder within your project.

4. Modify the `Weapon` script 
   - Modify the `WeaponDefinition` class, add a field for the weapon's firing sound effect.
   - Modify the `Weapon` class, declare an `AudioSource` to play the weapon’s sounds.
   - Modify the `Fire()` method to trigger the sound effect when a weapon fires. 
     - Make sure to check if the sound exists before playing it.
   - Assign the appropriate sound effect to each weapon’s **fire sound clip* in the Unity Inspector. 
     - For example, you can add different sound clips for the blaster, spread, and other weapon types.

6. **Test audio**:
   - Run the game and test that the correct sound plays when the projectile hits a castle and the goal.
   - Adjust audio volume or effects if necessary for better sound quality and game experience.

7. **Open File > Build Settings…** in Unity, and ensure `Level_01` scene is added to the build settings.
   - Test the game by running it and **verifying that all features are working correctly**.
   - Save and push commits often using descriptive comments in the following format: `[Task Name]: [Comments include page numbers]`. 
     - For example, `"Audio Clips Added"`

8. **Push changes to GitHub:**
    - Test the game by running it and **verifying that all features are working correctly**.
    - Push final commits and then **merge the `14-audioClips` branch back into the `main`**.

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
> The first scene in the build list must be the game's starting scene, which in our case is `Start_SplashScreen`. This will load by default. Since scene navigation is handled dynamically by referencing scene names, the order of the remaining scenes in the build list is irrelevant. You can reorder scenes by simply dragging and dropping them. Additionally, remove any unneeded scenes from the build list to optimize performance and reduce file size.

2. Zip the contents of the `WebGLBuild` folder
   - Open `WebGLBuild` folder
   - Select all the contents of the folder, including the internal `Build` folder and other files. 
   - Zip the selected content, and name the zip using the assignment naming standards. 
     - For example if you completed the project on Sept 15th and your last name is Dent, then the zip file should be named `2024-09-15_Dent_ApplePicker.zip`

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




