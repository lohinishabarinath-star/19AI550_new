# Ex.No: 10 – IMPLEMENTATION OF 3D GAME USING UNITY (ECHOTRACE)

### DATE: 07-12-2026

### REGISTER NUMBER: 212225240079

### AIM:

To develop a 3D stealth escape game named **ECHOTRACE – THE WORLD THAT REMEMBERS YOU** using Unity and C#, implementing player movement, enemy detection, hiding mechanism, keycard collection and exit unlocking using Artificial Intelligence.

### ALGORITHM:

1. Create a new 3D project in Unity.
2. Import the Low Poly Sci-Fi Laboratory 2 asset pack.
3. Design a futuristic laboratory environment using floors, walls, furniture and other objects.
4. Create the player object and attach a Character Controller.
5. Add a first-person camera to the player.
6. Implement player movement using W, A, S and D keys.
7. Create a security robot and configure its movement, patrol range and detection range.
8. Implement enemy patrolling and chasing behaviour using AI logic.
9. Calculate the distance between the player and the security robot.
10. If the player enters the detection range, make the robot chase the player.
11. Create a hiding spot using a trigger collider.
12. When the player enters the hiding spot, stop the robot from chasing.
13. Create a cyan keycard and implement its pickup functionality.
14. Update the keycard status when the player collects it.
15. Create an exit door and check whether the keycard has been collected.
16. If the keycard is not collected, display an access-denied notification.
17. If the keycard is collected, unlock the exit and display the mission-completed notification.
18. Create a Game HUD using Canvas and TextMeshPro.
19. Test all game functionalities and save the project.

### PROGRAM:

**1. PlayerMovement.cs**

```csharp

using UnityEngine;

[RequireComponent(typeof(CharacterController))]
public class PlayerMovement : MonoBehaviour
{
    public Transform playerCamera;
    public float speed = 5f;
    public float mouseSensitivity = 2f;

    private CharacterController controller;
    private float cameraPitch;

    void Start()
    {
        controller = GetComponent<CharacterController>();
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
    }

    void Update()
    {
        float x = Input.GetAxis("Horizontal");
        float z = Input.GetAxis("Vertical");

        Vector3 move = transform.right * x + transform.forward * z;
        controller.SimpleMove(move * speed);

        float mouseX = Input.GetAxis("Mouse X") * mouseSensitivity;
        float mouseY = Input.GetAxis("Mouse Y") * mouseSensitivity;

        cameraPitch = Mathf.Clamp(cameraPitch - mouseY, -80f, 80f);
        playerCamera.localRotation = Quaternion.Euler(cameraPitch, 0f, 0f);

        transform.Rotate(Vector3.up * mouseX);
    }
}

```

**2. SecurityRobotAI.cs**

```csharp
using UnityEngine;

public class SecurityRobotAI : MonoBehaviour
{
    public Transform player;
    public HidingSpotScript hidingSpot;

    public float speed = 2f;
    public float detectionRange = 8f;
    public float patrolRange = 3f;

    private Vector3 startPosition;
    private Vector3 patrolTarget;

    void Start()
    {
        startPosition = transform.position;
        patrolTarget = startPosition +
                       Vector3.right * patrolRange;
    }

    void Update()
    {
        if (player == null) return;

        float distance = Vector3.Distance(
            transform.position, player.position);

        bool isHiding = hidingSpot != null &&
                        hidingSpot.playerIsHiding;

        Vector3 target;

        if (distance <= detectionRange && !isHiding)
        {
            target = player.position;
        }
        else
        {
            target = patrolTarget;

            if (Vector3.Distance(
                transform.position, patrolTarget) < 0.5f)
            {
                patrolTarget = patrolTarget == startPosition
                    ? startPosition +
                      Vector3.right * patrolRange
                    : startPosition;
            }
        }

        Vector3 direction = target - transform.position;
        direction.y = 0;

        if (direction.sqrMagnitude > 0.01f)
        {
            transform.rotation =
                Quaternion.LookRotation(direction);

            transform.position += direction.normalized *
                                  speed * Time.deltaTime;
        }
    }
}
```

