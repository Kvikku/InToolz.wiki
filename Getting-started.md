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

### Source tenant

The app registration requires the following permissions as type _Delegated_ (Not _Application_)

* "openid",
* "offline_access",
* "User.Read",
* "Directory.Read.All",
* "Policy.Read.All",
* "AuditLog.Read.All",
* "Reports.Read.All",
* "RoleManagement.Read.All",
* "Application.Read.All",
* "DelegatedPermissionGrant.Read.All",
* "DeviceManagementApps.ReadWrite.All",
* "DeviceManagementCloudCA.ReadWrite.All",
* "DeviceManagementConfiguration.ReadWrite.All",
* "DeviceManagementManagedDevices.ReadWrite.All",
* "DeviceManagementRBAC.ReadWrite.All",
* "DeviceManagementScripts.ReadWrite.All",
* "DeviceManagementServiceConfig.ReadWrite.All",
* "Group.ReadWrite.All"


### Destination tenant

* "openid",
* "offline_access",
* "User.Read",
* "Directory.Read.All",
* "Policy.Read.All",
* "AuditLog.Read.All",
* "Reports.Read.All",
* "RoleManagement.Read.All",
* "Application.Read.All",
* "DelegatedPermissionGrant.Read.All",
* "DeviceManagementApps.Read.All",
* "DeviceManagementCloudCA.Read.All",
* "DeviceManagementConfiguration.Read.All",
* "DeviceManagementManagedDevices.Read.All",
* "DeviceManagementRBAC.Read.All",
* "DeviceManagementScripts.Read.All",
* "DeviceManagementServiceConfig.Read.All",
* "Group.ReadWrite.All"


These permissions are needed to both read and write in the Intune environment, to find groups for assignment, and to find the tenant name.



