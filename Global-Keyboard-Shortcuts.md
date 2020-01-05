In **guiSET** you can tell `Frame` to call your method when a certain keyboard combination is pressed by the user. A shortcut consists of a number of so-called _modifiers_ (<kbd>Ctrl</kbd>, <kbd>Shift</kbd>,<kbd>Alt</kbd>) and a key, for example <kbd>A</kbd>.

To represent shortcuts in **guiSET** there is a `Shortcut` class (also see [Reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/classes/Shortcut.html)). 
The constructor takes either a char as key and three booleans for Ctrl/Shift/Alt or a char as key and an arbitrary number of modifiers. 

Examples for first version:

- `new Shortcut('A', true, false, true)` - <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>A</kbd>
- `new Shortcut('+', false, true, false)` - <kbd>Shift</kbd>+<kbd>+</kbd>
- `new Shortcut('k', true, false, false)` - <kbd>Ctrl</kbd>+<kbd>K</kbd>    (key is case-insensitive)
- `new Shortcut('E', false, false, false)` - <kbd>E</kbd>

Examples for second version:

- `new Shortcut('A', CONTROL, ALT)` - <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>A</kbd>
- `new Shortcut('+', SHIFT)` - <kbd>Shift</kbd>+<kbd>+</kbd>
- `new Shortcut('P', CONTROL, SHIFT, ALT)` - <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd>  
- `new Shortcut('p', ALT, CONTROL, SHIFT)` - <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd> (order of modifiers is not important)
- `new Shortcut(' ')` - <kbd>Space</kbd>

***

Now we can create a shortcut and register it to `Frame`. 
```java
Frame f;

void setup() {
    f = new Frame(this);
    f.registerShortcut(new Shortcut('M', CONTROL), "printStuff");
}
void draw() {}
void printStuff() {
    println("User has pressed Ctrl+M");
}
```

Every time you press <kbd>Ctrl</kbd>+<kbd>M</kbd> now `printStuff()` is called. There is one exception though:
***
### Strong Shortcuts 

If you have a textbox in your sketch and the user has focused it (cursor blinks and you can enter input) then shortcuts will not be checked for by default. All input goes solely to the textbox. This makes sense if you have a shortcut for <kbd>E</kbd> that triggers for example saving a file. But in a bigger sketch you probably don't want to save the file every time the user hits 'e' while typing. Moreover, textboxes have their own <kbd>Ctrl</kbd>+<kbd>C</kbd>, <kbd>Ctrl</kbd>+<kbd>A</kbd>, <kbd>Ctrl</kbd>+<kbd>V</kbd> and <kbd>Ctrl</kbd>+<kbd>X</kbd> shortcuts which might conclict with shortcuts you want to implement. 

If you need the shortcut to be triggered anyway you can tell `Frame` it should be _strong_ by calling
`f.registerShortcut(new Shortcut('M', CONTROL), "printStuff", this, true);`.
The third parameter is just for specifying the object that implements you callback method "printStuff" (mostly that is the sketch itself, so write `this`). The fourth parameter is a boolean for the _strong_ property we just discussed. Default is false. 