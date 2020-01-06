At some point you might want to create your own Component and need to subclass `Control` or other classes from **guiSET**. Here I'll give your a short guide through the main aspects, methods to implement or override and we'll also mention (some) basic concepts of this library. You might also want to read this [article](the-deep-shit) which goes deeper into core ideas and implementation. 

Also jump [here](#Crucial-Things) to get to the section that explains some crucial things for certain types of components. 

Alright let's just dive in and start with examples. I recommend to read them in order to get all the necessary information for creating your own Component. 


## Vertical Label
I want to create a fancy label that displays text not horizontally but vertically (note that we will not subclass `Label` here!). 
```java
public class FancyLabel extends Control {
  FancyLabel(String text) {
    this.text = text;
  }
}
```

First java (or rather code error checking) complains that we do not implement a certain abstract `render()` method. The render method is the key method that determines how our button will look like and all drawing takes place here. In the Control class there is a [PGraphics](https://processing.org/reference/PGraphics.html) object called `pg` on which we can draw. Don't worry about calling `pg.beginDraw()` or `pg.endDraw()` as this is already dealt with somewhere else. Best is to start with:

```java
// It is not necessary to write "@Override" but better so you a) know you overrode 
// something here and b) can check if you got the name of the method right. You
// can't compile if this method does not override any method from its super class.
@Override . 
void render() {
  drawDefaultBackground();
}
```

`drawDefaultBackground()` is already implemented and will draw
- The background color set for this element
- the border including border color, border radius and border width
- an image or gradient if set. 

Now the easiest thing is to use 2D-Transformations (nice [article](https://processing.org/tutorials/transform2d/) about that on the Processing website). We do:

```java
pg.pushMatrix();               // saves the current position of the coordinate system
pg.translate(this.width, 0);   // move by width to the left so rotation is right
pg.rotate(radians(90));        // rotate by 90 degrees (around left top corner)
drawDefaultText();             // guiSET default text drawing method (sets foregroundColor, textSize etc.)
pg.popMatrix();                // restore the transformation to before when we called pushMatrix()
```



Okay, that works but it is not the best. Long text is just cut off. In the constructor we would better call `setText(text)` which calls `autoSize()`. In the `Control` class `autoSize()` does nothing but we can override it:
```java
@Override
void autosize() {
  width = (int) PApplet.constrain(fontSize + this.textDescent() + paddingLeft + paddingRight, minWidth, maxWidth);
  height = (int) PApplet.constrain(this.textWidth(text) + paddingTop + paddingBottom, minHeight, maxHeight);
}
```
We set the width to the fontSize + textDescent (sum equals full fontSize). Please always add `paddingLeft` and `paddingRight` too, and constrain between minWidth and maxWidth. Similar for height, only here we will use the textWidth as basic measurement so the text always fits the button. 

Unfortunately now `drawDefaultText()` gets confused because it uses the width and height of the element for alignment and expects the text to be drawn horizontally. To solve this problem we swap width and height before calling `drawDefaultText()` and then swap them back afterwards. 

Full class code:

```java
public class FancyLabel extends Control {
  FancyLabel(String text) {
    this.setText(text); // calls autosize 
    //setBorderWidth(1);
    //setPadding(5);
  }

  @Override
  void render() {
    drawDefaultBackground();
    
    pg.pushMatrix();
    pg.translate(this.width, 0);
    pg.rotate(radians(90));
    
    int tempWidth = width;
    int tempHeight = height;
    height = tempWidth;
    width = tempHeight;
    
    drawDefaultText();
    pg.popMatrix();
    
    width = tempWidth;
    height = tempHeight;
  }
 
  // autosize is also called by setPadding(), setFontSize() and various others 
  @Override
  void autosize() {
    width = (int) PApplet.constrain(fontSize + this.textDescent() + paddingLeft + paddingRight, minWidth, maxWidth);
    height = (int) PApplet.constrain(this.textWidth(text) + paddingTop + paddingBottom, minHeight, maxHeight);
  }
}
```

## Crucial Things
When creating certain types of components you need to be aware of a few functions to call ways to access some variables:

I want to create:
- [a sort of container](#Implement-a-container)
- [something that needs mouse events](#My-component-uses-mouse-events)
- [something that needs key events](#My-component-uses-key-events)

***

### Implement a container
You really need to subclass `Container`! A lot of things are different for containers. 
Containers need to render their items in some way. 
If you override `render()` and arrange the content items in a custom way, you also need to override `calcBounds()`. This method is for telling the items where their exact absolute position in the window is. Read the example section about creating a custom container. <span style="color:red">TODO: Link</span>

In `render()` use the provided method `containerRenderItem(Control item, x, y)`, and if you can't for some reason, then look at the implementation for `containerRenderItem(Control item, x, y)` and do something similar. 


### My component uses mouse events
If you subclass a component like `Button`, `Checkbox`, `Slider`, a container or any component that somehow reacts to the mouse anyway, then you do not need to worry about this (not talking about the listeners you can add with `addMouseListeners(...)` - buttons i.e. change color if you enter or click them and a checkbox is selectable by click etc.). 

Still the Components `Label` and `Control` itself do not receive mouse events by default. 
In your constructor call `activateInternalMouseListener()` and everything is fine. You can go ahead and override one or more of these. 
- `void enter(MouseEvent e)`
- `void exit(MouseEvent e)`
- `void press(MouseEvent e)`
- `void release(MouseEvent e)`
- `void move(MouseEvent e)`
- `void drag(MouseEvent e)`,
- `void wheel(MouseEvent e)`

It is recommended to call the super method in case the superclass does something important here. 
```java
@Override 
protected void press(MouseEvent e) {
  super.press(e);
  // do your stuff 
}
```

Remember, you can call `Frame.stopPropagation()` in a mouse event method to prevent further elements to receive this very mouse event. 

### My component uses key events
Just override 
- `void onKeyPress(KeyEvent e)`
- `void onKeyRelease(KeyEvent e)` 
- `void onKeyTyped(KeyEvent e)`

Maybe you also want to call the super method here (especially when subclassing a textbox). 

What might be useful is the `overridesFrameShortcuts` property. The standard value for this is false (except for textboxes). If this property is true, then shortcuts registered at `Frame` will not be handled if an instance of your component is focused at the moment. For instance it would be irritating typing text into a textbox and every time you hit 'E' a shortcut that is by by chance <kbd>Shift</kbd>+<kbd>E</kbd> is executed. 