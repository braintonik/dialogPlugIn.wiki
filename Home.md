The Dialog plugin is a [CoronaLabs plugin.](https://marketplace.coronalabs.com/plugin/braintonik-dialog) to handle the display of various type of dialogs. Many parameters can be customized for each type of dialog. 

# Syntax
local braintonikDialog = require "plugin.braintonik-dialog"

# Dialog Functions
[braintonikDialog.displayCarouselDialog( options )](https://github.com/braintonik/dialogPlugIn/wiki/displayCarouselDialog)   
[braintonikDialog.displayPopupDialog( options )](https://github.com/braintonik/dialogPlugIn/wiki/displayPopupDialog)  
[braintonikDialog.displayInfoDialog( options )](https://github.com/braintonik/dialogPlugIn/wiki/displayInfoDialog)  
[braintonikDialog.displayCalendarDialog( options )](https://github.com/braintonik/dialogPlugIn/wiki/displayCalendarDialog)  
[braintonikDialog.displaySlidingDialog( options )](https://github.com/braintonik/dialogPlugIn/wiki/displaySlidingDialog)  
[braintonikDialog.applyOptionsFromTemplate( options )](https://github.com/braintonik/dialogPlugIn/wiki/applyOptionsFromTemplate)  
[braintonikDialog.addTransition( options )](https://github.com/braintonik/dialogPlugIn/wiki/addTransition)  
[braintonikDialog.addBackgroundOptions( options )](https://github.com/braintonik/dialogPlugIn/wiki/addBackgroundOptions)  

# Widget Functions
[braintonikDialog.newUIButton( options )](https://github.com/braintonik/dialogPlugIn/wiki/newUIButton) 

# Project Configuration

**Corona Store Activation**

In order to use this plugin, you must activate the plugin at the [Corona Store](https://marketplace.coronalabs.com/plugin/braintonik-dialog).

**SDK**

When you build using the Corona Simulator, the server automatically takes care of integrating the plugin into your project.

All you need to do is add an entry into a plugins table of your build.settings. The following is an example of a minimal build.settings file:


    settings =
    {
        plugins =
        {
            ["plugin.braintonik-dialog"] =
            {
                publisherId = "com.braintonik",
            },
        },
    }