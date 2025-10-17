Welcome to the IntuneAssignments wiki!

# Prerequisites
![](https://img.shields.io/badge/START%20HERE-red)


There are some requirements and prerequisites you will need to take care of before using the application. 

Please read through this section carefully.

## Azure tenant

You will need access to an Azure tenant.



## App registration

As of 17/10/2025 the app will now use the default Microsoft Graph Command Line Tools enterprise application in Entra ID. No need to create an app registration anymore!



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

