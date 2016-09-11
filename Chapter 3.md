# Chapter 3: Player versus Player

This chapter will focus on:
* Being able to use different controls for each tank
* Adding health bars and bullet collision to the Chassis class

## The Controller Class

This class will be an interface that Chassis and Cannon will use to call Greenfoot.isKeyDown(). Instead of asking directly about the specific key, the tank will ask the Controller object, for example, "is the fire button pressed?", and the controller will look up what key corresponds to that action.

Right-click and empty space in the class diagram and press *new Class...*:

![](images/new_class.png)

Name the new class **Controller** and press OK. When you open the editor, there will be some sample code there. We won't use it, so erase everything and write:

```java
import greenfoot.*;

public class Controller
{
    private String forwardKey;
    private String reverseKey;
    private String turnLeftKey;
    private String turnRightKey;

    private String cannonLeftKey;
    private String cannonRightKey;
    private String fireKey;

	...
```

These fields will store the name of the actual keys, i.e. "up", "left", "x" etc, that each action will use.

```java
	...
    public Controller(String fwd, String rev, String tl, String tr, String cl, String cr, String fire)
    {
        forwardKey = fwd;
        reverseKey = rev;
        turnLeftKey = tl;
        turnRightKey = tr;
        cannonLeftKey = cl;
        cannonRightKey = cr;
        fireKey = fire;
    }
	...
```

This constructor is a bit long, but is necessary to initialize every field. For example, we can create a controller by writing `new Controller("up", "down", "left", "right", "z", "x", "space")`.

```java
    public boolean isKeyDown(String action)
    {
        if(action.equals("forward"))
        {
            return Greenfoot.isKeyDown(forwardKey);
        }
        else if(action.equals("reverse"))
        {
            return Greenfoot.isKeyDown(reverseKey);
        }
        else if(action.equals("turn left"))
        {
            return Greenfoot.isKeyDown(turnLeftKey);
        }
        else if(action.equals("turn right"))
        {
            return Greenfoot.isKeyDown(turnRightKey);
        }
        else if(action.equals("cannon left"))
        {
            return Greenfoot.isKeyDown(cannonLeftKey);
        }
        else if(action.equals("cannon right"))
        {
            return Greenfoot.isKeyDown(cannonRightKey);
        }
        else if(action.equals("fire"))
        {
            return Greenfoot.isKeyDown(fireKey);
        }
        else
        {
            // Invalid command
            return false;
        }
    }
```

We seed to use String's `boolean equals(String)` to determine if two strings have the same content. `string1 == string2` returns true if both strings are the same **object**, but in this case we have different objects with the same **content**.

```java
public class Chassis extends Solid
{
    private int turnSpeed = 8;
    private int moveSpeed = 4;
    
    private Cannon turret;
    private Controller player;
    
    public Chassis(int playerNumber)
    {
        if(playerNumber == 1)
        {
            player = new Controller("up", "down", "left", "right", "k", "l", "/");
        }
        else
        {
            player = new Controller("w", "s", "a", "d", "f", "g", "c");
        }
        
        turret = new Cannon();
    }
	...
```

Since Controller's constructor is quite long, we've hardcoded it inside Chassis's constructor, and use player numbers to choose the keys. If you want to add more players, just add more if-else blocks:


```java
        if(playerNumber == 1)
        {
            player = new Controller("up", "down", "left", "right", "k", "l", "/");
        }
        else if(playerNumber == 2)
        {
            player = new Controller("w", "s", "a", "d", "f", "g", "c");
        }
		else
		{
			// numpad player example
			player = new Controller("5", "2", "1", "3", "*", "-", "8");
		}
```

Next, we're going to substitute the `Greenfoot.isKeyDown()` calls for `player.isKeyDown`, and replace the key names (up, left etc) with the action names (forward, turn left etc).

```java
    public void drive()
    {
        if(player.isKeyDown("turn right"))
        {
            turn(turnSpeed);
            turret.turn(turnSpeed);
        }
        else if(player.isKeyDown("turn left"))
        {
            turn(-turnSpeed);
            turret.turn(-turnSpeed);
        }
        
        if(player.isKeyDown("forward"))
        {
            move(moveSpeed);
        }
        else if(player.isKeyDown("reverse"))
        {
            move(-moveSpeed);
        }
        
        turret.setLocation(getX(), getY());
    }

	...
```

This also has to be done in the Cannon class:

```java
public class Cannon extends Actor
{
    private int turnSpeed = 8;
    private boolean firePressed = false;
    
    private Controller player;
    
    public Cannon(Controller ctrl)
    {
        player = ctrl;
    }
    
    public void act()
    {
        aim();
        
        if(player.isKeyDown("fire"))
        {
            if(firePressed == false)
            {
                firePressed = true;
                fire();
            }
        }
        else
        {
            firePressed = false;
        }
    }
    
    public void aim()
    {
        if(player.isKeyDown("cannon right"))
        {
            turn(turnSpeed);
        }
        else if(player.isKeyDown("cannon left"))
        {
            turn(-turnSpeed);
        }
    }
	...
```

We use a constructor parameter to pass the controller to the cannon. The `new Cannon()` call in Chassis's constructor also has to be modified:

