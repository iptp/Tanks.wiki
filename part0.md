# Introduction: The Greenfoot Interface

## Opening the initial scenario

Go to *Scenario > Open...*, navigate to the tutorial's directory and open the **start_here** file.

![](../blob/master/images/main-window.png)

Here we can see the main elements of the Greenfoot interface:
* The **class diagram**, that lists the scenarío's classes
* The **world**, where we can see and interact with actors
* The **execution controls**

## Classes and Objects

In Java, programs are broken up into classes. A class describes an entity, just like a Scratch sprite. In Scratch, however, we need to duplicate a Sprite to create two identicial objects, whereas in Java we can write a single class and create many instances (also called objects) of that class. Because those objects run the code from the same class, will behave the same way. This is very helpful when we have many identical objects in our game, since minor changes won't need to be made for every object of that kind in the game.

To see this yourself, let's place some objects in the world. On the right side, we can see the *class diagram*:

![](../blob/master/images/class-diagram.png)

Each rectangle in the diagram is a class. Every class under the **Actor classes** section, except for the Actor class itself, can be created and added to the world. To do that, right click one of them to open the *class menu* and press the *new NameOfClass()* option.

![](../blob/master/images/creating-chassis.png)

You can reposition an object by dragging with the mouse, but note that its center cannot be outside the world's boundaries. To remove an object, right-click to open the *object menu* it and press *Remove*. To see an object's attributes, right-click it and choose the red *Inspect* option:

![](../blob/master/images/inspect-dialog.png)

Here we can see the object's x and y coordinates, its rotation, and some other attributes that are objects themselves, represented by funny arrows. You can double click one of those arrows to inspect that object's attributes. Now, let's close the inspect dialog(s) and go back to the world screen and make our objects do stuff.

## Methods

The actions that the objects can perform are called *methods*. Each class has its own set of methods that we can write. The methods are listed in the object menu, in black text. The methods in the *inherited from Actor* section can be used by every class from the **Actor classes** section. Right-click a chassis object and call its *void act()* method. The Chassis's act() method should make it move forward. The things around the name of the method, *void* and *()* especify what comes out of and what has to go in when we call the method.

## Return Values

The word before the method's name specifies what it *returns*. The void keyword tells us that act() doesn't return anything, it only performs an action. Call the *boolean isAtEdge()* method (from *inherited from Actor*). A dialog will pop up showing us the *return value*:

![](../blob/master/images/isatedge.png)

The *boolean* is a type that can be either *true* or *false*. You can think of this method as asking a question, "is this object at the edges?", to which the program will reply yes or no. Note that the object's center has to be touching the edges to be considered "at the edge".

Suppose we want to ask a different kind of question: "what is the object's rotation?". The Actor class has a method for that, *int getRotation()*.

![](../blob/master/images/getrotation.png)

The *int* type means **int**eger number. Many methods return integers, but the ones we'll use most are probably *int getRotation()*, *int getX()* and *int getY()*. Try them out.

## Parameters

Let's move on. See the pair of parentheses after the method's name? That's the *parameter list*. The methods we've seen so far don't take any parameters, so the list is empty. The *void move(int)* method takes an int parameter. If you call it, a dialog will ask you to fill in an integer value.

![](../blob/master/images/move.png)

If you write 10 and press OK, the actor will move 10 cells (pixels) forward. If you write -5, it will move 5 pixels backward. Most of the methods names are short and easy to understand like that. The other methods we're going to use frequently are *void turn(int)*, *void setRotation(int)* and *void setLocation(int,int)*. The last one takes two parameters: the first is the x coordinate, the second is the y coordinate.

## Object Names

Create a chassis and a cannon. How can we use setLocation to place the cannon *exactly* in the same position as the chassis? First, we need to find the chassis's name by inspecting it:

![](../blob/master/images/chassisname.png)

In this case, the name of the object is **chassis2**. We need to call setLocation() on the cannon and inside the parameter boxes call getX() and getY() like below:

![](../blob/master/images/cannonsetloc.png)


## The Execution Controls

Add some chassis, cannons and bullets to the world, then press **Play**. When a Greenfoot scenario is running, the act() method of every object is called, over and over, usually many times per second. Since only the Chassis class has an act() method, only those objects are going to move. You can use the speed slider to make the execution faster or slower. If you want to reset the speed to its default value, pause the game, right-click an empty space on the world and call *void resetSpeed()* (The world is also an object and has its own methods). If you want to run only one step of the execution, use the **Act** button. This will call act() on all objects, but only once.


Let's move on to writing code.
