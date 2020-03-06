# General template issues

**Generic possible issues**

There are certain issues that are common to many of the app templates based on Power Apps.

### Problems deploying to a tenant

**1. Cannot find the data source “Data source name”.**

**Reasons**: This error usually occurs when SharePoint site/list does not exist or it belongs to a different tenant.

**Fix**: Navigate to the Power Apps portal and edit the app.

Ensure the SharePoint list you created is added properly, refresh the data connection and Save the file.

### Problems related to SharePoint list creation

**1. Cannot create column in SharePoint list.**

While creating column in SharePoint list, an error occurs showing that 'A column with this name already exists'.

**Fix**: Right click on +Add column > More > Fill the column name and type > Create

### Problems related to PowerShell script

**1. Cannot run PowerShell script**

While running PowerShell script, sometimes user gets 'SharePoint pnp error'.

**Fix**: If this type of error occurs then run this command in the command prompt "Install-Module SharePointPnPPowerShellOnline"

**2. File  is not digitally signed**

While running PowerShell script, sometimes user gets an error showing 'File  is not digitally signed'.

**Fix**: If this type of error occurs then run this command in the command prompt "Set-ExecutionPolicy -ExecutionPolicy unrestricted"
 
**Didn't find your problem here?**


Please, report the issue [here](https://github.com/OfficeDev/microsoft-teams-apps-incentives/issues/new)