**3. HidingSpotScript.cs**

```csharp
using UnityEngine;

public class HidingSpotScript : MonoBehaviour
{
    public bool playerIsHiding = false;

    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            playerIsHiding = true;
            Debug.Log("Player is hiding!");
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            playerIsHiding = false;
            Debug.Log("Player left hiding spot!");
        }
    }
}
```

**4. KeycardPickup.cs**

```csharp
using UnityEngine;
using TMPro;

public class KeycardPickup : MonoBehaviour
{
    public static bool hasKeycard = false;

    public TMP_Text keycardStatusText;

    void Start()
    {
        hasKeycard = false;
        keycardStatusText.text =
            "KEYCARD: NOT COLLECTED";
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            hasKeycard = true;

            GameNotification.Instance.ShowMessage(
                "KEYCARD COLLECTED! EXIT UNLOCKED!");

            keycardStatusText.text =
                "KEYCARD: COLLECTED";

            gameObject.SetActive(false);
        }
    }
}
```

**5. ExitDoorScript.cs**

```csharp
using UnityEngine;

public class ExitDoorScript : MonoBehaviour
{
    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            if (KeycardPickup.hasKeycard)
            {
                GameNotification.Instance.ShowMessage(
                    "MISSION COMPLETED! YOU ESCAPED!");

                gameObject.SetActive(false);
            }
            else
            {
                GameNotification.Instance.ShowMessage(
                    "ACCESS DENIED! FIND THE KEYCARD!");
            }
        }
    }
}
```

**6. GameNotification.cs**

```csharp
using UnityEngine;
using TMPro;

public class GameNotification : MonoBehaviour
{
    public static GameNotification Instance;

    public TMP_Text notificationText;

    void Awake()
    {
        Instance = this;
        notificationText.text = "";
    }

    public void ShowMessage(string message)
    {
        notificationText.text = message;
    }
}
```
### OUTPUT IMAGES:
<img width="1912" height="1020" alt="image" src="https://github.com/user-attachments/assets/bd873338-dcbf-498f-8173-e4f592f718f2" />

<img width="1507" height="771" alt="image" src="https://github.com/user-attachments/assets/40eba196-4eec-4850-b0ef-b95dc6aff4d5" />

<img width="1127" height="658" alt="image" src="https://github.com/user-attachments/assets/2d227125-7bbd-4ec2-9bee-25497d9e304f" />

<img width="907" height="578" alt="image" src="https://github.com/user-attachments/assets/989bb3dd-3f2b-4d28-849c-1514ee896867" />

<img width="917" height="501" alt="image" src="https://github.com/user-attachments/assets/02b34086-82dc-4995-95d1-8008d2c24aff" />

<img width="1137" height="702" alt="image" src="https://github.com/user-attachments/assets/dfe8eb69-6073-4509-8c04-f7a3c9d6c1bb" />

### OUTPUT OBSERVATION:

The following outputs were obtained:

1. A futuristic 3D laboratory environment is displayed.
2. The player moves through the laboratory using WASD keys.
3. The security robot patrols and chases the player when detected.
4. The player can hide from the security robot using the hiding spot.
5. The player can collect the cyan keycard.
6. The keycard status changes from NOT COLLECTED to COLLECTED.
7. The exit displays ACCESS DENIED when the keycard is not collected.
8. After collecting the keycard, the exit becomes accessible.
9. The game displays MISSION COMPLETED! YOU ESCAPED! after successful escape.

### RESULT:

Thus, the 3D stealth escape game **ECHOTRACE – THE WORLD THAT REMEMBERS YOU** was successfully developed using Unity and C#, adopting **Rule-Based Artificial Intelligence (AI)** technology for enemy patrolling, player detection and chasing behaviour.
