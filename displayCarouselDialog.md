![mokcup](http://braintonik.com/wp-content/uploads/2017/08/mockupCarousel.jpg)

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

**defaultPage** (optional)  
Number. Specify the default page to show when displaying the carousel. Default page is 1.  

### PAGE DOTS PARAMETERS  

**dotCircleSize** (optional)  
Value. Radius in pixel of the dot circle to identify a page. Default is 26 pixels.  

**dotSpacing** (optional)  
Value. Space in pixel between all dots. Default is 5 pixels.  

**dotColor** (optional)  
RGBA color table. Color of the circle. Default is black.  

**dotBottomPadding** (optional)  
Value. Distance of the dot from the bottom of the carousel in pixel. Default is 10 pixels.  

### CLOSE BUTTON PARAMETERS  

**closeButtonLabel** (optional)  
String. The name of the close button. If not name are provided, then no close button are shown.  

**closeButtonHeight** (optional)  
Value. Height of the close button. The height is taken from the whole height of the carousel. Default is 30 pixels.  

**closeButtonLabelNormal** (optional)  
RGBA color table. Color of the close button label. Default is black.  

**closeButtonLabelSelected** (optional)  
RGBA color table. Color of the close button label when selected. Default is black.  

**closeButtonBkNormal** (optional)  
RGBA color table. Color of the button background. Default is White.  

**closeButtonBkSelected** (optional)  
RGBA color table. Color of the button background when selected. Default is White with a small transparent alpha.  

**closeButtonFont** (required)  
String. Font used for the button label.  

**closeButtonFontSize** (required)
Number. The size of the button label in Corona content points. 

**buttonHandler** (optional)  
Function. The callback method is called when the user touch the close button. The callback receive the page as a parameter so you know which page the user was on before closing.  

**uiButton** (optional)  
[uiButton](https://github.com/braintonik/dialogPlugIn/wiki/newUIButton).  You can provide a uiButton object to have a more complex button visual.  

### PAGE CALLBACK PARAMETERS         

**managePageFct** (optional)  
Function. The callback method is called when a a custom page is created.

    local pageHandlerFct( status, pageGroup, pageNumber, width, height, closeFct )

      -- status : "create"
      -- pageGroup : display group parent where to create your object. Make sure that no objects are created within negative X or Y or unpredictable result will appear.
      -- page number : The page to be created
      -- width : the width of the page
      -- height : the height of the page
      -- closeFct : A method that you can call to close the carousel.         

### PAGE PARAMETERS

**itemList** (required)  
Table. List of carousel pages that will be created.  

    itemList = { 
        { template = "image", imageDisplay="bestFit", imageFileName = "carouselImg.jpg", bkColor = {1,1,1} },
        { template = "image", imageDisplay="maximize", imageFileName = "carouselImg.jpg" },
        { template = "title+text", title="Lorem ipsum", text="Cenean et iaculis quam. Morbi tincidunt finibus dui et dignissim.", titlePHeight = 60, titleFontSize = 24, textFontSize = 16, textPHeight = 40, padding = 20 },
        { template = "icon+title+text", title="Page 3 ", text="Cenean et iaculis quam. Morbi tincidunt finibus dui et dignissim.", titlePHeight = 0, titleFontSize = 24, textFontSize = 16, textPHeight = 25, padding = 20, iconPHeight = 50, iconFileName = "head.png" , iconWidth = 96, iconHeight = 96}, -- iconFileNameBaseDir
        { template = "custom" },
    },  

### PAGEITEM PARAMETERS  

Each page item of list support multiple parameters depending of the page template.  

**template = "image"** (optional)  
This template display an image in the carousel page.  

  ***imageDisplay*** (optional)  
  String. Either "bestFit" or "maximize" (default)  
  ***imageFileName*** (required)
  String. Filename of the image to create.  
  ***imageFileNameBaseDir*** (optional)  
  Constant. Specifies the base directory where filename is located. Please look at Coronalab documentation for the name of the available constant. Default is system.ResourceDirectory. 
***imgCloseCallback*** (optional)  
Function. The callback method is called when the user touch the image. The callback receive the page as a parameter in case you want to reuse the same callback for multiple pages.  
  ***bkColor*** (optional)  
  RGB Table. Color of the background. Usually defined when "bestFit" mode is used.  

***

**template = "title+text"** (optional)  
This template display a title and text.  
***title***  (required)  
String. The title.  
***titleAlign*** (optional)  
String. Either "left" or "center". Default is ""center.  
***titleColor*** (optional)   
RGBA color table. The color of the text. Default is white.  
***text***  (required)  
String. The text.  
***textAlign*** (optional)  
String. Either "left" or "center". Default is ""center.  
***textColor*** (optional)   
RGBA color table. The color of the text. Default is white.    
***titlePHeight***  (optional)  
Number. The percentage ratio to used for the title area.  
***titleFont***  (required)  
String. Font used for the title.  
***titleFontSize***  (required)  
Number. The size of the text in Corona content points.   
***textFont***  (required)  
String. Font used for the text.  
***textFontSize***  (required)  
Number. The size of the text in Corona content points.   
***textPHeight***  (optional)  
Number. The percentage ratio to used for the text area.  
***padding***  (optional)  
Number. Padding to used around the carousel page.  
  ***bkColor*** (optional)  
  RGB Table. Color of the background.

***

**template = "icon+title+text"** (optional)  
This template display an icon (top), a title and then a text.
***title***  (required)  
String. The title.  
***titleAlign*** (optional)  
String. Either "left" or "center". Default is ""center.  
***titleColor*** (optional)   
RGBA color table. The color of the text. Default is white.  
***text***  (required)  
String. The text.  
***textAlign*** (optional)  
String. Either "left" or "center". Default is ""center.  
***textColor*** (optional)   
RGBA color table. The color of the text. Default is white.  
***titlePHeight***  (optional)  
Number. The percentage ratio to used for the title area.  
***titleFont***  (required)  
String. Font used for the title.  
***titleFontSize***  (required)  
Number. The size of the text in Corona content points.   
***textFont***  (required)  
String. Font used for the text.  
***textFontSize***  (required)  
Number. The size of the text in Corona content points.   
***textPHeight***  (optional)  
Number. The percentage ratio to used for the text area.  
***padding***  (optional)  
Number. Padding to used around the carousel page.  
***bkColor*** (optional)  
RGB Table. Color of the background.
***iconPHeight***  (required)  
Number. The percentage ratio to used for the icon area.  
***iconFileName***  (required)  
String. Filename of the icon to create.  
***iconWidth***  (required)  
Number. Width of the icon to create.  
***iconHeight***  (required)  
Number. Height of the icon to create.  
***iconFileNameBaseDir***  (required)  
Constant. Specifies the base directory where filename is located. Please look at Coronalab documentation for the name of the available constant. Default is system.ResourceDirectory. 
***iconCloseCallback*** (optional)  
Function. The callback method is called when the user touch the icon. The callback receive the page as a parameter in case you want to reuse the same callback for multiple pages.  
***

**template = "custom"** (optional)  
This template create a custom page. When the custom page is created, your callback is callback so you construct the page the way you want.

  ***bkColor*** (optional)  
  RGB Table. Color of the background. Usually defined when "bestFit" mode is used.  
