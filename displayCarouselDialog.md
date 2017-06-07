# IN ALPHA : Parameters can change without notice

### braintonikDialog.displayCarouselDialog( options )

Display a carousel dialog from the left or the right. This function takes a single argument, options, which is a table that accepts a lot of parameters for a huge level of customization.

### GLOBAL PARAMETERS

**parent** (optional)  
GroupObject. Display group in which to insert the dialog object.  

**appearsFrom** (optional)  
String. Specify "left" or "right" from where you want the carousel to appear.

**wDialog** (optional)  
Number. Provide the width of your dialog. If you put a value to small the engine may have difficulty to display properly all components. The carousel is always centered.  

**hDialog** (optional)  
Number. Provide the width of your dialog. If you put a value to small the engine may have difficulty to display properly all components. The carousel is always centered.  

**xScreen** (optional)  
Number. Define the x position of the display area. Useful, depending of the scaling mode you are using in Corona.

**yScreen** (optional)  
Number. Define the y position of the display area. Useful, depending of the scaling mode you are using in Corona.

**wScreen** (optional)  
Number. Define the width of the display area. Useful, depending of the scaling mode you are using in Corona.

**hScreen** (optional)  
Number. Define the height of the display area. Useful, depending of the scaling mode you are using in Corona.

**overideBkColor** (optional)  
RGBA color table. The color of the override background. Default is none.

**closeIfClickOutside** (optional)
Boolean. If TRUE, the user will be able to close the carousel by clicking outside of the carousel dialog. Default is false.

**bkColor** (optional)  
RGBA color table. The background color of the carousel background. Default color is black. 

### PAGE DOTS PARAMETERS  

**dotCircleSize** (optional)  
Value. Radius in pixel of the dot circle to identify a page. Default is 26 pixels.  

**dotSpacing** (optional)  
Value. Space in pixel between all dots. Default is 5 pixels.  

**dotColor** (optional)  
RGBA color table. Default is black.  

**dotBottomPadding** (optional)  
Value. Distance of the dot from the bottom of the carousel in pixel. Default is 10 pixels.  
