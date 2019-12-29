To start off you first need to import the library (info for installing [here](../Installing-guiSET)).

Write

```java
import guiSET.classes.*;
import guiSET.core.*;
```

at the top of your sketch (or anywhere). 

Or easier: choose Sketch/Import Library/guiSET in the Processing IDE. 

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

void setup(){
}
```
Also it is necessary to implement the `draw()` method for else the code will just freeze after `setup()`.

If you run now you should see a blank window which is rather less exciting - so let's add some stuff!
For example you might want a button and a textbox but beware! - they should better be intialized after `Frame f = new Frame(this);`. You can then start to set properties and modify the look of button and textbox. At last they need to be added to the `Frame` (but you could also do that in the beginning). 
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
The result should now look somewhat like this:

![](https://github.com/Mc-Zen/guiSET/blob/master/guiSET/images/First_guiSET_sketch.png)

## Listeners
What would a program be without listeners? Let us see how to create some with _guiSET_.
Wait, what is a listener? An (event) listener is something that looks all the time for something specific to happen and then notifies you. For example a key (to be more precise for example a keydown) listener "listens" all the time if the user presses a key on the keyboard and tells you so if he does and usually also which key is being pressed down. 

In our example we would probably want to do something when the button is clicked i.e. print a message. 
In `setup()` we write: 
`
myButton.addMouseListener("press", "myButton_pressed");
` and create a suitable method somewhere: 
```java
void myButton_pressed(){
    println("I've been pressed"); 
}
```
`"press"` means the listener will listen for a downpress of the mouse. Alternatives are `myButton.addMouseListener("release", "myButton_pressed");` or `"drag"`, `"wheel"` and some more, and of course you could call the method `myButton_pressed()` completely different. 

If you need details about the mouse event (say you need the x-coordinate) then re-write your so-called callback method to: 
```java
void myButton_pressed(MouseEvent e){
    println(e.getX());
}
```
The `MouseEvent` is Processings mouse event and thus works just the same as if you're working with the `mousePressed(MouseEvent e)` method from Processing. 


Let's try something new:

```java
Frame f;
Button myButton;
Textbox myTextbox;

void setup() {
  size(300, 200);
  f = new Frame(this);
  myButton = new Button();
  myTextbox = new Textbox();

    f.add(myButton, myTextbox); 

    myButton.setText("This is a button"); 
    myButton.setBackgroundColor(color(200, 150, 200));
    myButton.setPosition(20, 20);
    myButton.addMouseListener("press", "myButton_pressed");

    myTextbox.setPosition(20, 70);

    /*
     * New Part
     */
    myTextbox.addTextChangedListener("myTextbox_textChanged");
}

void myButton_pressed(){
  
}

void myTextbox_textChanged(){
    myButton.setText(myTextbox.getText());
}
void draw() {
}
```
Now every time you change the text of the textbox by entering or deleting stuff the text of the button is changed. 
____


There is a lot more to say about listeners but for now just be aware that the standard listeners implemented in **each** Component of this library are
- press
- release
- enter (mouse enters this Component)
- exit (mouse leaves this Component)
- drag (mouse is pressed down and dragged somewhere)
- move (happens all the time when mouse is moved over this Component -> called VERY often)
- wheel (mouse scroll wheel)
- focus (fires when this Component gets focus (i.e. a textbox gets focus when you click it so you can enter text)
- resize (don't bother now)

While all mouse events are added with `addMouseListener(String type, String methodname)` focus and resize listener are added with `addFocusListener(String methodname)` and `addResizeListener(String methodname)`.

Other Components have further listeners, like the Textbox which features:
- textChanged -> `addTextChangedListener(String methodname)`
- submit -> `addSubmitListener(String methodname)` (called when you press enter while textbox has focus)
- keypress -> `addKeyListener(String methodname)` 

Oh, and each type of listener can be added only once to each object. 


