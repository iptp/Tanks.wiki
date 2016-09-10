# Chapter 0: The Greenfoot Interface

## Opening the initial scenario

Go to *Scenario > Open...*, navigate to the tutorial's directory and open **start_here**.

![](images/main-window.png)

Here we can see the main elements of the Greenfoot interface:
* The **class diagram** at the right, that lists the scenarío's classes
* The **world**, where we can see and interact with actors
* The **execution controls** at the bottom

## Classes and Objects

In Java, programs are broken up into classes. A class describes an entity, just like a Scratch sprite. In Scratch, however, we need to duplicate a Sprite to create two identicial objects, whereas in Java we can write a single class and create many instances (also called objects) of that class. This is very helpful when we have many identical objects in our game.

To see this yourself, let's place some objects in the world. On the right side, we can see the *class diagram*:

![](images/class-diagram.png)

Each rectangle in the diagram is a class. Obects of every class under the **Actor classes** section, except for the Actor class itself, can be created and added to the world. To do that, right click a class to open the *class menu* and press the `new NameOfClass()` option.

![](images/creating-chassis.png)

You can reposition an object by dragging with the mouse, but note that its center cannot be outside the world's boundaries. To remove an object, right-click it to open the *object menu* it and press *Remove*. To see an object's attributes, open the object menu and press *Inspect*:

![](images/inspect-dialog.png)

Here we can see the object's x and y coordinates, its rotation, and some other attributes that are objects themselves, represented by funny arrows. You can double click one of those arrows to inspect that object's attributes. Now, let's close the inspect dialog(s) and go back to the world screen to make our objects do stuff.

## Methods

The actions that the objects can perform are called *methods*. Each class has its own set of methods. The methods are listed in the object menu, in black text. The methods in the *inherited from Actor* section can be used by every class from the **Actor classes** section. Right-click a chassis object and call its `void act()` method. The object will move forward. The words and symbols around the name of the method, `void` and `()` in this case, especify what comes out of and what has to go in when we call the method.

![](images/calling-method.png)

## Return Values

The word before the method's name specifies what it returns. The void keyword tells us that act() doesn't return anything, it only performs an action. Call the`boolean isAtEdge()` method (from *inherited from Actor*). A dialog will pop up showing us the *return value*:

![](images/isatedge.png)

The *boolean* is a type that can be either *true* or *false*. You can think of this method as asking a question, "are you at the edge of the world?", to which the object will reply true or false. Note that the object's **center** has to be touching the edges for it to be considered "at the edge".

Suppose we want to ask a different kind of question: "what is the object's rotation?". The Actor class has a method for that, `int getRotation()`.

![](images/getrotation.png)

The *int* type means **int**eger number. Many methods return integers, the ones we'll use most probably are `int getRotation()`, `int getX()` and `int getY()`. Try them out.

## Parameters

What about the pair of parentheses after the method's name? That's the *parameter list*. The methods we've seen so far don't take any parameters, so the list is empty. For example, the `void move(int)` method takes an int parameter. If you call it, a dialog will ask you to fill in an integer value.

![](images/move.png)

If you fill in 10 and press OK, the actor will move 10 cells (pixels) forward. If you write -5 instead, it will move 5 pixels backward. Most of the method names are short and easy to understand like this one. Some other methods we are going to use are `void turn(int)`, `void setRotation(int)` and `void setLocation(int,int)`. The last one takes two parameters: the first is the x coordinate, the second is the y coordinate.

![](images/setlocation.png)

## Object Names

Create a chassis and a cannon. How can we use setLocation to place the cannon *exactly* in the same position as the chassis? First, we need to find the chassis's name by inspecting it:

![](images/chassisname.png)

In this case, the name of the object is **chassis2**. We need to call setLocation() on the cannon and inside the parameter boxes call getX() and getY() on chassis2. To do that, write the object's name, a period and the method call (with parentheses) like below:

![](images/cannonsetloc.png)

## The Execution Controls

Add some chassis, cannons and bullets to the world, then press **Play**. When a Greenfoot scenario is running, the act() method of every object is called, over and over, usually many times per second. Since only the Chassis class has an act() method, only chassis objects are going to move. You can use the speed slider to make the execution faster or slower. If you want to reset the speed to its default value, pause the game, right-click on an empty space on the world and call `void resetSpeed()`. As you can see, the world is also an object and has its own methods. If you want to run only one step of the execution, use the **Act** button. This will call act() on all objects, but only once.

Let's move on to writing code.
