# Web Application Automation
NodeBot RPA uses chromedriver to automate browsers.

## Nodes
* [New Session](#new-session)
* [Navigate to URL](#navigate-to)
* [Send Keys](#send-keys)
* [Mouse](#mouse)
* [Alert](#alert)
* [Set Element](#set-element)
* [Get Element](#get-element)
* [Window Actions](#window-actions)
* [Set Title](#set-title)
* [Switch Frame](#switch-frame)
* [Switch Window](#switch-window)
* [Get Window](#get-window)
* [Execute Script](#execute-script)
* [Take Screenshot](#take-screenshot)
* [Scrape Table](#scrape-table)
* [Extract Data](#extract-data)

### New Session
Open browser with a blank page

| Parameter Name | Description |
| --- | --- |
| Browser | Supports only Chrome now |
| Implicit | Wait time for trying to find any element |
| Script | Wait time for executing a script |
| PageLoad | Wait time for navigating to address |
| Maximize | Maximizes the browser window |
| Session Name | Assign a name to the session to use it later |

### Navigate To
Navigates to url

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Url | URL of web site |
| Wait Until Page Load | Waits until web page loaded |

### Send Keys
Send keys to web element

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| XPath | XPath of web element |
| Text | Text to be typed. You can use hotkeys between {} eg. {CTRL}. Use {NULL} to release hotkeys |
| Clear | Clears web element text before typing |
| Wait Until Item Visible | Waits until web element visible |

### Mouse
Perform mouse actions

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| XPath | XPath of web element |
| Action | Mouse action (move, click, double click, mouse down, mouse up) |
| Button | Mouse button (left, right, middle) |
| Offset X | X Offset of web element |
| Offset Y | Y Offset of web element |
| Wait Until Item Visible | Waits until web element visible before mouse action |

### Alert
Perform alert popup window actions

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Action | Accept or dismiss alert. Use send keys action to enter text |
| Text | Text result of alert |

### Set Element
Sets element value or attribute value. Use send keys to enter text, use this to change values (eg combobox, select) or to change attribute values.

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Element | XPath of web element |
| Attribute | Attribute name |
| Text | Value to set |

### Get Element
Gets element text, value or attribute values.

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Action | You can get text, value, attribute value, status (selected, enabled, displayed, exists) and count of element|
| Element | XPath of web element |
| Attribute | Attribute name |
| Result variable name | Specifies the variable name to assign the output. Output result is storing on local. |

### Window Actions
Perform browser window related actions

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Action | You can perform these actions. Actions are Close, Navigate Back, Navigate Forward, Maximize Window, Minimize Window, Full Screen and Refresh |

### Set Title
Changes current window title

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Title | New window title |

### Switch Frame
Perform switch frame actions

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Action | Switch actions, Frame : Switch to frame given xpath. Parent Frame : Switch to parent of current frame. Default Content : Switch to content of current window |
| Element | XPath of Frame |

### Switch Window
Perform switch window actions

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Action | Switch actions, Match Title, Next Window, Previous Window, First Window, Last Window |
| Title| Title of target window. You can use wildcards like * or leave blank for empty title |

### Get Window
Gets Window title or url

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Action | Title or URL |
| Result variable name | Specifies the variable name to assign the output. Output result is storing on local. |

### Execute Script
Executes javascript and returns result of script

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Script | Javascript code. Example : return document.readyState; |
| Result variable name | Specifies the variable name to assign the output. Output result is storing on local. |


### Take Screenshot
Takes screenshot of window or web element

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Element | Xpath of element. If blank means window screenshot |
| File Name | Save screenshot to file |

### Scrape Table
Scrapes table data. 

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Table | Xpath of table element |
| Header | Xpath of table header element (Rest of table)|
| Row | Xpath of table row element (Rest of table)|
| Col | Xpath of table column element  (Rest of table)|
| Is First Record Header? | Use first record as header |
| Result Variable Name | Specifies the variable name to assign the output. Output result is storing on local |

### Extract Data
Extracts datas. 

| Parameter Name | Description |
| --- | --- |
| Session Name | Name of created session. Usage: ${Name of session} |
| Scrape Data | Scrape information. You can use Web Data Scraping tool result text. |
| Result Variable Name | Specifies the variable name to assign the output. Output result is storing on local |