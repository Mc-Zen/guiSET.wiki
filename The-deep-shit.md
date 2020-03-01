So you made it here. Congratulations!

In this part I'll explain the deeper mechanics of the library. Maybe you're interested in contributing to the library; or want to create highly customized compontents; or you are just interested in how such a framework works. Then you're right here. Or perhaps you just came here by accidents or because of the obscure title ;). Nevermind.

Let's get serious. 

Basically, the only thing Processing does for this library is drawing the stuff and provide some functions to draw text, rects, lines etc. How everything is arranged, which items come on top of others, when to render what, HOW the stuff should look like is what **guiSET** deals with. Processing also tells us when the user pressed a key or did something with the mouse. But we need to decide which items are allowed to process the mouse events and how it is determined if the mouse is over a specific element. 
____
Outline:
 - [Inheritance of the component classes](#Short-summary-about-the-inheritance-of-the-component-classes)
 - [Graphics and updating](#graphics-and-updating): In this part the concept of storing and applying the look of an item as well as the communication between elements about changes is layed out.
 - [More details about render procedure](#more-details-about-the-render-procedure): Implementation of the stuff that happens around the actual rendering.
 - [Mouse events](#mouse-events): Handling and passing of mouse events. Determining if mouse is over a certain item. 
 - [Events in general](#events-in-general): About the way event callbacks are registered, stored and executed. Also something about creating new events. 
____


# Short summary about the inheritance of the component classes

Control is the (abstract) base class for all visual components. 
Container subclasses Control. As do Button, Label, Checkbox, MenuItem, ListItem and Slider. 

Frame, VFlowContainer, HFlowContainer, ScrollArea, ListView and FlowContainer all extend Container.

V- and HScrollContainer subclass the according FlowContainers and MultilineTextbox and Textbox are extensions of these two. 


# Graphics and updating. 

Each instance of a component has a `PGraphics` object that stores the current look as pixel image. Its content is only changed within the `render()` method. Containers draw the `PGraphics` of their children onto their own `PGraphics` and so on. The `Frame` instance finally draws itself onto the sketch (the `PApplet`). 

This way of rendering and storing is chosen to keep the number of drawing processes as low as possible. If an element is changed visually, `render()` will be called and thus the graphics updated. But any siblings or children do not need to be re-rendered as their look is still stored in their own `PGraphics` object. However, this comes at a prize of memory. This is not a problem with modern computers and moderate or even generous numbers of elements. If, nevertheless, you aspire to have a list with a few thousand items displayed on the screen, this technique can get expensive. I'm thinking about adding functionalty to enable rendering every time the graphics are required, without storing the image. This descision could be per-item. 

Each time the user of the library sets the state of a property that changes the look of the element, the setter will call the `update()` method which sets a `dirty` flag and also initiates a propagation through the tree structure way up to `Frame`, setting the `dirty` flag for every parent, 'grand'-parent etc. 

At render time, `Frame` checks if it needs to redraw itself and if so, proceeds to render all changed children in the described way. 

A container is always responsible for drawing its content items. For that purpose, in its own render() method it calls the function **`renderItem(Control c, int x, int y)`** for each item, specifying with `x` and `y` where the item shall be placed on the containers own `PGraphics`. `renderItem(Control c, int x, int y)` takes care of checking if the item is 'dirty' or (semi-) transparent (but does not check for visibility). Here is also where i.e. flow or scroll containers give their items a new location. 

For example this is what the implementation of `render()` in `Container` looks like. 

```java
@Override
protected void render() {
  drawDefaultBackground();

  for (Control c : content) {
    if (c.visible) {
      renderItem(c, c.x, c.y);
    }
  }
  drawDefaultDisabled();
}
```

In VFlowContainer the `x` and `y` properties of the item are ignored and replaced by other rules:
```java
@Override
protected void render() {
  drawDefaultBackground();

  int usedSpace = paddingTop;

  for (Control c : items) {
    if (c.visible) {
      renderItem(c, c.marginLeft + paddingLeft, usedSpace + c.marginTop);
      usedSpace += (c.height + c.marginTop + c.marginBottom);
    }
  }
  drawDefaultDisabled();
}
```



# Mouse Events
**guiSET** uses relative coordinates (relative to parent) to make mouse event checks. 

Generally, mouse events are received by `Frame` from the sketch (`PApplet`). As a container it checks if the mouse is currently locally within the space it takes up and if so, passes the event on to all children which in turn do the same. 

In fact, it is sort of the other way round: After checking if mouse coordinates are within the containers bounds rectangle, it _first_ gives the children the chance to process the event as they are always **on top of** and not below the container. Afterwards the container calls its own event routine. 

This way the topmost elements (high z-coordinate) in the application get the event first. They can then call `stopPropagation()` which sets a flag that no more mouse events should be processed. This way you can click on a menu item without firing a button beneath the menu strip. PRESS, RELEASE and DRAG always stop the propagation. 

Still, containers can override the method `boolean containerPreItemsMouseEvent(int x, int y)` which is called before the event is passed on to the children and if returns false, will prevent the children from receiving the event. Scroll containers i.e. use this to implement a scroll bar. 

As mentioned above, containers use the method `renderItem(Control c, int x, int y)`. This method also stores the given `x` and `y` in the elements properties `offsetX` and `offsetY`. These are the actual coordinates relative to the parent and they are the ones that are checked when this element receives a mouse event and it needs to decide whether the mouse is within itself or not. 

When a container receives a mouse event (parent calls `mouseEvent(int x, int y)`), it passes `x` and `y` on to the children but subtracting the own offset coordinates. During setup `Frame` registers a `mouseEvent(MouseEvent)` method at Processings `PApplet`. This is called by 
`PApplet` before `draw()` each time there is a new mouse event. `Frame` then starts the mouse event propagation within **guiSET**. The `MouseEvent` object is stored in the static field `Control.currentMouseEvent`, is not passed around while the event is recursively handled but every element can access it. 



# More details about the render procedure

The actual rendering takes place like this: the container usually draws its own background and then calls `renderItem(Control c, int x ,int y)`. This method sets the `offsetX`/`offsetY` properties of `c` according to given coordinates and sets them outside the container if the opacity is 0. This is not necessary if visibility is set to false because `mouseEvent(int, int)` already checks for visiblity. 
If the graphics of `c` are "dirty", `preRender()` is called which creates the `PGraphics` instance (only if size has changed) and calls `pg.beginDraw()`. 
Then the items custom `render()` method is executed and finally tint applied for opacity. 

# Events in general

The programmer can add certain listeners to his objects. Mouse listeners are available for all classes. They can be assigned and given a registered method with the `addMouseListener(String type, String methodName, Object target)` method, specifying the type with a String ("press", "release" and some more). The `target` is the object that implements the given method. 

If no target is specified with the overloaded `addMouseListener()` method, `PApplet` will be assumed.

Moreover Controls like `Frame`, `Textbox`, `Checkbox` and many more feature a key-, a text-change, or an checked-change-listener. These listeners are usually assigned with extra methods like `addTextChangedListener(String methodName, Object target)`. Again, if just a method name is passed, `PApplet` will be assumed as target. 

All listener-adding-methods call `registerCallback(int id, String methodName, Object target, Class<?> args)`. If a listener needs no arguments, it can pass null for args. `registerCallback()` will try to find a method in the target that has the right name and args and if it fails, tries to find a method with the right name but no args, so it doesn't break down if the programmer forgets to add i.e. "MouseEvent e" to his/her callback or doesn't need it at all. If no method is found, error will be thrown.

Every event also has a `remove***Listener()` method.

Each event gets an id number, counting up from zero.

```java
protected static final int PRESS_EVENT = 0;
protected static final int RELEASE_EVENT = 1;
protected static final int ENTER_EVENT = 2;
protected static final int EXIT_EVENT = 3;
protected static final int MOVE_EVENT = 4;
protected static final int DRAG_EVENT = 5;
protected static final int WHEEL_EVENT = 6;
protected static final int RESIZE_EVENT = 7;
protected static final int FOCUS_EVENT = 8;
```
All callbacks are stored in an array of callbacks and if one of the entries is `null`, it means, no listener is registered for this event. `registerCallback(int id, String methodName, Object target, Class<?> args)` adds a callback at the right slot (position in callback array is same as event id). Callbacks are executed with `handleCallback(int id, Object args`). 

The id is not really a unique id, as one subclass like checkbox has a check-changed listener with the same id as value-changed in another subclass like slider. 

The whole concept of storing the callbacks is not yet as clean as could be but I'm working on that. 