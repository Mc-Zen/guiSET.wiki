#Short Summary about the inheritance

Control is the (abstract) base class for all visual components. 
Container subclasses Control. As do Button, Label, Checkbox, MenuItem, ListItem, Slider, 

Frame, VFlowContainer, HFlowContainer, ScrollArea, ListView and FlowContainer all extend Container.

V- and HScrollContainer subclass the according FlowContainers and MultilineTextbox and Textbox are extensions of these two. 


# Graphics and updating. 

Each instance of a component has a `PGraphics` object that stores the current look as pixel image. Its content is only changed within the `render()` method. Containers draw the PGraphics of their children onto their own `PGraphics` and so on. The `Frame` instance finally draws itself onto the sketch (the `PApplet`). 

This way of rendering and storing is chosen to keep the number of drawing processes as low as possible. If an element is changed visually, `render()` will be called and thus the graphics updated. But any siblings or children do not need to be re-rendered as their look is still stored in their own `PGraphics` object. 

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




# Mouse Events and Positioning
**guiSET** uses relative coordinates (relative to parent) to make mouse event checks. 

Generally, mouse events are received by `Frame` from the sketch (`PApplet`). As a container it checks if the mouse is currently locally within the space it takes up and if so, passes the event on to all children which in turn do the same. 

In fact, it is sort of the other way round: After checking if mouse coordinates are within the containers bounds rectangle, it _first_ gives the children the chance to process the event as they are always **on top of** and not below the container. Afterwards the container calls its own event routine. 

This way the topmost elements in the application get the event first. They can then call `stopPropagation()` which sets a flag that no more mouse events should be processed. This way you can click on a menu item without firing a button beneath the menu strip. PRESS, RELEASE and DRAG always stop the propagation. 

Still, containers can override the method `boolean containerPreItemsMouseEvent(int x, int y)` which is called before the event is passed on to the children and if returns false, will prevent the children from receiving the event. Scroll containers i.e. use this to implement a scroll bar. 

As mentioned above, containers use the method `renderItem(Control c, int x, int y)`. This method also sets the controls properties `offsetX` and `offsetY` to the here given `x` and `y`. These are the relative coordinates in the parent. 
When `Frame` starts the mouse event propagation with `mouseEvent(int x, int y)`, it passes these coordinates on to the children but subtracting the own origin coordinates (although for `Frame` these are always `0`). Other containers do the same. 

The `MouseEvent` object is stored in the static field `Control.currentMouseEvent()`, is not passed around while the event is recursively handled but every component can access it. 



# More details about render procedure

The actual rendering takes place like this: the container usually draws its own background and then calls `renderItem(Control c, int x ,int y)`. This method sets the `offsetX`/`offsetY` properties of `c` according to given coordinates and sets them outside the container if the opacity is 0. This is not necessary if visibility is set to false because mouseEvent() already checks for visiblity. 
If the graphics of `c` are "dirty", `preRender()` is called which creates the `PGraphics` instance (only if size has changed) and calls `pg.beginDraw()`. 
Then the items custom `render()` method is executed and finally tint applied for opacity. 

#Events im General

The programmer can add certain listeners to his objects. Mouse listeners are available for all Controls. They can be assigned and given a registered method with the addMouseListener() method, specifying the type with a string ("press", "release"...). If no target is specified with the overloaded addMouseListener() method, `PApplet` will be assumed.
How MouseListener works: Frame registers a mouseEvent() method at papplet. Every Container (also Frame) calls the mouseEvent for all its items.

When a Control gets a mouseEvent, it Control can decide to stop the propagation by calling the Frames stopPropagation() method to true (it will be set to false automatically at the beginning of each frame). This way objects with high z-index, which will be checked fist can prevent lower objects from getting the mouseEvent. This is needed for example with menus, spinners, popups etc.

Moreover Controls like `Frame`, `Textbox` feature a keylistener or an itemchanged-listener (ListView, menustrip). These listeners are usually assigned with extra methods like `addItemChangedListener()` etc.

All listener-adding-methods call `registerCallback(int number, String methodName, Object target, Class<?> args)`. If a listener needs no arguments it can pass null for args. `registerCallback()` will try to find a method in the target that has no args first, even if it should have one, so it doesn't break down if the programmer forgets to add i.e. "MouseEvent e" or doesn't need it at all. Then it checks if args are provided at all and if so tries to find a method in the target. If none is found error will be thrown.

