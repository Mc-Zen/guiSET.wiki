To start off you first need to import the library (info for installing [here](../Installing-guiSET)).

Write

```java
import guiSET.classes.*;
import guiSET.core.*;
```

at the top of your sketch (or anywhere). 

Or easier: choose Sketch/Import Library/setGUI in the Processing IDE. 

## First lines

First we need a `Frame` object. The `Frame` is basically the "Master" to which all other GUI Components need to be added to. By default it fills out the entire sketch window. You need to pass the sketch itself to `Frame` and that is not possible outside any (visible) scope. The best way to do this is in `setup()`:

Write
```java
Frame f;

void setup(){
    f = new Frame(this);
}
```
and not
```java
Frame f = new Frame(this);
```
Also it is necessary to implement the `draw()` method for else the code will just freeze after `setup()`:

If you run now you should see a blank window which is rather less exciting - so let's add some stuff!
For example you might want a button and a textbox but beware! - they should better be intialized after `Frame f = new Frame(this);`. You can then start to set properties and modify the look of button and textbox. At last they need to be added to the `Frame` but you could also do that in the beginning. 
```java
Frame f;
Button myButton;
Textbox myTextbox;

void setup(){
    size(300, 200);     // set window size to width=300, height=200

    f = new Frame(this);
    myButton = new Button();
    myTextbox = new Textbox();

    f.add(myButton, myTextbox); // adds both components to the Frame

    myButton.setText("This is a button");  // set the displayed text - this will automatically resize the button
    myButton.setBackgroundColor(color(200, 150, 200)); // set the background color of the button to some purple tone
    myButton.setPosition(20, 20);             // set the position of the button on the sketch in pixel

    myTextbox.setPosition(20, 70);            // set the position of the textbox on the sketch in pixel
}

void draw(){

}
```
