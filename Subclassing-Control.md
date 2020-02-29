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

First java (or rather code error checking) complains that we do not implement a certain abstract `render()` method. The render method is the key method that determines how our button will look like and all drawing takes place here. In the `Control` class there is a [PGraphics](https://processing.org/reference/PGraphics.html) object called `pg` on which we can draw. Don't worry about calling `pg.beginDraw()` or `pg.endDraw()` as this is already dealt with somewhere else. Best is to start with:

```java
// It is not necessary to write "@Override" but better so you a) know you overrode 
// something here and b) can check if you got the name of the method right. You
// can't compile if this method does not override any method from its super class.
@Overrid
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



Okay, that works but it is not the best. Long text is just cut off. In the constructor we would better call `setText(text)` which in turn calls `autosize()`. You can specify own rules for automatic sizing when text, font size or padding changed, by implementing `autosizeRules()`. In the `Control` class `autosizeRules()` does nothing but we can override it:
```java
@Override
void autosizeRules() {
  setWidthImpl(fontSize + this.textDescent() + paddingLeft + paddingRight);
  setHeightImpl(this.textWidth(text) + paddingTop + paddingBottom);
}
```
We set the width to the fontSize + textDescent (sum equals full fontSize). Add `paddingLeft` and `paddingRight` too, and **always use `setWidthImpl(int)` and `setHeightImpl()`** and **never** just `width = ...` or `height = ...` in your class. For height we will use the text width as basic measurement so the text always fits the button. 

Unfortunately, now `drawDefaultText()` gets confused because it uses the width and height of the element for alignment and expects the text to be drawn horizontally. To solve this problem we swap width and height before calling `drawDefaultText()` and then swap them back afterwards. 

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
  void autosizeRules() {
    setWidthImpl(fontSize + this.textDescent() + paddingLeft + paddingRight);
    setHeightImpl(this.textWidth(text) + paddingTop + paddingBottom);
  }
}
```
## VFlowContainer
This example uses the actual implementation of `VFlowContainer`. 

What this container should do is take all its items and place them just one below the other. So it ignores any value for `x` or `y` set for the individual items. 

We start by creating constructors and overriding `void render()`. 
In our constructor we need to write `containerMakesAutoLayout = true;` because as just mentioned we apply some sort of a new layout and ignore the items `x` and `y` (**This is important!**). In `render()` we start off by calling `drawDefaultBackground()` which is always a good idea. 


```java
class VFlowContainer extends Container {
  public VFlowContainer() {
    this(100, 100);
  }

  public VFlowContainer(int width, int height) {
    super(width, height);
    containerMakesAutoLayout = true;
  }

  @Override
  protected void render() {
    drawDefaultBackground();
  }
}
```

Now the interesting part: to place one item below the other we keep track of the "used" space and intialize it with the containers `paddingTop`. Then iteratively we go through all items, render them and add the height of the item (and the margins) to `usedSpace`:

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
A container should always use `renderItem(Control item, int x, int y)` to render the items because this prepared function applies a bunch of necessary settings. With `x` and `y` we specify the position of the item relative to the top left corner of the container. 

Some details include taking care of paddings and margins as well as calling `drawDefaultDisabled()` grays out the element if `enabled` is false. 


## Crucial Things
**Basics**
In general, when changing visual properties (like `text` or `width`), use the setter. I.e. the setter for width and height takes care that width is neither less than minWidth nor greater than maxWidth; also `resize()`, `updateAnchors()` and `update()` is called ...

Always when writing a setter for a property that affects how the component looks, call `update` in the setter. 


**More component specific tips:**
I want to create:

- [a sort of container](#Implement-a-container)
- [something that needs mouse events](#My-component-uses-mouse-events)
- [something that needs key events](#My-component-uses-key-events)

***

### Implement a container
You really need to subclass `Container`! A lot of things are different for containers. 
Containers need to render their items in some way. 

In `render()` use the provided method `renderItem(Control item, x, y)`, and if you can't for some reason, then look at the implementation for `renderItem(Control item, x, y)` and do something similar. 

Also, if your container ignores `x` and `y` coordinates of their items and places them in a different way, be sure to write `containerMakesAutoLayout = true;` in your constructor. 

You also might want to override the `fitContent()` method which resizes the container to fit its content (obviously). 

### My component uses mouse events

You can go ahead and override one or more of these internal class-specific methods. 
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

Remember, you can call `stopPropagation()` in a mouse event method to prevent further elements to receive this very mouse event. 

### My component uses key events
Just override 
- `void keyPress(KeyEvent e)`
- `void keyRelease(KeyEvent e)` 
- `void keyTyped(KeyEvent e)`

Maybe you also want to call the super method here (especially when subclassing a textbox). 

What might be useful is the `overridesFrameShortcuts` property. The standard value for this is false (except for textboxes). If this property is true, then shortcuts registered at `Frame` will not be handled if an instance of your component is focused at the moment. For instance it would be irritating typing text into a textbox and every time you hit 'E' a shortcut that is by by chance <kbd>Shift</kbd>+<kbd>E</kbd> is executed. 