At some point you might want to create your own Component and need to subclass `Control` or other classes from **guiSET**. Here I'll give your a short guide through the main aspects, methods to implement or override and we'll also mention (some) basic concepts of this library. You might also want to read this [article](the-deep-shit) which goes deeper into core ideas and implementation. 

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