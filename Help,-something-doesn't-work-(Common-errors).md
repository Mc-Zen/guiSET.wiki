TODO
- [The Application seems stuck from beginning](#The-Application-seems-stuck-from-beginning)
- [NullPointerException](#NullPointerException)
- [InvocationTargetException](#InvocationTargetException)
- [Element is created but does not show up on application](#Element-is-created-but-does-not-show-up-on-application)


## The Application seems stuck from beginning
No errors, when you hit run everything looks okay but the gui does not react to clicking or moving the mouse? 
Probably you forgot the `void draw(){}` method in the sketch. If you don't put it there the sketch won't loop (general behavior in Processing). Or you have some blocking code in `draw` that is stuck. Ah yes or you have some `noLoop()` called somewhere in your code. 

## NullPointerException
Okay, so that can have lots of reasons and many of them would not have to do with the library. Look at the line of code that's highlighted when the error occurs. If it is some piece of code that creates a new instance of a Component from guiSET then maybe you forgot to create an instance of `Frame` **before(!)**. Code like this would create such an error:
```java
void setup() {
    // need to initialize Frame first
    button = new Button();
}
```
And no you can't intialize `Frame` when declaring as global variable (passing `this` cannot work then). 
```java
Frame f = new Frame(this); //does not work

void setup() {
}
```

A NullPointerException can also happen, when you try to `addAutoAnchors(...)` before this element is added to a parent. I am working on a solution, but the problem is that this function takes kind of a _snapshot_ of the relative distances 
and therefore the parent is needed. 

## InvocationTargetException
Looks like you're trying to create a Component as global variable. While you **can** have Components as global variables you cannot (for most Components at least) **initialize** them there. What I mean is:
```java
Button b = new Button(); // this is wrong

void setup(){
    f = new Frame(this);
    b = new Button();   // here is where you should use "new"
}
```
Reasons are quite complex and include needing `Frame` to be intialized first. This might not change in the near future. 

Of course this error can have also different reasons I can't think of right now. 

## Element is created but does not show up on application
Sounds silly but maybe you forgot to add it to `Frame` or to another `Container`? That's a common mistake. Or the position is outside the window. Or there is another element above hiding it. 