```java
public Chassis(int playerNumber)
{
	if(playerNumber == 1)
	{
		player = new Controller("up", "down", "left", "right", "k", "l", "/");
	}
	else
	{
		player = new Controller("w", "s", "a", "d", "f", "g", "c");
	}
	
	turret = new Cannon(player);
}
```

From now on, it will be possible to control two tanks independently.

## The Solid Class

To add player versus player, we have to give health bars to the tanks, and give bullets the ability to hit the tanks. We could copy these from the target class, instead we are going to create new class responsible for this, and make Target and Chassis extend (subclass) this new class. Right-click Actor in the class diagram, press *New subclass...*, name it **Solid** and press OK.

![](images/new-subclass.png)

```java
import greenfoot.*;

public class Solid extends Actor
{
    private HealthBar hp;
    
    public Solid(int maxHp, int curHp)
    {
        hp = new HealthBar(this, maxHp, curHp);
    }
    
    public void spawnHealthBar()
    {
        getWorld().addObject(hp, getX(), getY());
    }
    
    public void takeDamage(int amount)
    {
        hp.changeValue(-amount);
        
        if(hp.isZero())
        {
            die();
        }
    }
    
    public void die()
    {
        getWorld().removeObject(this);
    }
}
```

The Target class will become much smaller after this:

```java
import greenfoot.*;

public class Target extends Solid
{
    public Target()
    {
        // Calls Solid constructor
        super(5, 5);
    }
    
    public void addedToWorld(World w)
    {
        spawnHealthBar();
    }
}
```

The statement `super(parameters)`, calls the constructor of the class after the `extends` word (usually called te superclass). Next, we do the same to the Chassis class, but with more health:

```java
public class Chassis extends Solid
{
    private int turnSpeed = 8;
    private int moveSpeed = 4;
    
    private Cannon turret;
    private Controller player;
    
    public Chassis(int playerNumber)
    {
        // Calls Solid constructor with 20 health
        super(20, 20);
        
        if(playerNumber == 1)
        {
            player = new Controller("up", "down", "left", "right", "k", "l", "/");
        }
        else
        {
            player = new Controller("w", "s", "a", "d", "f", "g", "c");
        }
        
        turret = new Cannon(this, player);
    }
    
    public void addedToWorld(World w)
    {
        spawnHealthBar();
        w.addObject(turret, getX(), getY());
    }
```

Lastly, we modify Bullet's act() to collide with Solid objects instead of targets only:

```java
public class Bullet extends Actor
{
    public void act()
    {
        Solid target = (Solid) getOneIntersectingObject(Solid.class);
        
        if(target != null)
        {
            target.takeDamage(1);
            getWorld().removeObject(this);
        }
		...
```

Let's test the current state of the game. Press compile, then create two tanks with different controls and press **Play**:

![](images/create-tanks.png)

Test the game by ourself, or with a friend, can you find any issues?

#### Issue 1: Friendly-Fire

If you shoot at the certain angles, the cannon will damage itself. To avoid this, the bullet has to know who shot it:

```java
public class Bullet extends Actor
{
    Actor shooter;
    
    public Bullet(Actor s)
    {
        shooter = s;
    }
    
    public void act()
    {
        Solid target = (Solid) getOneIntersectingObject(Solid.class);
        
        if(target != null && target != shooter)
        {
            target.takeDamage(1);
            getWorld().removeObject(this);
        }
        else if(isAtEdge())
        {
            getWorld().removeObject(this);
        }
        else
        {
            move(10);
        }
    }
}
```

The `&&` symbol means "and", so the if condition reads "if the target isn't null AND isn't my shooter". This is called a *logical operator*. Another similar logical operator is `||`, that means "or".

After that, we modify Cannon to have a chassis field, that is used when a bullet is created:

```java
public class Cannon extends Actor
{
    private int turnSpeed = 8;
    private boolean firePressed = false;
    
    private Chassis tank;
    private Controller player;
    
    public Cannon(Chassis chassis, Controller ctrl)
    {
        tank = chassis;
        player = ctrl;
    }
	
	...

    public void fire()
    {
        Bullet b = new Bullet(tank);
		...
```

And change the `new Cannon` call in Chassis:

```java
    public Chassis(int playerNumber)
    {
        // Calls Solid constructor
        super(20, 20);
        
        if(playerNumber == 1)
        {
            player = new Controller("up", "down", "left", "right", "k", "l", "/");
        }
        else
        {
            player = new Controller("w", "s", "a", "d", "f", "g", "c");
        }
        
        turret = new Cannon(this, player);
    }
```

#### Issue 2: Cannon not Disappearing

Note that Solid has a `void die()` method,

```java
public void die()
{
	getWorld().removeObject(this);
}
```

that is called when the health reaches zero,

```java
public void takeDamage(int amount)
{
	hp.changeValue(-amount);
	
	if(hp.isZero())
	{
		die();
	}
}
```

This doesn't take into account the cannon, which stays there after the chassis dies. We can write a new `void die()` method inside **Chassis**, and it will be used inside takeDamage() instead of Solid's die(). This is called *overriding*. It's the same technique used by addedToWorld() and act(), from the Actor class. 

Inside the Chassis class, write a new method:

```java
public void die()
{
	getWorld().removeObject(turret);
	getWorld().removeObject(this);
}
```

From now on, tanks will shoot and die properly, this is everything for this chapter. As usual, the code at this point will be in the *chapter3* scenario.

