**guiSET** allows you to create custom menus. 
You know, a menu that looks like this:

![](https://github.com/Mc-Zen/guiSET/blob/master/images/menu_image.png)

## Creating a menu

In order to create menus it is best to add a `MenuBar` to your `Frame`. This is basically a template of `HFlowContainer` with some styles and settings already prepared. You can then start adding a `MenuItem` with `myMenuBar.add(new MenuItem("File"));`.

Usually it is better to store these in variables so you can access them and again add items to these:

```java

MenuBar menubar = new MenuBar();
f.add(menubar);

MenuItem menuItem_file = new MenuItem("File");
menubar.add(menuItem_file);
menuItem_file.add(new MenuItem("Open"), new MenuItem("Save"), new MenuItem("Save As"), new MenuSeparator(), new MenuItem("Quit"));

// or just the names (no separator in this example)
menuItem_file.add("Open", "Save", "Save As", "Quit");

```

Of course menu items can be arbitrarily nested and you can add sub items to items etc. - just be careful that your menu does not exceed the window size because at the moment this is not dealt with in the library. 


## Adding shortcuts
You can also add a keyboard combination (`Shortcut`) to a `MenuItem` and it will be displayed together with the text (more information about shortcuts [here](Global-keyboard-Shortcuts)). There are two ways to do this: 
- If you use the method `myMenuItem.setShortcut(Shortcut s)` then this shortcut will only be _displayed_ and not _registered_, meaning that hitting this combination won't fire anything. You either need to also register the shortcut at `Frame` manually or ...
- use the constructor `new MenuItem(String text, String onclick_callback, Shortcut s)` which registers the shortcut automatically with the method given in the second parameter. 

**Warning:**
`myMenuItem.setEnabled(false)` makes the menu item unclickable but if the menu item has a shortcut registered then this one will still be triggered as it is not directly connected to the state of the item. 