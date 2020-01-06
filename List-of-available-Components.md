[Control](#control---reference)

[Container](#container---reference),
[Frame](#frame---reference)

[Button](#button---reference),
[Label](#label---reference)

[VFlowContainer](#vflowcontainer---reference),
[VScrollContainer](#vscrollcontainer---reference)

[HFlowContainer](#hflowcontainer---reference),
[HScrollContainer](#hscrollcontainer---reference)

[FlowContainer](#flowcontainer---reference),
[ScrollArea](#scrollarea---reference)

[Checkbox](#checkbox---reference),
[Switch](#switch---reference)

[Slider](#slider---reference)

[Textbox](#textbox---reference),
[PasswordTextbox](#passwordtextbox---reference)

[MultilineTextbox](#multilinetextbox---reference)

[ListView](#listview---reference),
[ListItem](#listitem---reference)

[MenuBar](#menubar---reference), 
[MenuItem](#menuitem---reference)


#### Control &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/Control.html))
- Base Component from which you can't create an instance itself (maybe you're familiar with "abstract" classes) but every other component inherits from Control. 
- Provides most of the event and rendering functionality.

#### Container &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/Container.html))
- A Component for grouping other Components.
- Containers can be arbitrarily nested.
- This is the simplest Container which will place its content items to the x- and y-position specified for the individual items (relative to top left corner of the Container). 
- Content items may overlap depending on how you set the positions of them. You have control on which items to place above others through the `z` property.

#### Frame &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/Frame.html))
- Master container (inherits `Container`).
- Provides methods to change window icon, title, resizable...
- Under the hood deals with the rendering, shortcuts, events, ...


#### Button &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/Button.html))
- Simple push button. Background color changes automatically when mouse hovers over button or presses it. Both `hoverColor` and `pressedColor` can be set manually. 
- Has a constructor for setting text and pressEvent method immediately: `Button(String text, String methodname)`.

#### Label &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/Label.html))
- Basic label to display (at the moment only one-line?) text. Default align is `CENTER`.



#### VFlowContainer &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/VFlowContainer.html))
- Added items are automatically placed one below the other. Ignores coordinates of items. 

#### VScrollContainer &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/VScrollContainer.html))
- Like `VFlowContainer` but when the content does not fit the Container height it becomes scrollable.
- Scroll speed can be set to any value (negative values will result in reversed scroll behavior). 
- There is an option for a slim scroll handle that's more like the scroll position indicators on mobile phones. 

#### HFlowContainer &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/HFlowContainer.html))
- Like `VFlowContainer` but horizontal.

#### HScrollContainer &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/HScrollContainer.html))
- Like `VScrollContainer` but horizontal.

#### FlowContainer &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/FlowContainer.html))
- This works like the other FlowContainers but the items will be arranged from left to right and break to new lines from top to bottom when the width is exceeded. 

#### ScrollArea &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/ScrollArea.html))
- More like the plain `Container`, relative positioning according to the items x and y coordinate but allows scrolling vertically and horizontally if dimensions are exceeded. 

#### Checkbox &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/Checkbox.html))
- A simple checkbox that can be ticked and unticked. The `text` (if set) is drawn to the right of the checkbox. 

#### Switch &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/Switch.html))
- Version of checkbox with different graphics: looks like an android switch and toggeling between on/off is animated. 
- Events: checkChanged

#### Slider &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/Slider.html))
- A floating point value slider. User can set value by clicking, pulling or scrolling. Minimum and maximum can be set freely. Orientation can be set to `Slider.HORIZONTAL` or `Slider.VERTICAL` with `slider.setOrientation(int orientation)`. 
- Events: valueChanged

#### Textbox &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/Textbox.html))
- Single-line text input field. Scrollable.  
- Events: textChanged, key, submit

#### PasswordTextbox &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/PasswordTextbox.html))
- Subclass of textbox where all chars are displayed as the `passwordCharacter` and copying via Ctrl+C/Ctrl+X is forbidden. 

#### MultilineTextbox &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/MultilineTextbox.html))
- Textbox that breaks overflowing lines and allows multi-line input. Scrollable.
- Events: textChanged, key


#### ListView &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/ListView.html))
- Create a list of Components - a bit similar to `VScrollContainer` but this one provides an `itemSelected` event, fired when items are selected (obviously). Multiple selections can be enabled and a color for selected items specified. You can simply add text items by calling `listview.add(String text)`. This creates a new ListItem and appends it to the view. You can also create and style your own ListItems (or even subclass `ListItem`) and even add other controls like checkboxes although they will not fire the `itemSelected` event and might not look "selected" if they are. 
- Events: itemSelected

#### ListItem &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/ListItem.html))
- Look at [ListView](#listview).

#### MenuBar &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/MenuBar.html))
- Container for menus.
- More info about creating menus in this [article](menus).

#### MenuItem &nbsp; &nbsp; ([reference](https://mc-zen.github.io/guiSET/guiSET/reference/guiSET/core/MenuItem.html))
- More info about creating menus in this [article](menus).