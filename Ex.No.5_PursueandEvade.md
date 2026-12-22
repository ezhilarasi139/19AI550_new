# Ex.No: 5  Implementation of Steering behaviour-Pursue and Evade in Unity
### DATE:26-10-2026                                                                          
### REGISTER NUMBER : 212224040088
### AIM: 
To write a program to simulate the process of Pursue and Evade behavior in Unity using NavigationMeshAgent. 

### Algorithm:
1. Create a New Unity Project by Open the  Unity Hub and create a new 3D Project.
2. Name the project "SteeringBehaviors" and select a location. Click Create.
3.Open Unity Scene (default is SampleScene).
  In the Hierarchy, create a Plane:
  Right-click → 3D Object → Plane (this will be the ground).
  Set its Scale to (10, 1, 10) for a larger surface.
  Create three Capsule for the Player, Pursuer, and Evader:
  Rename them to "Player", "Pursuer", and "Evader".
  Set their Y Position to 0.5 (so they sit on the ground).
  Change their Material for better distinction (optional).
3. Check AI navigation in window.
 Window → AI → Navigation (opens the Navigation tab).  If it is not available then add package by name "com.unity.ai.navigation"
4. Select the Plane, go to the Navigation tab, and mark it as Navigation Static.
   Go to the Bake tab and click Bake.
   or
   Add navMeshSurface to plane and bake 
4. Add NavMeshAgent Component 
    Select Pursuer, and Evader.
    Click Add Component → Search for NavMeshAgent and add it.
    Adjust NavMeshAgent Settings:
    Player: Set Speed = 5.
    Pursuer: Set Speed = 4.
    Evader: Set Speed = 6.
5. Write a script for  Player_movement behavior and save it

6.  Attach the Script to each player,pursuer and Evader.
   Drag & Drop the Target from the Hierarchy into the "Target" field in the script component ( For pursuer and Evader).
7. Run the game 
8. Stop the program
#### playerMovement.cs
```

using System.Collections;
using System.Collections.Generic;

using UnityEngine;

public class Player_movement : MonoBehaviour
{
    public float speed = 5f;

    void Update()
    {
        float xdir = Input.GetAxis("Horizontal") * speed * Time.deltaTime;
        float zdir = Input.GetAxis("Vertical") * speed * Time.deltaTime;

        transform.position += new Vector3(xdir, 0f, zdir);
    }
}

```

#### Evader.cs
```
using UnityEngine;
using UnityEngine.AI;

public class Evader : MonoBehaviour
{
    public NavMeshAgent agent;
    public Transform target;
    public float evadespeed = 6f;
    public float evadeDistance = 5f;

    void Start()
    {
        agent = GetComponent<NavMeshAgent>();
    }

    void Update()
    {
        if (agent == null || target == null) return;

        Vector3 fleeDirection = transform.position - target.position;

        if (fleeDirection.sqrMagnitude < 0.01f)
            fleeDirection = transform.forward;

        Vector3 evadePosition =
            transform.position + fleeDirection.normalized * evadeDistance;

        agent.speed = evadespeed;
        agent.SetDestination(evadePosition);
    }
}

```

#### Purser.cs
```

using UnityEngine;
using UnityEngine.AI;

public class Pursuer : MonoBehaviour
{
    public NavMeshAgent agent;
    public Transform target;
    public float speed = 4f;
    public float predictionTime = 1f;

    void Start()
    {
        agent = GetComponent<NavMeshAgent>();
    }

    void Update()
    {
        if (agent == null || target == null) return;

        Vector3 targetVelocity = Vector3.zero;

        Player_movement playerMovement =
            target.GetComponent<Player_movement>();

        if (playerMovement != null)
        {
            float horizontal = Input.GetAxis("Horizontal");
            float vertical = Input.GetAxis("Vertical");

            targetVelocity = new Vector3(horizontal, 0f, vertical)
                             * playerMovement.speed;
        }

        Vector3 futurePosition =
            target.position + targetVelocity * predictionTime;

        agent.speed = speed;
        agent.SetDestination(futurePosition);
    }
}

```

    
### Output:

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/81751d6d-b09c-40e0-aaa1-611cfbe651e8" />









### Result:
Thus the simple pursue and evade behavior was implemented successfully.
