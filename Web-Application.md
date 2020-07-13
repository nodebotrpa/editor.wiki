# Web Application Automation
NodeBot RPA uses chromedriver to automate browsers.

## Nodes
* [New Session](#new-session)
* [Navigate to URL](#navigate-to)
* [Send Keys](#send-keys)
* [Mouse](#mouse)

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