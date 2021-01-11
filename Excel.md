# Excel Automation
Automates excel application by performing actions like read, set values, etc. MS Excel must be installed to use automation.

## Nodes
* [Open Workbook](#open-workbook)
* [Close Workbook](#close-workbook)

### Open Workbook
Opens/Activates Excel workbook or creates an empty one

| Parameter Name | Description |
| --- | --- |
| Filename | Full path of Excel spreadsheet. If filename is empty or filename can't be found on specified path, create a new Excel spreadsheet |
| Visible | When selected the Excel application is in the foreground and when it is cleared all done in the background |

### Close Workbook
Closes or Saves Excel workbook

| Parameter Name | Description |
| --- | --- |
| Filename | Full path of Excel spreadsheet |
| Action | Close/Save/Save As option |
