![mokcup](http://braintonik.com/wp-content/uploads/2017/04/mockupSlidingMenu.jpg)

### braintonikDialog.displaySlidingDialog( options )

Display a navigation dialog from the left or the right. This function takes a single argument, options, which is a table that accepts a lot of parameters for a huge level of customization.

### GLOBAL PARAMETERS

**appearsFrom** (optional)  
String. Specify "left" or "right" from where you want the menu to appear.

**wDialog** (optional)  
Number. Provide the width of your dialog. If you put a value to small the engine may have difficulty to display properly all components.  

**parent** (optional)  
GroupObject. Display group in which to insert the dialog object.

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

**bkColor** (optional)  
RGBA color table. The background color of the sliding menu background. Default color is {0.2, 0.2, 0.2}  

**bkGradient** (optional)  
GradientPaint. Replace the background color (bkColor) by a a gradient.  

**bkDiagonalGradient** (optional)  
Boolean. Force a dialog gradient if a bkGradient was provided. 

**borderSize** (optional)  
Number. Size in pixel of the menu edge border. Default is none.

**borderColor** (optional)  
RGBA color table. The background color of the sliding menu edge border. Default color is {0,0,0,0.5}  


### GENERAL LIST ITEM PARAMETERS

**itemListJustify** (optional)  
String. Select how the item will be justified in the menu. Values are Left, Right, Center. If Center is selected and the item combine Text and Image, then they are under each other. Default value is left.  

**itemListcenterSpacing** (optional)  
Boolean. Used to add space between Text and Icon if ITEMLISTJUSTIFY is set to Center. Default is 0.

**itemListHeight** (optional)  
Number. Set the height of all items. Default is 30.

**itemListTextMarginPadding** (optional but highly recommended)  
Number. Distance in pixel between the menu and the text. Default is 10.  

**itemListIconMarginPadding** (optional but highly recommended)  
Number. Distance in pixel between the menu and the icon. Usually you will offset the text by the width of your largest icon for proper alignment. Default is 10.  

**itemListFont**  (required)  
String. Font used for the title.  

**itemListFontSize** (required)  
Number. The size of the text in Corona content points.  

**itemListBkColor** (optional)  
RGBA color table. Background color of all items. Default is {0,0,0,0}.  

**itemListBkSelectedColor** (optional)  
RGBA color table. Background select color for all items. Default is {1,1,1,0.1}.

**itemListTextColor** (optional)  
RGBA color table. Color of all text items. Default is {1,1,1,1}.

**itemListTextSelectedColor** (optional)  
RGBA color table. Color of selected text items. Default is {1,1,1,1}

**itemListIconColor** (optional)  
RGBA color table.  Colorize all icons. Default is none.

**itemListIconSelectedColor** (optional)  
RGBA color table. Colorize all selected icons. Default is none.

**itemIconBaseDir** (optional)  
Constant. Specifies the base directory where filename is located. Please look at Coronalab documentation for the name of the available constant. Default is system.ResourceDirectory.  

**itemList**  (required)  
Table. Specify the list of items as shown in the sample below.

    itemList = { { name="", height = 20, fontSize = 16, height = 40 },
               { iconFilename="Basket-WF.png", iconWidth = 32, iconHeight = 32, name="Cart", height = 70, id = 1 },
               }

### ITEM PARAMETERS
Most visual parameters can also be override for each item for specific item visual look and feel. The following settings work exactly like the general item list settings. Please refer to the detail description for the item:
        
bkNormal  
bkSelected   
labelNormal  
labelSelected
iconColor
iconSelectedColor    
font
fontSize    
textPadding
iconPadding    
justify
centerSpacing    
baseDir  

    { iconFilename="Help.png", iconWidth = 48, iconHeight = 48, name="HELP", height = 100, justify = "center", fontSize=14, centerSpacing=10, bkNormal = {0.5,1,0.5}, iconColor={0,0.5,0}, labelNormal={0,0.5,0}, },  

### HANDLER PARAMETERS  
        
**buttonHandler** (optional)  
Function. The callback method is called when a date have been selected. The callback receive the id associated with the item.

### TRANSITION IN PARAMETERS

**easingIn** (optional)  
Function. Specifies the easing interpolation method. Default is easing.outExpo.

**timeIn** (optional)  
Number. The time of the transition. Default is 1000

### TRANSITION IN PARAMETERS

**easingOut** (optional)  
Function. Specifies the easing interpolation method. Default is easing.outExpo.

**timeOut** (optional)  
Number. The time of the transition. Default is 1000