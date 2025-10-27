# 💻 Code Quality Cheat Sheet
All classes should adhere to the following standards: 
- Implement C# coding standards (_[See standards](https://getcreativetoday.com/student-friendly-guide-to-game-development-script-standards/)_)
- Proper Encapsulation
- Methods follow the **Single Responsibility Principle (SRP)**
- Nested ifs ≤ 2
- Calculations separated into their own methods.

### ❌ Bad Code Example

```csharp
public class Player : MonoBehaviour
{
    public float spd = 10;
    public Vector3 dir;
    public bool move;

    void Update()
    {
        if (move)
        {
            if (spd > 0)
            {
                if (dir != Vector3.zero)
                {
                    transform.position += dir * spd * Time.deltaTime;
                }
            }
        }
    }
}

```
While the code above is technically functional, it does not implement good coding practices.

#

### ✅ Good Code Example

```csharp
public class PlayerMovement : MonoBehaviour
{
    private const float MAX_SPEED = 10f;

    [SerializeField]
    [Range(0, MAX_SPEED)]
    [Tooltip("Speed of player movement.")]
    private float _speed = 5f;

    [SerializeField]
    [Tooltip("Direction of player movement.")]
    private Vector3 _direction = Vector3.forward;

    private bool _isMoving;

    public float Speed
    {
        get => _speed;
        set => _speed = Mathf.Clamp(value, 0f, MAX_SPEED);
    }

    public Vector3 Direction
    {
        get => _direction;
        set => _direction = value.normalized;
    }

    private void Update()
    {
        if (_isMoving)
            Move();
    }

    public void Move()
    {
        transform.position += Direction * Speed * Time.deltaTime;
    }

    public void Stop() => _isMoving = false;
}
```
#### 💡 Why This Is Better
- **Single Responsibility:** Each method has a clear purpose.
- **Encapsulation:** Uses private fields with public properties for controlled access. Use `[SerializeField]` for inspector access.
- **Naming:** Descriptive and consistent (`_isMoving`, not `move`).
- **Constants & Validation:** Defines `MAX_SPEED` and clamps values to prevent invalid states.
- **Readability:** Flat structure, minimal nesting, and spacing aid comprehension.
- **Reusability:** Modular and easily extended for future features.


---

# 📝 Documentation & Commenting
The following class comments should be implemented: 
- Class **documentation comments** at the top of the class. Update each revision.
- `[SerializeField]` should use the `[Tooltip()]` attribute as a comment
- Apply comments for calculations or non-obvious logic.
- Methods should always include `<summary>` description and when applicable `<param>` comments.

### ❌ Bad Documentation Example

```csharp
// Moves a GameObject with transform.position based
using UnityEngine;

public class MoveTransform : MonoBehaviour
{

    [SerializeField]
    private Vector3 _direction = Vector3.forward; //Direction of movement

    // Moves player
    public void Move(Vector3? direction = null, float? speed = null)
    {
   
       Vector3 moveDirection = direction ?? Direction;
       float moveSpeed = speed ?? Speed;

       transform.position += _direction * _speed * Time.deltaTime;
    }
}
```

#


### ✅ Good Documentation Example

```csharp

/*******************************************************************
* COPYRIGHT:  2025
* PROJECT: Sandbox-Movement
* FILE NAME: MoveTransform.cs
* DESCRIPTION: Moves a GameObject with transform.position based
* on speed and direction.
*
* REVISION HISTORY:
* Date [YYYY/MM/DD] | Author | Comments
* -----------------------------------------------------------------
* 2025/09/18 | Stu Dent | Initial class created
* 2025/09/25 | Stu Dent | Move() method implmented
*
/******************************************************************/ 

using UnityEngine;

public class MoveTransform : MonoBehaviour
{

    [SerializeField]
    [Tooltip("Direction of movement. Will be normalized automatically to ensure consistent movement.")]
    private Vector3 _direction = Vector3.right;

    /// <summary>
    /// Moves the player in the specified direction at the current speed.
    /// </summary>
   /// <param name="direction">Optional direction override.</param>
   /// <param name="speed">Optional speed override.</param>
   public void Move(Vector3? direction = null, float? speed = null)
   {
      // Use provided values if given; otherwise, fall back to current Direction and Speed.
      Vector3 moveDirection = direction ?? Direction;
      float moveSpeed = speed ?? Speed;

      // Apply frame-rate–independent movement to the GameObject’s position
      // using the resolved direction and speed values.
      transform.position += moveDirection * moveSpeed * Time.deltaTime;

    }//end Move()

}//end MoveTransform
```
#### 💡 Why This Is Better
- **XML-style comments:** Compatible with Unity’s IntelliSense and documentation tools.
- **Explains purpose, not just action:** Describes what the method does and how to use it.
- **Tags (`<summary>`, `<param>`):** Improve clarity and professional polish.
- **Tooltips:** Provide in-Editor context for serialized fields and act as a comment in code.
- **Revision history (in header):** Tracks ownership and updates for maintainability.
