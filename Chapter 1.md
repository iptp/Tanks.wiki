# Chapter 1: Creating a Basic Tank

![](images/chapter1.png)

By the end of this chapter, we will have created:
* A tank, with a cannon attached, that can be controlled via keyboard
* A cannon that shoots bullets
* Bullets that can destroy targets
* Targets that stand still and die when hit

## The Chassis

Right-click the Chassic class and press *Open editor*. A window where we can edit code will appear.

![](images/editor.png)

The first line is the statement `import greenfot.*;`, that allows us to use Greenfoot's classes such as Actor and World. The block following it,

```java
public class Chassis extends Actor
{
	...
}
```

Declares the Chassis class as a kind of actor. The smaller block inside that one,

```java
public void act()
{
	// Move 4 pixels forward
	move(4);
}
```

Is the act method of the Chassis class. The commands we write inside that pair of curly braces will be executed when **Act** or **Play** are pressed, for each chassis object on the world. The line starting with `//` is a comment. It doesn't change what the program does, it's only there to help readability.

### Player Control

Our first task is to make the chassis move when the arrow keys are pressed. Greenfoot has a method that can tell us whether a certain key is pressed, but where it is? Let's search in the **documentation**. Go to *Help > Greenfoot Class Documentation* in the main window:

![](images/documentation.png)

This file documents everything we need to know about Greenfoot to make games in it. Every time you want to know more about a method, search there. Most of the methods we are going to use will be in **World** or **Actor**. Next, go to the Greenfoot class's section:

![](images/docs_arrows.png)
![](images/greenfoot_class.png)

Scroll down a bit and you'll find...

![](images/docs_iskeydown.png)

That's exactly what we need. This method is **static**, so we write `Greenfoot.isKeyDown(parameter)` to call it, it doesn't use an object. To make the chassis move only if the up arrow key is pressed:

```java
public void act()
{
	if(Greenfoot.isKeyDown("up"))
	{
		move(4);
	}
}
```

Use the **tab** key to create the nesting. This is not mandatory, but makes the code much easier to comprehend. Note that "up" needs to be between quotation marks. Let's make the chassis move in reverse as well:

```java
public void act()
{
	if(Greenfoot.isKeyDown("up"))
	{
		move(4);
	}
	else if(Greenfoot.isKeyDown("down"))
	{
		move(-4);
	}
}
```

To make it turn around with the left and right keys, use isKeyDown() and turn():

```java
public void act()
{
	if(Greenfoot.isKeyDown("right"))
	{
		turn(8);
	}
	else if(Greenfoot.isKeyDown("left"))
	{
		turn(-8);
	}

	if(Greenfoot.isKeyDown("up"))
	{
		move(4);
	}
	else if(Greenfoot.isKeyDown("down"))
	{
		move(-4);
	}
}
```

The type of isKeyDown()'s parameter, **String**, represents a sequence of characters. Text between double quotation marks are a called **string literals**.

After finishing this, press **Compile** at the top left corner, go back to the main window, create a chassis and press **Play**. The chassis will move with your keypresses. Now, let's remove those hard-coded numbers from move() and turn():

```java
public class Chassis extends Actor
{
	private int turnSpeed = 8;
	private int moveSpeed = 4;

	...
```

By doing this, every Chassis object will have its turnSpeed and moveSpeed *fields*. This way, we can have tanks that move or turn at different speeds. The *private* keyword means that only code in the Chassis class can read and modify the *turnSpeed* and *moveSpeed* attributes.

Side note: don't write the **...** ellipsis. This just means that I ommited some code that shouldn't be modified.

```java
	...
	public void act()
	{
		drive();
	}

	public void drive()
	{
		if(Greenfoot.isKeyDown("right"))
		{
			turn(turnSpeed);
		}
		else if(Greenfoot.isKeyDown("left"))
		{
			turn(-turnSpeed);
		}

		if(Greenfoot.isKeyDown("up"))
		{
			move(moveSpeed);
		}
		else if(Greenfoot.isKeyDown("down"))
		{
			move(-moveSpeed);
		}
	}
}
```

We moved the functionality in act() to a new method, `void drive()`. Note that field and method names can only contain letters, numbers and underscores, but may not start with a number. Also, having fields and methods with the same name is not allowed.

## The Cannon

We start by creating a Cannon field, and initializing it with a new cannon object.

```java
public class Chassis extends Actor
{
	private int turnSpeed = 8;
	private int moveSpeed = 4;

	private Cannon turret = new Cannon();
	...
```

However, this won't make the cannon appear on the world. We need to call `void addObject(Actor,int,int)` from the World class, when the Chassis is added to the world:

