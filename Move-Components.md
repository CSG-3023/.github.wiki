# ASSIGNMENT: Unity Movement Components 

## OVERVIEW

This assignment is designed to:

- Introduce basic **movement components** in Unity  
- Provide practice with **prefabs, scripts, and physics-based movement**  
- Standardize workflow using **GitHub branches** to ensure safe experimentation  
- Encourage proper **documentation and testing habits**  

We will be using **Unity 6.2** and the **25fa-sandbox** repository for this exercise.  

---
# INSTRUCTIONS 

## 📁 PROJECT SETUP

1. **Download the Unity package** from Harvey: `MoveLesson_StarterPack.unitypackage`.  

2. In GitHub Desktop, **pull/push your `25fa-sandbox` repo** to ensure it is the latest version.  

3. Open the `sandbox-unity` project from the repo.  

4. **DELETE your existing `MoveTransform` script** to ensure everyone starts from the same point.  

5. Right-click on the **Assets** folder in the Project window, choose **Import Package > Custom Package**, and locate the downloaded `MoveLesson_StarterPack.unitypackage`.  
   - Click **Import All**.  

6. Open the scene **`Test_Move`** scene from the `Assets > Scenes > Test_Scenes` folder
   - This scene will be used to test movement components.  

7. Under the **Actors** folder in the Hierarchy window and **ensure** the:  
   - **RedCube** is enabled  
   - **BlueCube** is disabled  
   - **GreenCapsule** is disabled 

8. Select the **RedCube**:  
   - Make sure the `MoveTransform` component is attached.  
   - If missing, drag the component from the Scripts folder onto the RedCube.  
   - Click the **Overrides** dropdown in the Inspector and choose **Apply All** to save the component back to the prefab.  

9. **Save** everything and close Unity.  

10. Commit changes and **push to GitHub**.  

---

## 🔀 CREATING A NEW BRANCH

1. Make sure **Unity is closed** and all files are saved.  

2. In GitHub Desktop, under **Current Branch**, click **New Branch**.  
   - Name the branch: `feature/movement-components`  
   - This will automatically switch to the new branch.  

3. Click **Publish Branch** to push the branch to GitHub.  

> [!NOTE]  
> From this point forward, **all work should be done on this branch** to avoid breaking the main project.  

---

## COMPLETE BASIC MOVEMENT TUTORIAL

1. Open Unity and start the **Basic Movement tutorial** from [**Add Validation for Speed and Direction**](https://github.com/ProfessorAkram/unity-movement-basics/blob/main/docs/unity-basic-movement.md#add-validation-for-speed-and-direction)  

2. **While working through the tutorial:**  
   - **Update documentation comments** for each class, adding your name, date, and revision notes.  
   - **Save your scripts and test in Unity periodically** to ensure functionality is not broken.  

3. Complete the **entire tutorial**, save files, close Unity.  

4. **Commit** your changes and **Push** to GitHub.  

---

## PHYSICS VELOCITY MOVEMENT TUTORIAL

1. Before starting:  
   - Ensure you are in the **`feature/movement-components`** GitHub branch 
   - Open Unity project  and `Test_Move` scene
   - Enable **BlueCube** in the Hierarchy window  

2. Prepare `MoveRigidbody` script:  
   - Open the `MoveTransform` class and **copy all contents inside the class** (not the file itself).  
   - In Unity, create a **new class** named `MoveRigidbody`.  
     - Use the **CSG Templete** Monobehaviour script
   - Remove template methods inside the class definition.  
   - **Paste** the copied class contents into `MoveRigidbody`.  
   - **Save** the class.  

3. Assign `MoveRigidbody` to **BlueCube**:  
   - Select BlueCube in the Hierarchy window  
   - Drag the script to the Inspector or add a component manually  
   - Click **Overrides > Apply All** to save the prefab  


4. Complete the [**Unity Physics Movement**](https://github.com/ProfessorAkram/unity-movement-basics/blob/main/docs/unity-physics-velocity-movement.md) tutorial.

5. **While working through the tutorial:**  
   - Update **documentation comments** with your revisions  
   - **Save and test** in Unity periodically  

8. Commit changes and **push to GitHub**.  

> [!NOTE]  
> Always ensure you are working in the **`feature/movement-components` branch**. All commits should be descriptive, documenting the progress made in each step of the tutorials.  

--- 
## COMPLETE THE CHARACTER CONTROLLER CHALLENGE
1. Before starting:  
   - Ensure you are in the **`feature/movement-components`** GitHub branch 
   - Open Unity project  and `Test_Move` scene
   - Enable **GreenCapsule** in the Hierarchy window  
     - Add the `MoveTransform` component to this object

2. Prepare `CharacterController` script:    
   - In Unity, create a **new class** named `CharacterController`.
     - Use the **CSG Templete** Monobehaviour script  

3. Assign `CharacterController` to **GreenCapsule**:  
   - Select BlueCube in the Hierarchy window  
   - Drag the script to the Inspector or add a component manually  
   - Click **Overrides > Apply All** to save the prefab  


4. Complete the [**CHARACTER CONTROLLER CHALLENGE**](https://github.com/ProfessorAkram/Unity-Programming/blob/main/02-Transform-Movement/character-controller.md) tutorial.

5. **While working through the tutorial:**  
   - Update **documentation comments** with your revisions  
   - **Save and test** in Unity periodically  

8. Commit changes and **push to GitHub**.  


