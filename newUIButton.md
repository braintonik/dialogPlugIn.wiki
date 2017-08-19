### braintonikDialog.newUIButton( options )

Create a ui button that support normal, selected and disable state. Each states can be fully customized, with icons and different text labels.

# COMING SOON

### GLOBAL PARAMETERS

**parent** (optional)  
GroupObject. Display group in which to insert the dialog object.  

**callBack** (required)  
Function. Callback called when the user click on the button.  

**scrollParent** (optional)  
ScrollViewWidget. If you are adding the button in a Coronalabs ScrollViewWidget, then set the parameter so the user can still scroll when clicking on the button.  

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
RGBA color table. The color of the border color when the button is in the selection state.  

**shapeDisBorderColor** (optional)  
RGBA color table. The color of the border color when the button is in the disable state.  
