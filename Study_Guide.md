# CSG 3023: Intro to Game Programming – Study Guide

This guide covers the essential skills and concepts you need to master for your projects and exams.  
**Reminder:** You have all resources available, but solutions must **meet the project requirements**.

---

## 1. Prefabs & Game Object Organization
- **Creating a Prefab**  
  - Drag a GameObject from the Hierarchy into the Project window.  
  - Modify and apply changes to all prefab instances.

- **Organizing GameObjects**  
  - Use empty GameObjects as parents for grouping.  
  - Name objects clearly (e.g., `Player`, `Enemy_01`, `Platform_Section`).  
  - Keep hierarchy clean for readability and performance.

---

## 2. Unity Components
- **Adding Built-in Components**  
  - **Rigidbody** → enables physics (gravity, forces).  
  - **Colliders** → detect collisions (Box, Sphere, Capsule, Mesh).  

- **Creating a Trigger**  
  - Check **“Is Trigger”** in the Collider component.

---

## 3. Scripts & Classes
- **Attaching Scripts**  
  - Drag script from the Project onto the GameObject or add it via **Add Component**.

- **Creating a New Class (C# Script)**  
  - Using the **Script Templates**
  - Name using **PascalCase** (e.g., `PlayerController`).

- **Custom Methods**  
  ```csharp
  void Jump() { /* method code here */ }
  ```

- **Inheritance**

  ```csharp
  public class Enemy : Actor { /* Enemy-specific code */ }
  ```
- Public Properties for Private Fields
  ```csharp
  private int score;
  public int Score { get { return score; } set { score = value; } }
  ```

---

## 4. Naming Conventions
- **Classes:** `PascalCase` → `PlayerController`
- **Methods:** `PascalCase` → `MoveForward()`
- **Variables:** `camelCase` → `playerHealth`

---
## 5. Commenting & XML Documentation
- **Implement Documentation Comments**
```csharp
/************************************************************
* COPYRIGHT:  Year
* PROJECT: Name of Project or Assignment
* FILE NAME: #SCRIPTNAME#.cs
* DESCRIPTION: Short Description of script.
*                   
* REVISION HISTORY:
* Date [YYYY/MM/DD] | Author | Comments
* ------------------------------------------------------------
* 2000/01/01 | Your Name | Created class
*
*
************************************************************/
 ```

- **Basic Comments**
```csharp
// Single-line comment
/* Multi-line comment */
```

- **XML Documentation**
```csharp
/// <summary>
/// Moves the player forward based on input
/// </summary>
/// <param name="speed">Movement speed</param>
public void Move(float speed) { ... }
```
---
## 6. Unity Attributes
- **Common Attributes**
  ```csharp
  [SerializeField] private int health; // editable in Inspector, private in code
  [Header("Player Stats")]
  [Tooltip("Maximum health of the player")]
  ```
---
## 7. Unity Lifecycle
Recognize the Unity lifecycle order and purpose: 
- **Awake()** - initialization, called once when object is loaded.
- **OnEnable()** – called when object becomes active.
- **Start()** – first frame initialization after Awake.
- **Update()** – called every frame.
- **FixedUpdate()** – physics updates.
- **LateUpdate()** – post-Update processing.
- **OnDisable()** – called when object is deactivated.
- **OnDestroy()** – called before object is removed.

---

## 8. Collision & Trigger Detection
- **Collisions**
  ```csharp
  void OnCollisionEnter(Collision other) { ... }
  ```
- **Triggers**
  ```csharp
   void OnTriggerEnter(Collider other) { ... }
   ```
---
## 9. Transform & Movement
- Common properties:
  ```csharp
  transform.position
  transform.forward
  ```
---
## 10. Instantiation
- **Creating Objects at Runtime**
  - Use `Instantiate()` to create copies of prefabs or objects during gameplay.
---
## 11. Math Basics

- Understand basic operations for position, rotation, and movement.
- Be familiar with the following commonly used methods and functions:  
  - `Mathf.Lerp()` – linear interpolation  
  - `Mathf.Slerp()` – spherical interpolation  
  - `Mathf.Clamp()` – restricting a value within a range  
  - `Mathf.Abs()` – absolute value  
  - `Random.Range()` – generating random numbers within a range


---

## 12. Tags & Layers
- **GameObject Tags**
  - Create new tags in **Inspector → Tag Manager**.  
  - Assign tags to GameObjects for identification.  
  ```csharp
  if (other.gameObject.CompareTag("Enemy")) { ... }
  ```

---
## 13. Debugging
- **Reading the Console**
  - Errors, warnings, and logs help identify problems.
- **Debugging Tips**
  - Use `Debug.Log()` and `Debug.LogWarning()`.
  - Check references and null objects.

---

## 14. Building & Deployment
- **Build WebGL**
  - Go to `File → Build Profiles → Web → Build and Run`.
- **Upload to itch.io**
  - Compress the build folder.
  - Upload to your project page.
  - Test the game online to ensure it works correctly.

---

## 15. Problem-Solving & Resources
- Look up **Unity Documentation** and tutorials.
- Use forums such as **Unity Forum** and **StackOverflow** for help.
- Always cross-check solutions with **project requirements** to ensure correctness.

---

## ✅ Key Takeaways
- Prefabs, hierarchy organization, and components are your foundation.
- Scripts, lifecycle, and attributes control behavior.
- Collision/trigger detection is essential for gameplay.
- Debugging and problem-solving are skills, not just steps.
- Names, comments, and documentation keep your code readable.
- Builds and deployments are part of the game cycle.
- Math and transforms tie it all together.
