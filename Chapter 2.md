# Chapter 2: Cannon Blasts, Health Bars

This chapter will focus on the following features:
* Making the bullets come out of the barrel, instead of the center of the tank
* Creating a fire blast effect every time the cannon shoots
* Adding health bars to the targets

The last one will be used again when we add player versus player.

## Bullet Positioning

The bullets have to spawn at the tip of the barrel, otherwise they don't look like they are actually being fire. We can reposition them with move() and turn() to do that.

```java
public class Cannon extends Actor
{
	...
    public void fire()
    {
        Bullet b = new Bullet();

        getWorld().addObject(b, getX(), getY());
        b.setRotation(getRotation());

        b.move(38);
        b.turn(-90);
        b.move(2);
        b.turn(90);
    }
}
```
This should spawn the bullet at the appropriate place. Next, let's add some explosion effects. Create a **FireBlast** object at the same position as the bullet:

```java
public void fire()
{
	...
	FireBlast f = new FireBlast();

	getWorld().addObject(f, b.getX(), b.getY());
	f.setRotation(b.getRotation());
}
```

![](images/fireblasts.png)

We still have one problem: the FireBlast class is empty, so the blasts won't disapper by themselves. Let's fix that.

## Fading Effect

Start by calling getImage() to retrieve the fireblast's image (a **GreenfootImage** object), then call `void setTransparency(int)` on it, at every frame, to make it less and less visible. This method takes an integer from 0 (invisible) to 255 (opaque), any other values will throw an error and crash the game.  
We'll also store the current opacity, how much it decreases per frame, and destory the object when it becomes transparent.

```java
import greenfoot.*;

public class FireBlast extends Actor
{
    private int opacity = 255;
    private int fadePerFrame = 81;
    
    public void act()
    {
        if(opacity <= 0)
        {
            getWorld().removeObject(this);
        }
        else
        {
            getImage().setTransparency(opacity);
            opacity -= fadePerFrame;
        }
    }
}
```
