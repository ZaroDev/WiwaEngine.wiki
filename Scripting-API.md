# C# API

- [Components](#0)
- [Behaviour](#1)
- [Camera manager](#2)
- [Input](#3)
- [Math](#4)
- [Resources](#5)
- [Time](#6) 

## Components

Components are structs that can only contain variables.

### Example:

```cs
[Component]
public struct PlayerComp 
{
    public float Speed;
    public bool Grounded;
}
```

## Behaviour

Behaviours is the base class for a scriptable system.

### Methods


Called at the start of the game
```cs 
void Awake(){}
```

Called at the after ``Awake``

```cs
void Init(){}
```

Called every frame

```cs
void Update(){}
```

### Example:
```cs
[Component]
public struct PingPongComp
{
    public float speed;
    public float turnTime;
    public float turnTimer;
    public int direction;
}
class MovePingpong : Behaviour
{
    void Update()
    {
        ref Transform3D t3d = ref GetComponent<Transform3D>();
        ref PingPongComp ppc = ref GetComponent<PingPongComp>();

        ppc.turnTimer += Time.DeltaTime();

        Vector3 forward = Math.CalculateForward(ref t3d);

        if(ppc.turnTimer >= ppc.turnTime)
        {
            ppc.turnTimer = 0.0f;

            ppc.direction *= -1;
        }

        t3d.LocalPosition += forward * ppc.speed * Time.DeltaTime() * ppc.direction;
    }
}
```