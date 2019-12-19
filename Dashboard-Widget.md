## Page Contents
- [Add Widget](#add-widget)
- [Widget Configuration](#widget-configuration)
- [Use Configuration attribute](#use-configuration-attribute)
- [Advanced Selection with Printing](#advanced-selection-with-printing)

# Add Widget
In order for the Widget to get displayed, it needs to be added first.The steps necessary to achieve that will be explained in the following section.

First, click on the button labeled "Add Widget". You can find it in the upper right corner.

The widget has now been successfully added to the dashboard. To prevent the widget from disappearing when the page is exited, the changes to the page need to be saved. Click on the button labeled "Save" in the upper right corner.

# Widget Configuration
In order to use and modify the basic functions, they need to be configured first. This chapter explains who to do this. This tutorial uses a new created widget. The steps with a widget that has already been configured are the same. 
1. First you have to click on the down arrow located in the upper right corner of the widget.

2. This will display a list of different entries that have different effects on the widget. Click in this list on the entry with heading "Settings". The heading of the entry may vary depending on the language you've set.

3. After you've done this, the settings for this widget will be displayed. Every widget and instance of an widget, has it own setting and aren't universal.

* ID of the work item which you want to use. 
* Checkbox, where you can select, if you want to load the details of all the linked WI of the given work item. Necessary if you want to display some of their info. Default not selected
* Select the configuration which should get used. For more information about how to setup a configuration and configure it, see the detailed **Wiki page Configuration**. 
* Select any Query which should be set as the default Query when trying to print the work item, with the applied configuration. The fourth file isn't required in to be set and can be leaved empty if wanted. 
* To confirm the changes, click on the button labeled **"OK"**. All the changes you've done should then get visible.

If you followed all the steps, the widget will have all the data it needs in order to display the work item with the configuration you've provided it with.

# Use Configuration attribute
Before a configuration can be used, it must be created. It is important that the configuration is created correctly and that no errors occur. 

To create a configuration, you can use the "Printable Workitem Configurator". You can find this tool by clicking the button labeled "Select ...", which is located on the line starting "Use Configuration", inside of the settings of the widgets.

For more information about the use of the "Printable Workitem Configurator" tool, see the detailed Wiki page Printable Workitem Dashboard Widget Configurator .

If the error message **"The given JSON - Configuration can't be read"** is being displayed, this means that your configuration is not correct and you should check your configuration, adjust it and try again.

# Advanced Selection with Printing
While Printing a Printable-Woritem, you have the possibility to select either a Plan or a Query. Doing that will allow you to use "Advanced Selection"

Syntax: **'start.id'** - **'end.id'**

**'start.id'**
-   The List-entry which you want to start with.
-   If you want to use the first value in the list you can instead of 1 either use 'start' or not add a number at all  
    -   ex: (Select everything from the first Value until and with the 10th value)  
        -   ``1-10``
        -   ``start-10``
        -   ``-10``

**'end.id'**
-   The List-entry which you want to end with.
-   If you want to use the last value in the list you can instead of using the number use 'end'
    -   ex: (Select everything from the 5th entry until the last one in a list with 10 entries)
        -   ``5-10``
        -   ``5-end``

  
**Multiple-Select**
-   You can use Multiple-Select in order to combine multiple selections.
-   You need to use ';' as the separator
    -   ex: (Select everything from the start until the 3th value and everything starting from the 7th value to the end)
    -   ``start-3;7-end``
    -   ``-3;7-end``

  
**extra Values**
-   You can use extra values for every selection
-   Extra values are displayed by showing the '&' character
-   You can use multiple extra Values per Selection
    -   Values
        -   %
            -   Is the Position divisible by a given Number
                -   ex: (Select everything from start to finish but only every second)
                    -   ``start-end&%2``
                    -   ``-end&%2``
                -   ex: (Select everything from start to finish but only if the ID is every second AND third)
                    -   ``start-end&%2&%3``
                    -   ``-end&%2&%3``
                -   ex: (Select everything from start to finish but only if the ID is every second OR third)
                    -   ``start-end&%2;start-end&%3``
                    -   ``-end&%2;-end&%3``
                -   ex: (Select everything from the start until the 3th value but only every second and everything starting from the 7th value to the end but only every third)
                    -   ``start-3&%2;7-end&%3``
                    -   ``-3&%2;-end&%3``