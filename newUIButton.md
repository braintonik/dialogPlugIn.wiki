![Mockup](http://braintonik.com/wp-content/uploads/2017/08/uiButton2.jpg)

### braintonikDialog.newUIButton( options )

Create a ui button that support normal, selected and disable state. Each states can be fully customized, with icons and different text labels.

### GLOBAL PARAMETERS

**parent** (optional)  
GroupObject. Display group in which to insert the dialog object.  

**callBack** (required)  
Function. Callback called when the user click on the button.  

**scrollParent** (optional)  
ScrollViewWidget. If you are adding the button in a Coronalabs ScrollViewWidget, then set the parameter so the user can still scroll when clicking on the button.  

**id** (required)  
Number/String/Table. This is the Id of the button you will received when touch. 

**x** (required)  
Number. X position of the button.  

**y** (required)  
Number. Y position of the button.  

**w** (required)  
Number. Width of the button.  

**h** (required)  
Number. Height of the button.  

**alignLeftRightMargin** (optional)  
Number. Specify the margin distance for the text and/or icon.  Default is 10.  

**spaceBetweenIconAndText** (optional)  
Number. Specify the distance between the icon and the text if both are specified.  Default is 10.  

**align** (optional)  
String. Specify the type of alignment when the button contains both an icon and text. "left", "right", "center". Default is center.

### SHAPE PARAMETERS  

**shape** (optional)  
String. The type of shape to create ("rect", "roundedRect", "circle"). Default is "rect".  

**shapeCornerRadius** (optional)  
Number. If the button shape is rounded rect, you can specify the corner radius. Default is 4.  

**shapeBkColor** (optional)  
RGBA color table. The color of the border when the button is in normal state. Default color is black.  

**shapeBkSelColor** (optional)  
RGBA color table. The color of the border when the button is in normal state. Default is the same as the shape background color.  

**shapeBkDisColor** (optional)  
RGBA color table. The color of the border when the button is in normal state.  Default is the same as the shape background color.  

**shapeBkGradientColor** (optional)  
[GradientPaint](https://docs.coronalabs.com/api/type/GradientPaint/index.html). The border is draw with a gradient for the normal state of the button.  

**shapeBkSelGradientColor** (optional)  
[GradientPaint](https://docs.coronalabs.com/api/type/GradientPaint/index.html). The border is draw with a gradient for the selection state of the button.  

**shapeBkDisGradientColor** (optional)  
[GradientPaint](https://docs.coronalabs.com/api/type/GradientPaint/index.html). The border is draw with a gradient for the disable state of the button.  

**shapeBorder** (optional)  
Number. Size of the border of shape. Default is 0.  

**shapeBorderColor** (optional)  
RGBA color table. The color of the border when the button is in normal state.  

**shapeSelBorderColor** (optional)  
RGBA color table. The color of the border when the button is in the selection state.  

**shapeDisBorderColor** (optional)  
RGBA color table. The color of the border when the button is in the disable state.  

### TEXT PARAMETERS  

Add a textTable table that will contains the following parameters :

**text** (require)  
String. The text of the button for the normal state.  

**textSel** (optional)  
String.  The text of the button for the selected state.  

**fontSize** (optional)  
Number. Size of the font. Default is 12.

**fontType** (optional)  
String. Font used for the text.  Default is native.systemFont.  

**textColor** (optional)  
RGBA color table. The color of the text when the button is in normal state.  Default is white.  

**textSelColor** (optional)  
RGBA color table. The color of the text when the button is in the selection state. Default is the textColor.  

**textDisColor** (optional)  
RGBA color table. The color of the text when the button is in the disable state.  Default is the textColor.  

### ICON PARAMETERS  

Add an iconTable table that will contains the following parameters :

**icon** (required)  
String. Name of the icon to create for the normal state. Specify the frame index if using an image sheet.  

**iconSel** (optional)  
String. Name of the icon to create for the selection state. Specify the frame index if using an image sheet.  

**iconDis** (optional)  
String. Name of the icon to create for the disable state. Specify the frame index if using an image sheet.  

**iconSheet** (optional)  
ImageSheet. Specify an image sheet if you icon are coming from it.  

**baseDir** (optional)   
Constant. Specifies the base directory where the file is located. Please look at Coronalab documentation for the name of the available constant. Default is system.ResourceDirectory.  

**iconColor** (optional)  
RGBA color table. Recolor the icon for the normal state.  

**iconSelColor** (optional)  
RGBA color table. Recolor the icon for the selection state.  

**iconDisColor** (optional)  
RGBA color table. Recolor the icon for the disable state.  

**w** (required)  
Number. Set the default width of your icon.  

**h** (required)  
Number. Set the default height of your icon.  

### GLASS PARAMETERS  (IN BETA)

Create a glass effect for the button. This is currently in beta and only works for the rectangle button at this time.
Add an glassTable table that will contains the following parameters :

**xOffset** (optional)  
Number. X offset to display the glass object.  Default is 0.  

**yOffset** (optional)  
Number. Y offset to display the glass object.  Default is 0.  

**color or { 1,1,1,0.1 }
RGBA color table. Color of the glass effect for the normal state.  Default is white with an high transparency.  

**selColor** (optional)  
RGBA color table. Color of the glass effect for the selection state.

**disColor** (optional)  
RGBA color table. Color of the glass effect for the disable state.    

**gradientColor** (optional)  
[GradientPaint](https://docs.coronalabs.com/api/type/GradientPaint/index.html). Gradient for the normal state of the button.  

**gradientSelColor** (optional)  
[GradientPaint](https://docs.coronalabs.com/api/type/GradientPaint/index.html). Gradient for the selection state of the button.  

**gradientDisColor** (optional)  
[GradientPaint](https://docs.coronalabs.com/api/type/GradientPaint/index.html). Gradient for the disablestate of the button.  

**glassHeight** (optional)  
Number. Specify the height of the glass effect. Default is half the button size.  

### METHODS  

**yourButtonInstance:select( state )**  
Pass either TRUE or FALSE to select or deselect the button.  

**yourButtonInstance:isSelected()**  
Return TRUE if the button is SELECTED, otherwise FALSE.  

**yourButtonInstance:disable( state )**  
Pass either TRUE or FALSE to disable or enable the button. The button callback will not be called when the button is disable. 

**yourButtonInstance:isDisable()**  
Return TRUE if the button is DISABLE, otherwise FALSE.  

### EXAMPLE  

    local options = {
        callBack = buttonCallback,
        x = 10,
        y = 10,
        w = 65,
        h = 34,
        ...
    }
    
    local yourButtonInstance, error = braintonikDialog.newUIButton( options )
    print( yourButtonInstance, error )