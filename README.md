# Ex3---Hurdle-Game-2D

## AIM:
To develop a 2D game using C# program in Unity.

## ALGORITHM:
STEP 1:

Create a 2D project in Unity.

STEP 2:

Add player, hurdles, coins, track in the frame and add the valid collider2D component.

STEP 3:

Click Assets -> Create -> # Script.

STEP 4:

Create player.cs and coinmanger.cs script and add C# code.

STEP 5:

Click canvas -> Gamemanager -> add Score and value.

STEP 6:

Drag the script to player and coin.

STEP 7:

Run the scene and display the output.

## PROGRAM:
## player code
```

using UnityEngine;

public class Player : MonoBehaviour
{
  public float speed, jumpforce;
  private Rigidbody2D rb;
  public Score cc;
  // Start is called once before the first execution of Update after the MonoBehaviour is created
  void Start()
  {
      rb = GetComponent<Rigidbody2D>();
  }

  // Update is called once per frame
  void Update()
  {
      float moveinp= Input.GetAxisRaw("Horizontal");
      transform.position += new Vector3(moveinp, 0, 0) * speed * Time.deltaTime;
      if (Input.GetKeyDown(KeyCode.Space) && Mathf.Abs(rb.linearVelocity.y) < 0.001f)
      {
          rb.AddForce(new Vector2(0, jumpforce), ForceMode2D.Impulse);
      }
  }
  private void OnTriggerEnter2D(Collider2D other)
  {
      if(other.CompareTag("Destroy"))
      {
          cc.coincount++;
          Destroy(other.gameObject);
      }
  }
}

```

## score code

```
using UnityEngine;
using UnityEngine.UI;
using System.Collections;
using System.Collections.Generic;

public class Score : MonoBehaviour
{
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    public int coincount;
    public Text value;
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        value.text = coincount.ToString();
        
    }
}

```

## OUTPUT:
<img width="1388" height="736" alt="image" src="https://github.com/user-attachments/assets/343cd7bb-52dd-4b51-8663-186b2105ee6f" />


## RESULT:
Thus 2D game using C# program in Unity is successfully developed.