```java
	...
	public void addedToWorld(World w)
	{
		w.addObject(turret, getX(), getY());
	}

	public void act()
	{
		drive();
	}
	...
```

When a method, addObject() in this case, takes many parameters, you must separate them with commas.

The addedToWorld method must have this exact signature, `void addedToWorld(World)`, because that's how it was declared in the **Actor**. You can find that in the documentation if necessary. The lowercase w is the name of the parameter, it can be something else if you want, but remember to change it in `w.addObject` as well. At this point, the cannon should spawn on top of the chassis. We still need to make the cannon follow it when the game runs:

```java
public void drive()
{
	...
	if(Greenfoot.isKeyDown("down"))
	{
		move(-moveSpeed);
	}

	turret.setLocation(getX(), getY());
}
```

From now on, the cannon will follow the chassis, but still won't rotate when the chassis turns.

### Aiming

Start by making the cannon turn with the chassis:

```java
public void drive()
{
	if(Greenfoot.isKeyDown("right"))
	{
		turn(turnSpeed);
		turret.turn(turnSpeed);
	}
	else if(Greenfoot.isKeyDown("left"))
	{
		turn(-turnSpeed);
		turret.turn(-turnSpeed);
	}
	...
}
```

Next, we're going to use the **z** and **x** keys to aim the cannon. Open the Cannon class in the editor and write:

```java
public class Cannon extends Actor
{
	private int turnSpeed = 8;

	public void act()
	{
		aim();
	}

	public void aim()
	{
		if(Greenfoot.isKeyDown("x"))
		{
			turn(turnSpeed);
		}
		else if(Greenfoot.isKeyDown("z"))
		{
			turn(-turnSpeed);
		}
	}
}
```

### Shooting

When the spacebar is pressed, the cannon should create a bullet facing the same direction as it.

```java
public class Cannon extends Actor
{
	private int turnSpeed = 8;

	public void act()
	{
		aim();

		if(Greenfoot.isKeyDown("space"))
		{
			fire();
		}
	}

	public void fire()
	{
		Bullet b = new Bullet();
		getWorld().addObject(b, getX(), getY());
		b.setRotation(getRotation());
	}
}
```

The line `Bullet b = new Bullet();` declares a *variable* of type bullet inside the fire() method. Every time the execution arrives there, a bullet object will be created by **new**. At this point, the turret should spawn bullets correctly, but they won't move. Let's implement this inside the bullet class.

```java
public class Bullet extends Actor
{
	public void act()
	{
		if(isAtEdge()) // Did I hit the edge?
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

The first if-block will destroy the bullet when it reaches the edges of the world. The **this** keyword refers to the object that is currently being accessed, that is, the bullet itself.

## Targets

Next, we are going to make the bullets destory targets:

```java
public class Bullet extends Actor
{
	public void act()
	{
		Actor target = getOneIntersectingObject(Target.class);
		...
```

The `Actor getOneIntersectingObject(java.lang.Class<?>)` method returns one object of the given class if is touching the current actor. If no targets are touching the bullet, the method will return *null*. This is a constant that stands for "no object".

```java
		...
		if(target != null) // Did I hit a target?
		{
			getWorld().removeObject(target);
			getWorld().removeObject(this);
		}
		...
```

We compare target against *null* to check if it hit something, and destroy both the bullet and the target if it did. **!=** is a *comparison operator* that stands for "not equal to". For reference, here is a table of all comparison operators:

| Symbol | Meaning |
|:---:|---:|
| `==` | equal to |
| `!=` | not equal to |
| `<` | less than |
| `>` | greater than |
| `<=` | less or equal |
| `>=` | greater or equal |

Moving on: if the bullet did not hit a target, we check if it hit the world edges and destory it. If it didn't, we make it move.

```java
		...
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

At this point, you can create a tank (via `new Chassis()`), add some targets and play around with it. It's very barebones, so in the next chapter we'll add some minor improvements. If you have any issues, the code for this chapter is inside the *chapter1* scenario.

## Common Problems

#### There's a red underscore at the end of a line

You probably forgot a semicolon there. All commands must end with a semicolon.

#### My if/else/else-If block is acting weird

```java
if(condition); // <- the issue
{
	some code;
}
```

Don't write a semicolon between the if condition and the block of code. That's the same as writing:

```java
if(condition) { } // Empty body

{
	some code; // executes every time
}
```

#### The cannon is not showing up

Make sure that the declaration of addedToWorld is `public void addedToWorld(World parameter_name)`. If it doesn't return void and take a World, it's considered a different method and won't be called.
