# Chapter 4: Obstacles

![](images/chapter4.png)

In this chapter, we'll add 3 new classes to our game:
* Rocks, that absorb bullets and prevent movement
* Bushes, that hide the tank but make it slower
* Oil spills, that prevent the tank from turning

## Rocks

Create a new subclass of Solid and write:

```java
import greenfoot.*;

public class Rock extends Solid
{
    public Rock()
    {
       super(0, 0);
    }
    
    public void addedToWorld(World w)
    {
        // Produce a random number in the range 0..359
        int angle = Greenfoot.getRandomNumber(360);
        setRotation(angle);
    }
    
    public void die()
    {
       // Never dies
    }
}
```

`int getRandomNumber(int)` returns a random positive integer that is smaller than the parameter given. We use it to make the game look less uniform, with every rock facing a different direction.

Since the die() method is empty, rocks can't die to bullets. They are still solids, though, so the bullet will hit them and disappear.

To prevent tanks from walking over rocks, we modify the drive() method:

```java
    public void drive()
    {
        int oldX = getX();
        int oldY = getY();
        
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
            move(speed);
        }
        else if(player.isKeyDown("reverse"))
        {
            move(-speed);
        }
        
        // If touching rock
        if(getObjectsInRange(60, Rock.class).size() != 0)
        {
            // Undo movement
            setLocation(oldX, oldY);
        }
        
        turret.setLocation(getX(), getY());
    }
```

The logic is as follows:
1. Store the current position
2. Move the tank
3. If too close (touching) a rock, undo movement

The `isTouching()` method could be used here, but the collision box of the box will look too big. Instead, we use getObjectsInrange(), that compares the distance between the center of the objects. It returns a List object. We can use size() to determine if it is empty or not.

## Bushes

Unlike the rock, bushes and oil spills don't need to collide with bullets, so they won't be subclasses of Solid.

```java
import greenfoot.*;

public class Bush extends Actor
{    
    public void addedToWorld(World w)
    {
        // Produce a random number in the range 0..359
        int angle = Greenfoot.getRandomNumber(360);
        setRotation(angle);
    }
}
```

To slow down the tank, we modify drive() once more:

```java
    public void drive()
    {
        int speed = moveSpeed;
        int oldX = getX();
        int oldY = getY();
        
        // If touching bush
        if(getObjectsInRange(45, Bush.class).size() != 0)
        {
            // Halve speed
            speed /= 2;
        }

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
            move(speed);
        }
        else if(player.isKeyDown("reverse"))
        {
            move(-speed);
        }
		...
```

Don't forget to modify the move() calls to use `speed` instead of moveSpeed.

## Oil Spills

This class will be a copy-paste of Bush, and we'll change drive() a third time.

```java
import greenfoot.*;

public class Oil extends Actor
{    
    public void addedToWorld(World w)
    {
        // Produce a random number in the range 0..359
        int angle = Greenfoot.getRandomNumber(360);
        setRotation(angle);
    }
}
```

```java
public void drive()
{
	...
	// If NOT touching oil spill
	if(getObjectsInRange(50, Oil.class).size() == 0)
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
	}
	...
```

Then, go to the Tanks class and add the new classes to setPaintOrder():

```java
public Tanks()
{    
	super(800, 600, 1);
	
	setPaintOrder(
		HealthBar.class,
		FireBlast.class,
		Bush.class,
		Bullet.class,
		Cannon.class,
		Solid.class,
		Oil.class);
}
```

## More Gameplay Features

Before starting this section, I recommend closing and reopening Greenfoot. The second part of this chapter will focus on

* Creating and saving a world with tanks and obstacles, so we don't have to create them by hand
* Adding a game over screen and an option to restart

### Save the World

Start by adding some obstacles like below:

![](images/scenario.png)

Leave the top left and bottom right corners to add the tanks later. Then, right-click an empty space and press *Save the World*:

![](images/save-world.png)

This will create a `void prepare()` method inside **Tanks**, that creates a copy of the current screen. If you press **Reset**, the objects will be created again.

### Players and Game Over

Start by adding two Chassis fields to the Tanks (world) class:

```java
public class Tanks extends World
{
    private Chassis player1;
    private Chassis player2;

	...

    private void prepare()
    {
        player1 = new Chassis(1);
        player2 = new Chassis(2);
        
        addObject(player1, 100, 100);
        addObject(player2, getWidth() - 100, getHeight() - 100);

		...
```

The `getWidth()` and `getHeight()` calls return the dimensions of the world (800 and 600 respectively). To know if a player was defeated, use getWorld():

```java
public class Tanks extends World
{
	...

	// Worlds also act
    public void act()
    {
        if(player1.getWorld() == null)
        {
			// player 2 wins
        }
        else if(player2.getWorld() == null)
        {
			// player 1 wins
        }
        else
        {
            // No one won yet
            return;
        }
	}
	...
```

If a player won:
1. Display a "Player N won!" message
2. Display another one saying "Press SPACE to restart"
3. Wait for space to be pressed
4. Erase the messages
4. Destroy all actors
5. Call prepare() again


```java
    public void act()
    {
        String text = "";
        if(player1.getWorld() == null)
        {
            text = "Player 2 wins!";
        }
        else if(player2.getWorld() == null)
        {
            text = "Player 1 wins!";
        }
        else
        {
            // No one won yet
            return;
        }
        
        // \n is a newline character
        text += "\nPress SPACE to restart.";
        showText(text, getWidth() / 2, getHeight() / 4);
        // Repaint to make the text appear immediately
        repaint();
        
        while(Greenfoot.isKeyDown("space") == false)
        {
            // Wait
        }
        
        // Remove the text by placing empty text at the same position
        showText("", getWidth() /2, getHeight() / 4);
        
        // Remove all objects.
        // getObjects(null) returns all objects of all classes in the world.
        removeObjects(getObjects(null));
        
        prepare();
    }
```

That's it. You won't need to place actors by hand and the game will be able to tell when someone has won.
