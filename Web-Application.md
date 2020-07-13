# Web Application Automation
NodeBot RPA uses chromedriver to automate browsers.

## Nodes
* [New Session](#new-session)
* [Navigate to URL](#navigate-to)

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
| Session Name | Name of opened session. Usage: ${Session Name} |
| Url | URL of web site |
| Wait Until Page Load | Waits until web page loaded |