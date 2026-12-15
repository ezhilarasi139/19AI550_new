# Ex.No: 10  Implementation of 2D/3D game : Treasure Hunt – Escape the Enemy
### DATE: 15.12.2026                                                                      
### REGISTER NUMBER : 212224040088
### AIM: 
To develop a 3D Treasure Hunt game using Unity, in which the player collects golden coins while avoiding an AI-controlled enemy.
### Algorithm:
```
1. Create a new 3D project in Unity.
2. Design the game environment using a ground plane and 3D objects.
3. Create a player character using a capsule.
4. Implement player movement using C# scripts.
5. Create golden coins and place them around the island.
6. Implement coin collection using collision detection.
7. Create a GameManager to maintain and display the score.
8. Develop an AI enemy that follows the player.
9. Implement win and game-over conditions.
10. Run and test the game in Unity.
```  
### Program:
CoinCollect.cs
```

using UnityEngine;

public class CoinCollect : MonoBehaviour
{
    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            FindFirstObjectByType<GameManager>().CollectCoin();
            Destroy(gameObject);
        }
    }
}

```
PlayerMovement.cs
```

using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    public float speed = 5f;

    private Rigidbody rb;
    private float horizontal;
    private float vertical;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
    }

    void Update()
    {
        horizontal = Input.GetAxis("Horizontal");
        vertical = Input.GetAxis("Vertical");
    }

    void FixedUpdate()
    {
        Vector3 movement = new Vector3(horizontal, 0f, vertical);
        rb.MovePosition(rb.position + movement * speed * Time.fixedDeltaTime);
    }
}

```
Game Manager
```

using UnityEngine;
using TMPro;

public class GameManager : MonoBehaviour
{
    public int coinsCollected = 0;
    public int totalCoins = 5;

    public TextMeshProUGUI scoreText;

    void Start()
    {
        UpdateScore();
    }

    public void CollectCoin()
    {
        coinsCollected++;
        UpdateScore();
    }

    void UpdateScore()
    {
        scoreText.text = "Coins: " + coinsCollected + " / " + totalCoins;
    }
}

```
### Output:

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/f80e5bca-dfdb-494d-acf1-523a79552c4a" />


<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/4b1d70f4-ec59-4230-ae1c-ed9c3ab476bb" />


### Result:
Thus, the 3D Treasure Hunt game was developed successfully using Unity and adopted Artificial Intelligence (AI) technology through enemy chasing behaviour.
