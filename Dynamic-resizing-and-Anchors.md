Often you'll want a program with no fixed window size. By default sketch windows in Processing are not resizable but they can be made. 

Call `f.setResizable(true)` (Processing also provides a method for this, but better call this one when using guiSET).
Now the user can resize and maximize the window! Generally this is not enough because now making the window bigger will just add extra empty space at the right and bottom. Worse: when making the window smaller content becomes inaccessible. 

You need to adjust the content to fit the window and for that purpose guiSET provides so-called _anchors_. Each element can have up to four anchors, one for each edge (called TOP, BOTTOM, LEFT, RIGHT). Once an anchor is set for one edge (let's say RIGHT) then the distance from the right side of the element to the right side of the parent is maintained when the parent is resized (of course this does and should not work for Flow- or Scrollcontainers). 
This way you can create a right-alignment. 
If you set for example a RIGHT and a LEFT anchor then the width of this element will be changed and it will grow or shrink with its parent. Same applies for TOP and BOTTOM. 


So how to create an anchor? The method `addAutoAnchor(int...newAnchors)` (you can add multiple anchors at once) will take a 'snapshot' of the current distances (**does not work if the element has no parent yet**). If afterwards you change the position or size (or x, y, width, height) of the element programmatically the anchors will be recalculated! 

`removeAnchor(int anchor)` clears given anchor. 
I'll give a few examples here:

```java
import guiSET.classes.*;
import guiSET.core.*;

Frame f;
Container header;
Container sideBar;
Container footer;
Container mainArea;


int headerHeight = 25;
int footerHeight = 30;
int sidebarWidth = 50;



void setup() {
    size(500, 400); // choose any size
    f = new Frame(this);
    header = new Container(width, headerHeight);
    footer = new Container(width, footerHeight);
    sideBar = new Container(sidebarWidth, height - headerHeight - footerHeight);
    mainArea = new Container(width - sidebarWidth, height - headerHeight - footerHeight);
    f.add(header, footer, sideBar, mainArea);  // add them all to Frame before creating any anchors !
    f.setResizable(true);

    footer.setY(height - footerHeight);
    mainArea.setY(headerHeight);
    sideBar.setPosition(width - sidebarWidth, headerHeight);


    header.addAutoAnchor(LEFT, RIGHT);
    sideBar.addAutoAnchor(TOP, RIGHT, BOTTOM);
    footer.addAutoAnchor(LEFT, RIGHT, BOTTOM);
    mainArea.addAutoAnchor(LEFT, RIGHT, TOP, BOTTOM);
    
    // Styling
    
    sideBar.setBackgroundColor(color(200, 83, 67));
    sideBar.add(new Label("Side bar"));
    header.setBackgroundColor(color(200));
    header.add(new Label("Header"));
    footer.setBackgroundColor(color(150));
    footer.add(new Label("Footer"));
    mainArea.setBackgroundColor(color(255, 252, 229));
    mainArea.add(new Label("Main Area"));
}

void draw() {
}
```

Another option is to use `setAnchor(int type, int value)` which sets one anchor to the given value. This will probably change the position and/or size of your element. If we have a Button, that we want to place in the right bottom corner (i.e. with a spacing of 10px) we use:

```java
myButton.setAnchor(RIGHT, 10);
myButton.setAnchor(BOTTOM, 10);
```

And without setting the position of `myButton` manually it will be moved to the right bottom corner. 
This also makes the above example easier - you do not need to think to much about the size and somteimes on the positioning:

```java
import guiSET.classes.*;
import guiSET.core.*;

Frame f;
Container header;
Container sideBar;
Container footer;
Container mainArea;


int headerHeight = 25;
int footerHeight = 30;
int sidebarWidth = 50;



void setup() {
    size(500, 400); // choose any size
    f = new Frame(this);
    header = new Container(width, headerHeight); // I left this one the same
    footer = new Container();
    sideBar = new Container();
    mainArea = new Container();
    f.add(header, footer, sideBar, mainArea); // add them all to Frame before creating any anchors !
    f.setResizable(true);

    footer.setHeight(footerHeight);
    sideBar.setWidth(sidebarWidth);

    header.addAutoAnchor(LEFT, RIGHT);
    sideBar.setAnchor(RIGHT, 0);
    sideBar.setAnchor(TOP, headerHeight);
    sideBar.setAnchor(BOTTOM, footerHeight);

    footer.setAnchor(LEFT, 0);
    footer.setAnchor(RIGHT, 0);
    footer.setAnchor(BOTTOM, 0);

    mainArea.setAnchor(TOP, headerHeight);
    mainArea.setAnchor(LEFT, 0);
    mainArea.setAnchor(RIGHT, sidebarWidth);
    mainArea.setAnchor(BOTTOM, footerHeight);  
    
    // Styling
    
    sideBar.setBackgroundColor(color(200, 83, 67));
    sideBar.add(new Label("Side bar"));
    header.setBackgroundColor(color(200));
    header.add(new Label("Header"));
    footer.setBackgroundColor(color(150));
    footer.add(new Label("Footer"));
    mainArea.setBackgroundColor(color(255, 252, 229));
    mainArea.add(new Label("Main Area"));
}

void draw() {
}
```



***
By the way, Frame does not need anchors as it always follows the size of the window. It is discouraged to try and add some.  

Also the window does not need to be resizable for anchors to come in useful. Maybe you have a Container you want to change in size dynamically and make its content follow...

**Warning!** Resizing does not work together with the `SUPER_EFF` draw mode. If you try to combine these two you will also get a warning printed. 

