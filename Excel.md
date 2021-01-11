# Excel Automation
Automates excel application by performing actions like read, set values, etc. MS Excel must be installed to use automation.

## Nodes
* [Open Workbook](#open-workbook)
* [Close Workbook](#close-workbook)
* [Add Sheet](#add-sheet)
* [Active Sheet](#active-sheet)
* [Active Workbook](#active-workbook)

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

### Add Sheet
Adds or activates sheet

| Parameter Name | Description |
| --- | --- |
| Sheet Name | Name of sheet |
| Sheet Index | Index of sheet. If sheet index is zero, uses sheet name |
| Add New Sheet | If it is checked, a new sheet using sheet name will be added |

### Active Sheet
Returns active sheet of workbook

| Parameter Name | Description |
| --- | --- |
| Variable | Specifies the variable name to assign the output. Output result is storing on local. You can get sheet name via msg.payload also. |

### Active Workbook
Returns active workbook name

| Parameter Name | Description |
| --- | --- |
| Variable | Specifies the variable name to assign the output. Output result is storing on local. You can get sheet name via msg.payload also. |


