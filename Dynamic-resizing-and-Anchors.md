Often you'll want a program with no fixed window size. By default sketch windows in Processing are not resizable but they can be made. 

Call `f.setResizable(true)` (Processing also provides a method for this, but better call this one when using guiSET).
Now the user can resize and maximize the window! Generally this is not enough because now making the window bigger will just add extra empty space at the right and bottom. Worse: when making the window smaller content becomes inaccessible. 

You need to adjust the content to fit the window and for that purpose guiSET provides so-called _anchors_. Each element can have up to four anchors, one for each side (called TOP, BOTTOM, LEFT, RIGHT). Once an anchor is set for one side (let's say RIGHT) then the distance from the right side of the element to the right side of the parent is maintained when the parent is resized (of course this does and should not work for Flow- or Scrollcontainers). 
This way you can create a right-alignment. 
If you set for example a RIGHT and a LEFT anchor then the width of this element will be changed and it will grow or shrink with its parent. Same applies for TOP and BOTTOM. 


So how to create an anchor? The method `addAutoAnchor(int...newAnchors)` (you can add multiple anchors at once) will take a 'snapshot' of the current distances (does not work if the element has no parent yet). If afterwards you change the position or size (or x, y, width, height) of the element programmatically the anchors will be recalculated! 

`removeAnchor(int anchor)` clears given anchor. 
I'll give a few examples here:

```java
Frame f;
Container header;
Container rightSidebar;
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
    rightSideBar = new Container(sidebarWidth, height - headerHeight - footerHeight);
    mainArea = new Container(width - sidebarWidth, height - headerHeight - footerHeight);

    footer.setY(height - footerHeight);
    mainArea.setY(headerHeight);
    rightSideBar.setPosition(width - sidebarWidth, headerHeight);


    header.addAutoAnchors(LEFT, RIGHT);
    rightSidebar.addAutoAnchors(TOP, LEFT, BOTTOM);
    footer.addAutoAnchors(LEFT, RIGHT, BOTTOM);
    mainArea.addAutoAnchors(LEFT, RIGHT, TOP, BOTTOM);
}

void draw() {
}
```

By the way, Frame does not need anchors as it always follows the size of the window. 

Also the window does not need to be resizable for anchors to come in useful. Maybe you have a Container you want to change in size dynamically and make its content follow...

**Warning!** Resizing does not work together with the `SUPER_EFF` draw mode. If you try to combine these two you will also get a warning printed. 

