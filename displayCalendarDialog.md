![mokcup](http://braintonik.com/wp-content/uploads/2017/04/mockupCalendar.jpg)

### braintonikDialog.displayCalendarDialog( options )

Display a calendar dialog. This function takes a single argument, options, which is a table that accepts a lot of parameters for a huge level of customization. Please note that some helpers functions are also available to format quickly the parameters to get quicker result.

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

**monthTable** (optional)  
Table. You can override the default table used by the calendar engine to provide your own full month strings. This let you also localize your dialog easily. Please make sure to always start with January.  

    monthTable= { "January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December" }

**monthTableAbr** (optional)  
Table. You can override the default table used by the calendar engine to provide your own abbreviation version of month strings. This let you also localize your dialog easily. Please make sure to always start with January. 
 
    monthTableAbr = { "Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sept", "Oct", "Nov", "Dec" }  

**dayTable** (optional)  
Table. You can override the default table used by the calendar engine to provide your own full day strings. This let you also localize your dialog easily. Please make sure to always start with Sunday. 
 
    dayTable = { "SUN", "MON", "TUE", "WED", "THU", "FRI", "SAT" }

**dayTableAbr** (optional)  
Table. You can override the default table used by the calendar engine to provide your own abbreviation version of day strings. This let you also localize your dialog easily. Please make sure to always start with Sunday.  

    dayTableAbr = { "S", "M", "T", "W", "T", "F", "S" }  

**shadowColor** (optional)  
RGBA color table. The color of the shadow. If this item is specified, the shadowSize must also be specified. The shadow is always right bottom.

**shadowSize** (optional)  
Number. The size of the shadow. If this item is specified, the shadowColor must also be specified.

**bkColor** (optional)  
RGBA color table. The background color of the dialog. Default color is {1,1,1,1}  

**bkGradient** (optional)  
GradientPaint. Replace the background color (bkColor) by a a gradient.  

**bkDiagonalGradient** (optional)  
Boolean. Force a dialog gradient if a bkGradient was provided.  

### NAVIGATION AND STYLE PARAMETERS

**nextPreviousFont** (required)  
String. Font used to display the string '<' and '>'.  

**nextPreviousFontSize** (optional)  
Number. The size of the text in Corona content points.  

**spaceBetweenPrevNextButton** (optional)  
Number. Specify a space between the Previous and Next month button for the classic-1 style. Default is 0.  

**prevNextButtonWidth** (optional)  
Number. Specify the width of the Previous and Next month button.

**prevNextButtonHeight** (optional)  
Number. Specify the height of the Previous and Next month button.  

**prevNextButtonBkColor** (optional)  
RGBA color table. The background color of the previous and next button.  

**prevNextTextColor** (optional)  
RGBA color table. The text color of the previous and next button.  

**templateStyle** (optional)  
String. The name of template to display the calendar. Values are "classic", "classic-1", "classic-2" and "classic-3". Please note that "classic-3" give the ability to change year as well.

**colorStyle** (optional)  
String. The color scheme of your calendar. You can either use a value here or customize it manually. Values are "red", "grey", "allBlue" and "whiteBlue".  

**noMonthNavigation** (optional)  
Boolean. If true, then the user will not be able to navigate to other months.     

### MONTH SECTION PARAMETERS  

**monthHeightBar** (optional)  
Number. The height of the monthly bar. The bar height is used against the hDialog value. Increase the hDialog if you want more space.  

**monthHeightBarColor** (optional)  
RGBA color table. The background color of the month bar.  

**monthTextColor** (optional)  
RGBA color table. The color of the text display in the month bar section.  

**monthNumberFont** (required)  
String. Font used to display the month string.  

**monthNumberFontSize** (optional)  
Number. The size of the text in Corona content points.  

**hideTheYear** (optional)  
Boolean. If true, the year will be hidden.    

### WEEKDAY SECTION PARAMETERS  

**weekDayFont** (required)  
String. Font used to display the week day string.  

**weekDayFontSize** (optional)  
Number. The size of the text in Corona content points. 

**weekDayHeightBar** (optional)  
Number. The height of the weekdaybar. The bar height is used against the hDialog value. Increase the hDialog if you want more space. 

**weekDayHeightBarColor** (optional)  
RGBA color table. The background color of the weekday bar.  

**weekDayTextColor** (optional)  
RGBA color table. The background color of the weekday text.  

**weekDayLineColor** (optional)  
RGBA color table. The background color of the the line separator between the weekday and the date section.  

### DAY SECTION PARAMETERS  

**dateNumberFont** (required)  
String. Font used to display the day string.  

**dateNumberFontSize** (optional)  
Number. The size of the text in Corona content points.       

**dateBkColor** (optional)  
RGBA color table. The background color of a date.  

**dateBkSelected** (optional)  
RGBA color table. The background color of a date when it is selected or touch.    

**todayDateNumberColor** (optional)  
RGBA color table. The color of the text of the current today's date.  

**todayDateNumberBkColor** (optional)  
RGBA color table. The color of the background of the current today's date.  


**dateNumberColor** (optional)  
RGBA color table. The color of the date text.  

**weekEndNumberColor** (optional)  
RGBA color table. The color of the weekend date text.  

**notInMonthNumberColor** (optional)  
RGBA color table. The color of the date text that are not in the current month but still display in the current month section.  

**dateBeforeTodayNumberColor** (optional)  
RGBA color table. The color of the date text for all date prior of today's date.  

**dateBkUnderlineSelected** (optional)  
RGBA color table. A small underline that show selection on top of the selected background dateBkSelected) field for a nicer visual. This option does not work in circle selection mode.  

**dateSelectedAsCircle** (optional)  
Boolean If true, then a circle is used to display selected date instead of a rectangle.  
        
**dateBkSeparator** (optional)  
Number. A value used to introduce spacing around the date rectangle.  

**selectDays** (optional)  
String. You can have the calendar show already some selected date. Fill a series of date in a string that are comma separated with the following format : yyyy-mm-dd or yyyy-m-d.
        
    selectDays = "2017-5-18,2017-4-19",

### HANDLER PARAMETERS  
        
**buttonHandler** (optional)  
Function. The callback method is called when a date have been selected. The callback receive the date with the following format : yyyy-mm-dd  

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