Welcome to the IntuneAssignments wiki!

# Prerequisites
![](https://img.shields.io/badge/START%20HERE-red)


There are some requirements and prerequisites you will need to take care of before using the application. 

Please read through this section carefully.

## Azure tenant

You will need access to an Azure tenant.



## App registration


You will need to create an App Registration in your Azure tenant. 

This application will be granted the necessary permissions to complete the deployments in Microsoft Intune.

The application should look something like this:

- Name - Intune Bulk Assignments (or whatever you want)
- Supported account types - Accounts in this organization only
- Redirect URL - Mobile and desktop clients - use the default provided in the GUI:
   - http://localhost/

_Do not tick any of the default URLs provided by Microsoft, or authentication will fail!_

Image added below for clarity (how it should look when accessing redirect URLs/Authentication after adding the app reg):

![image](https://github.com/user-attachments/assets/8f3596cb-bcdd-4ba2-8a76-6b68a8d95954)




## API Permissions

The app registration requires the following permissions as type _Delegated_ (Not _Application_).

- DeviceManagementApps.ReadWrite.All
- DeviceManagementConfiguration.ReadWrite.All
- DeviceManagementManagedDevices.ReadWrite.All
- DeviceManagementServiceConfig.ReadWrite.All
- User.Read
- Group.Read.All
- Organization.Read.All

These permissions are needed to both read and write in the Intune environment.

### API Permissions for import functionality

If you are going to use the import functionality of the app, the app registration in the destination tenant must have read/write rights for groups if you wish to import groups.


## Authentication

### User based authentication

- Authenticate in the app with your Entra admin account. You will need to supply the tenant and application ID.

