
**Control**
- Base Component from which you can't create an instance itself (maybe you're familiar with "abstract" classes)
- Provides most of the event and rendering functionality

**Container**
- A Component for grouping other Components
- Containers can be arbitrarily nested
- This is the simplest Container which will render it's content items to the x- and y-position specified for the individual items (relative to top left corner of the Container). 
- Content items may overlap depending on how you set the positions of them. You have Control on which items to have above others through the `z` property

**Frame**
- Master container (inherits `Container`)
- Provides methods to change window icon, title, resizable...
- Under the hood deals with the rendering, shortcuts, events, ...


**Button**
- Simple push button. Background color changes automatically when mouse hovers over button or presses it. Both `hoverColor` and `pressedColor` can be set manually. 

**Label**
- Basic label to display (at the mment only one-line?) text. Default align is `CENTER`

More Containers:

**VFlowContainer**
- Added items are automatically placed one below the other

**VScrollContainer
- Like `VFlowContainer` but when the content does not fit the Container height it becomes scrollable
- Scroll speed can be set to any value (negative values will result in reversed scroll behavior). 
- There is an option for a slim scroll handle that's more like the scroll position indicators on mobile phones. 

**HFlowContainer**
- Like `VFlowContainer` but horizontal

**HScrollContainer**
- Like `VScrollContainer` but horizontal

