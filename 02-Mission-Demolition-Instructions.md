# INSTRUCTIONS - Mission Demolition Exercise

## PROJECT SETUP

1. **Accept the GitHub classroom assignment** in the course LMS.

2. Using GitHub Desktop, **clone assignment repository** to begin work.

## COMPLETE CHAPTER 28 :orange_book:

> [!CAUTION]
> **DO NOT FOLLOW THE BOOK EXACTLY**. Read through the assignment instructions carefully before starting. Some steps and requirements have been revised or added to the original exercise in the book. You must follow the instructions provided here to complete the assignment correctly. Skipping these instructions or solely relying on the book may result in missing key details and losing points. Make sure to check all requirements to ensure your work meets the updated criteria.

1. Subscribe and refer to the **instructor's book notes in green**, which outline the required changes and specific instructions.

2. **Apply proper organization** of assets in folders and naming conventions.

3. Use the `CSG Template > C# Script with Comments` for the base script template. 
   - Make sure to include all required script comments properly updating them throughout.

## IMPLEMENT VERSION CONTROL :octocat:
4. **Create a new branch based on the `main` and name this branch `art`.**
   - Complete all pages relevant to creating art for the prototype.
   - **Save and push commits** often using descriptive comments in the following format: `[Task Name]: [Comments include page numbers]`. 
      - For example, `"Mission Demolition Creation: pages 750-760"`.

5. **Push changes to GitHub:**
   - Test the game by running it and **verifying that all features are working correctly**.
   - Push final commits and then **merge the `art` branch back into the `main`**.

6. **Create a new branch based on the `main`, and name it `coding`.**
   - Complete the rest of the chapter. **Ensure you reference the instructor notes throughout**.
   - **Save and push commits** often using descriptive comments in the following format: `[Task Name]: [Comments include page numbers]`. 
     - For example, `"Scoring and Reset ScoreCounter added pgs 664-667"`.

7. **Push changes to GitHub:**
   - Test the game by running it and **verifying that all features are working correctly**.
   - Push final commits and then **merge the `coding` branch back into `main`**.

## CREATE A START AND END SCENE :desktop_computer:
1. **Create a new branch based on the `main` and name this branch `scenes`.**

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
   - Add a textbox for `HighScore`
   - Add a textbox `Final Score`

> [!TIP]
> You can create a new Canvas, or **copy the Canvas and Event Listener from the start scene** and modify it as needed. The 'MenuManager' class can be used for both the start and end scenes; however, instead of hardcoding the level name in the script, use a `public string LevelName` variable to store the name of the level to load.

9. Modify the `ScoreCounter` script to show score on end screen
  - Create a `PlayerPrefs` key called `GameScore` to record the score for the current game. 
  - In the `Update()` method 
    - Set `PlayerPrefs` for `GameScore` equal to the `score` variable 
    - Use the `PlayerPrefs` get int method and convert it to a string for displaying the score. 

> [!TIP]
> For the recording the game score we use `PlayerPrefs` just as we did in the `HighScore` script. The set up here is less, since we do not need to do any checks, just create it and set it equal to the score value as it updates. However, we will still need to reset this value when the game is replayed. The best location to reset this value will be in the ApplePicker itself. Additionally, we will want the ApplePicker to now move to the end screen when all baskets are lost. 

10. Update the `ApplePicker` script
    - Add an `Awake()` script that resets the `PlayerPref` for `GameScore` to zero
    - Update the `SceneManager.LoadScene("Level_01");` line to now load the `End_GameOver` scene.

11. **Open `File > Build Settings…`** in Unity and add the `End_GameOver` scene to the build settings.
    - Test the game by running it and **verifying that all features are working correctly**.
    - Save and push commits often using descriptive comments in the following format: `[Task Name]: [Comments include page numbers]`. 
      - For example, `"End Screen: Added Score text"`.

12. **Push changes to GitHub:**
    - Test the game by running it and **verifying that all features are working correctly**.
    - Push final commits and then **merge the `scenes` branch back into the `main`**.

## ADD THE GOLDEN APPLE :apple:

1. **Create a new branch based on the `main` and name this branch `Enhancements`.**

2. Open the `Level_01` scene.

3. Create a golden apple prefab.
  - Start with a duplicate of `Apple` prefab and name it `GoldenApple`
  - Create a new material `M_GoldenApple` for this prefab

4. Edit the `Apple` script
   - Add a new `public int Points` field

5. Edit the `Points` value on the prefab in the editor
   - Regular apples will have 100 points.
   - Golden apples will have 200 points.

5. Edit the `Basket` script to 
   - add the apple points value on collision.

> [!TIP]
> In the Basket script, we use the `collideWith` variable to record the specific apple prefab we collide with. Since each apple has a point value property, we can access this using the dot notation. Instead of hardcoding the score increase with `scoreCounter.score += 100;`, we can now replace it with `scoreCounter.score += collideWith.points;`, allowing us to dynamically add the points associated with the specific apple,

7. Update the `AppleTree` script to drop apples
   - Create a new `public GameObject GoldenApplePrefab;` for assigning our prefab
   - Create another new `private GameObject _appleToDrop;` this will record which apple to drop. 
   - Modify the `Start()` method by setting `_appleToDrop = applePrefab`
   - Modify the `FixedUpdate()` in the `if` condition
     - Set `_appleToDrop = GoldenApplePrefab;`
   - Modify the `DropApple()` method
     - Change the instantiation to now be `_appleToDrop` 
     - Before the `invoke` call, reset the value of `_appleToDrop` to the `applePrefab`

> [!NOTE]
> There are several different methods for creating different apples and drop rates. However, in terms or rapid prototyping the method above can quickly be implemented without to much effort. Because our Apple Tree already has a chance rate for changing directions we will leverage that chance of dropping a golden apple. Once the apple is dropped we can then reset the value of the apple being dropped back to the default apple. 

8. **Open File > Build Settings…** in Unity, and ensure `Level_01` scene is added to the build settings.
   - Test the game by running it and **verifying that all features are working correctly**.
   - Save and push commits often using descriptive comments in the following format: `[Task Name]: [Comments include page numbers]`. 
     - For example, `"Enhancements: Added golden apple"`.

9. **Push changes to GitHub:**
    - Test the game by running it and **verifying that all features are working correctly**.
    - Push final commits and then **merge the `Enchancements` branch back into the `main`**.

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




