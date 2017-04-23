# COMING SOON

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

**overideBkEffect** (optional)  
string. "Blur" or "b&w". The whole background will have either a Blur effect (gaussian) or a black and white effect. WARNING. On Android, due to restriction of how the OS handle some type of texture, it will be a little bit slower.

**overideBkColor** (optional)  
RGBA color table. The color of the overided background.

**bkColor** (optional)  
RGBA color table. The background color of the dialog. Default color is {1,1,1,1}  

**bkGradient** (optional)  
GradientPaint. Replace the background color (bkColor) by a a gradient.  

**bkDiagonalGradient** (optional)  
Boolean. Force a dialog gradient if a bkGradient was provided. 

### GENERAL LIST ITEM PARAMETERS

**itemListJustify** (optional)  
= "center", -- left, right, center -- optional defauklt is left  

**itemListcenterSpacing** (optional)  

**itemListFont**  (required)  
String. Font used for the title.  

**itemListFontSize** (required) 
Number. The size of the text in Corona content points.

**itemListBkColor** (optional) = { 1,1,1,1 } 
RGBA color table.  

**itemListBkSelectedColor** (optional)  
RGBA color table. 

**itemListTextColor** (optional)  
RGBA color table. 

**itemListTextSelectedColor** (optional)  
RGBA color table. 

**itemListIconColor** (optional)  
RGBA color table.  

**itemListIconSelectedColor** (optional)  
RGBA color table.  

**itemIconBaseDir** (optional)  
Constant. Specifies the base directory where filename is located. Please look at Coronalab documentation for the name of the available constant. Default is system.ResourceDirectory.  

**itemList**  (required)  
Table. Specify the list of items as shown in the sample below.

    itemList = { { name="", height = 20, fontSize = 16, height = 40 },
               { iconFilename="Basket-WF.png", iconWidth = 32, iconHeight = 32, name="Cart", height = 70 },
               }

### ITEM PARAMETERS


### HANDLER PARAMETERS  
        
**buttonHandler** (optional)  
Function. The callback method is called when a date have been selected. The callback receive the id associated with the item.