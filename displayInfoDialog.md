![Mockup](http://braintonik.com/wp-content/uploads/2017/04/infoDialogExample1.jpg)

### braintonikDialog.displayInfoDialog( options )

Display an informative dialog that support only one button and optional icon. This function takes a single argument, options, which is a table that accepts a lot of parameters for a huge level of customization. Please note that helpers functions are also available to format quickly the parameters to get quicker result.

### GLOBAL PARAMETERS

**overideBkInput** (optional)
Boolean. If true then all touchs are intercepted and the app receive none. When this parameter is set, a default background is displayed for the whole screen as a black with transparency.

**overideBkColor** (optional)  
RGBA color table. The default value is { 0, 0, 0, 0.02 }. This parameter only works if overideBkInput is set.

**top** (optional)  
Number. Provide the top pixel where to display the dialog. Default is center

**left** (optional)  
Number. Provide the left pixel where to display the dialog. Default is center.

**wDialog** (optional)  
Number. Provide the width of your dialog. If you put a value to small the engine may have difficulty to display properly all components.  

**hDialog** (optional)  
Number. Provide the height of the dialog. If you put a value to small the engine may have difficulty to display properly all components.  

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

### DIALOG PARAMETERS

**cornerRadius** (optional)  
Number. If provided a rounded dialog box will be displayed, otherwise a rectangle is displayed.

**strokeWidth** (optional)  
Number. Default is none

**bkColor** (optional)  
RGBA color table. The background color of the dialog. Default color is {1,1,1,1}

**bkGradient** (optional)  
[GradientPaint](https://docs.coronalabs.com/api/type/GradientPaint/index.html). Replace the background color (bkColor) by a a gradient.

**bkDiagonalGradient** (optional)  
Boolean. Force a dialog gradient if a bkGradient was provided

**strokeColor** (optional)  
RGBA color table. The color of the stroke. Default color is {0,0,0,0.5}

**paddingLeftRight** (optional)  
Number. Padding value used for all components, like title, text and buttons. Default value is 10 pixels.

**shadowColor** (optional)  
RGBA color table. The color of the shadow. If this item is specified, the shadowSize must also be specified. The shadow is always right bottom.

**shadowSize** (optional)  
Number. The size of the shadow. If this item is specified, the shadowColor must also be specified.

### ICON PARAMETERS

**iconFileName** (optional)  
String. The name of the icon file

**iconFileNameBaseDir** (optional)  
Constant. Specifies the base directory where filename is located. Please look at Coronalab documentation for the name of the available constant. Default is system.ResourceDirectory.

**iconWidth** (required)  
Number. The width of the icon file to use when loading the file

**iconHeight** (required)  
Number. The height of the icon file to use when loading the file

**iconHeight** (optional)  
Number. The height of the icon file to use when loading the file

**iconColor** (optional)  
RGBA color table. Specify a color if you want your icon to be recolor.

**iconInCircle** (optional)  
Boolean. If true, the icon will be drawn in a circle. Corona does not support any antialiasing when drawing objects like circle, therefore on lower resolution device, it may not be optimal. You could also provide your icon in a circle image for best result.

**iconCircleColor** (optional)  
RGBA color table. Provide the circle color. Default is white

**iconOnTop** (optional)  
Boolean. If true the icon will be displayed at the half top of the dialog.

### TITLE PARAMETERS

**titleString** (optional)  
String. Text for the title.

***titleAlign*** (optional)  
String. Either "left" or "center". Default is ""center.  

**titleFont** (required)  
String. Font used for the title.

**titleFontSize** (required)  
Number. The size of the text in Corona content points.

**titleColor** (optional)  
RGBA color table. -- Default color is {0,0,0,1}

### TEXT PARAMETERS

**textString** (required)  
String. Text for the message to display.

***textAlign*** (optional)  
String. Either "left" or "center". Default is ""center.  

**textFont** (required)  
String. Font used for the text

**textFontSize** (required)  
Number. The size of the text in Corona content points.

**textColor** (optional)  
RGBA color table. -- Default color is {0,0,0,1}

### BUTTONS PARAMETERS

**buttonHandler** (optional)  
Function. The callback method is called when a button is pressed. The callback receive the text of the clicked button.

**buttonFont** (required)  
String. Font used for the button label.

**buttonFontSize** (required)  
Number. The size of the text in Corona content points.

**buttonLabelColor** (optional)  
Table. Table of two RGBA color settings for the label, one each for the default and press. Default color is black.

    buttonLabelColor= { default={ 1, 1, 1 }, press={ 0, 0, 0, 0.5 } }

**buttonColor** (optional)  
Table. Table of two RGBA color settings for the background, one each for the default and press. Default color is White.

    buttonBkColor= { default={ 1, 1, 1 }, press={ 0, 0, 0, 0.5 } }

**buttonHeight** (optional)  
Number. The height in pixel of a button. Default is 30px.

**buttonName** (required)  
String. Name of the button

### TRANSITION IN PARAMETERS

**transitionIn** (optional)  
String. The direction from where the dialog will appear. Options are "right", "left", "top", "bottom". Default is none

**easingIn** (optional)  
Function. Specifies the easing interpolation method. Default is easing.outExpo.

**timeIn** (optional)  
Number. The time of the transition. Default is 1000

### TRANSITION IN PARAMETERS

**transitionOut** (optional)  
String. The direction to where the dialog will disappear. Options are "right", "left", "top", "bottom". Default is none

**easingOut** (optional)  
Function. Specifies the easing interpolation method. Default is easing.outExpo.

**timeOut** (optional)  
Number. The time of the transition. Default is 1000