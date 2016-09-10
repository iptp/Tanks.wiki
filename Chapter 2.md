# Chapter 2: Cannon Blasts, Health Bars

This chapter will focus on the following features:
* Health bars
* Making the bullets come out of the barrel, instead of the center of the tank
* Creating a fire blast effect every time the cannon fires
* Making the cannon fire only once per spacebar press

## The Health Bar

```java
public class HealthBar extends Actor
{
    private final int maxSize = 50;
    private final int thickness = 5;
	...
```

These will be the dimensions of the health bar when it is full. The **final** keyword means that these fields can't be modified by the program.

```java
	...
	private int maxValue;
	private int curValue;
	private Actor host;
	...
```

These will be the maximum and current health points. To calculate the length of the bar during execution, we use the formula **maxSize * curValue / maxValue**. The host is the actor that the health bar will follow.

```java
	...
    public HealthBar(Actor actor, int max, int cur)
    {
		...
```

This method is called a **constructor**, because it has two features:
* No return type
* Same name as the class

A constructor is the method called by `new NameOfClass()` to initialize the new object. If a class has no constructors written, Java will give it a default constructor that does nothing. The defaull constructor is called when we write `new Chassis()`, for example.

```java
		...
        host = actor;
        maxValue = max;
        curValue = cur;
        setImage(new GreenfootImage(maxSize, thickness));
    }
	...
```

The lines following the `a = b;` pattern are called *assignments*. The value of `b` will be copied to `a`. There's a small exception to this that will be explained better a bit later.

Note that `a = b` **assigns the value of b to a**, and `a == b` **tests if a and b are equal**, resulting in `true` or `false`.

### Positioning

Next, the method that makes the health bar follow its host (still in the HealthBar class):

```java
	...
    public void updatePosition()
    {
        if(host.getWorld() == null)
        {
            getWorld().removeObject(this);
        }
        else
        {
            setLocation(host.getX(), host.getY() - 40);
        }
    }
	...
```

When the host is removed from the world, `host.getWorld()` will return *null*. In that case, the health bar should be removed as well.

If you want the health bar to appear at a different position, just add or subtract different numbers to/from the getX() or getY() calls. For instance:
| Command | Meaning |
|---|---|
| setLocation(host.getX(), host.getY() - 40); | 40 pixels above host |
| setLocation(host.getX(), host.getY() + 40); | 40 pixels below host |
| setLocation(host.getX() - 40, host.getY()); | 40 pixels to the left of host |
| setLocation(host.getX() + 40, host.getY()); | 40 pixels to the right of host |

For the next method, we'll use the **Color** class from Java's AWT library. Go to the top of the file and import it:

```java
import greenfoot.*;
import java.awt.Color;
```

Then, going back to where we were before:

```java
public class HealthBar extends Actor
{
	...
	public void updateImage()
	{
		if(curValue == 0)
		{
			// If the current health is zero, the bar should become invisible.
			getImage().clear();
		}
		else
		{
			int size = maxSize * curValue / maxValue;
			getImage().scale(size, thickness);
			...
```

`void scale(int, int)` resizes the actor's image to the dimensions we give it, first width, then height. If you want the bar to be standing up instead of lying down, write `getImage().scale(thickness, size);`.

```java
			...
			int green = 255 * curValue / maxValue;
			int red = 255 - green;
			
			getImage().setColor(new Color(red, green, 0));
			getImage().fill();
		}
	}
	...
```

Here we use some arithmethic operations* to calculate the color of the bar. They are: addition (+), subtraction (-), multiplication (*) and division (/). They follow the same precedence you learn in school, so `1 + 2 * 3` equals 7 and `(1 + 2) * 3` equals 9. Keep in mind that, when dealing with integers, the divison operator always rounds down, so `3 / 2` equals 1, not 1.5.

Next, we calculate the color components of the health bar (full health = green, almost empty = red). Color's constructor takes 3 int arguments: the intensitity (from 0 to 255) of the colors red, green and blue respectively. For example, `new Color(255, 0, 0)` is pure red and `new Color(0, 255, 0)` is pure green.


The method `void setColor(Color)` sets the *drawing color* of the image, but won't actually paint it. `void fill()` will use the drawing colors to fill the image.

```java
	...
    public void changeValue(int amount)
    {
        curValue += amount;

        if(curValue < 0)
        {
            curValue = 0;
        }
        else if(curValue > maxValue)
        {
            curValue = maxValue;
        }
    }
```


