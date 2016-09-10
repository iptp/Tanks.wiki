# Chapter 3: Player versus Player

This chapter will focus on:
* Being able to use different controls for each tank
* Adding health bars and bullet collision to the Chassis class

## Part 1: The Controller Class

This class will be an interface that Chassis and Cannon will use to call Greenfoot.isKeyDown(). Instead of asking directly about the specific key, the tank will ask the Controller object, for example, "is the fire button pressed?", and the controller will look up what key corresponds to that action.

Right-click and empty space in the class diagram and press *new Class...*:

![](new_class.png)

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

The constructor initializes everything. For example, we can create a controller by writing `new Controller("up", "down", "left", "right", "k", "l", "/")`. Sadly, it's kinda long.