`curValue += amount` means "increase curValue by amount", it's called a *compound assignment*.

| Symbol | Meaning |
|---|---|
| `+=` | increase by |
| `-=` | decrease by |
| `*=` | multiply by |
| `/=` | divide by |

## The Return Statement

```java
	...
    public boolean isZero()
    {
		if(curValue == 0)
			return true;
		else
			return false;
    }
	...
```
isZero()'s return type is **boolean**, so it must return something every time it is called. To do that, we use the *return statement*: When the execution reaches this point, the method immediately ends, and execution goes back to the place where the method was called from. The value that comes after  the *return* word is the value that will be returned.

```java
	...
    public void addedToWorld(World w)
    {
        updateImage();
        updatePosition();
    }

    public void act()
    {
        updateImage();
        updatePosition();
    }
}
```

We also have to create a HealthBar field and a takeDamage() method in the Target class:

```java
import greenfoot.*;

public class Target extends Actor
{
    // Initialize with 5 hp
    HealthBar hp = new HealthBar(this, 5, 5);
    
    public void addedToWorld(World w)
    {
        w.addObject(hp, 0, 0);
    }
    
    public void takeDamage(int amount)
    {
        hp.changeValue(-amount);
        if(hp.isZero())
        {
            getWorld().removeObject(this);
        }
    }
}
```

And lastly, modify Bullet's act() to call `void takeDamage(int)`:

```java
import greenfoot.*;

public class Bullet extends Actor
{
    public void act()
    {
        Target target = (Target) getOneIntersectingObject(Target.class);
		...
```

getOneIntersectionObject() returns an Actor, but we need a Target to call takeDamage on, so we use a *type conversion*, `(Target)`, on the Actor object. After doing this, we are able to call takeDamage().

```java
		...
        if(target != null)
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

## Bullet Positioning

The bullets have to spawn at the tip of the barrel, otherwise they don't look like they are actually being fired by the cannon. We are going to use move() and turn() to do that.

```java
public class Cannon extends Actor
{
	...
    public void fire()
    {
        Bullet b = new Bullet();

        getWorld().addObject(b, getX(), getY());
        b.setRotation(getRotation());

        // Position the bullet at the tip of the barrel
        b.move(38);
        b.turn(-90);
        b.move(2);
        b.turn(90);
		...
```

This should spawn the bullets at the appropriate position. Next, let's add some explosion effects. Create a **FireBlast** object at the same position as the bullet:

```java
		...
		FireBlast f = new FireBlast();

		getWorld().addObject(f, b.getX(), b.getY());
		f.setRotation(b.getRotation());
	}
}
```

![](images/fireblasts.png)

There's still one problem: the FireBlast class is empty, so the blasts won't disapper. Let's fix that.

## Fading Effect

```java
import greenfoot.*;

public class FireBlast extends Actor
{
    private int opacity = 255;
    private int fadePerFrame = 81;
	...
```

We start by creating a opacity field, and another field telling how much the opacity decreases per frame.

```java
	...
    public void act()
    {
        if(opacity <= 0) // If completely invisible
        {
            getWorld().removeObject(this);
        }
        else
        {
			// 0 = invisible, 255 = opaque
            getImage().setTransparency(opacity);
            opacity -= fadePerFrame;
        }
    }
}
```

## Fixing the Fire Button

The cannon still fires a million bullets if we keep the spacebar pressed. We can fix this problem by adding a boolean field to the Cannon class, that tells if the fire button was already pressed in the previous frame.

```java
public class Cannon extends Actor
{
    private int turnSpeed = 8;
    private boolean firePressed = false;

    public void act()
    {
        aim();

        if(Greenfoot.isKeyDown("space"))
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
	...
```

## Objects and Variables

When we are assigning to integers, booleans or other *primitive* data types, the value is simply copied:

```java
int x = 1; // x receives 1
int y = x; // y receives x (1)

x = 3; // x receives 3
// y is still 1
```

In this example, modifying x won't magically change y. If we are dealing of objects, such as **String**, **Actor**, **Chassis** etc, however:

```java
Target x = new Target();
Target y = x // y refers to the same object as x

x.takeDamage();
y.takeDamage();
// the same target took damage twice
```

In the code above, only one target is created, and both variables refer to it. We can use `==` to test if two variables or fields refer to the same object.
