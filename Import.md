# Introduction

Functionality is being worked on that allows you to copy content from tenant A to tenant B (source to destination). This will help streamline the setup process of a new tenant.

# Feedback wanted

This feature is actively being developed and tested, so please feel free to submit feedback and bug reports! Everything is appreciated.

# Pre reqs

You will need to create an app registration in both tenants. In the source tenant you will need read rights, and in the destination tenant you will need read and write.

[Please see the pre reqs section for details ](https://github.com/Kvikku/IntuneAssignments/wiki/Getting-started#prerequisites).

# Content that can be migrated

Currently the following content can be migrated automatically:


* Settings catalog
* Device config
* Compliance policy
* Autopilot
* Powershell scripts
* Remediation scripts
* macOS shell scripts
* Feature Update ( [Requires Windows licensing in the tenant](https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-10-expedite-updates#prerequisites) )
* Quality Update ( [Requires Windows licensing in the tenant ](https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-10-expedite-updates#prerequisites) )
* Windows Driver Update ( [Requires Windows licensing in the tenant ](https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-10-expedite-updates#prerequisites) )
* Windows Update Rings
* Apple BYOD profiles
* Filters
* Groups
* Windows Expedite Policy

# Content that are being worked on

* Conditional Access Policies
* App protection
* App configuration
* Applications



# How to use

## Configure authentication
Please follow these steps to start using the import functionality. It is recommended to have two browser sessions (or two different browsers) and being logged into both tenants for this part.

* Copy the Tenant ID and Client ID from both the source and destination tenant
* Start the application and navigate to "Intune Import-Export" from the home page. 

![image](https://github.com/user-attachments/assets/b9573611-e37c-485c-934d-acc7885b7bef)

* You've now arrived on the page for Import-Export. Click the Azure logo above "source" and enter the necessary information.

![image](https://github.com/user-attachments/assets/658cd1fc-bd40-411c-9be9-16cfb3835da3)

![image](https://github.com/user-attachments/assets/63d849e4-9af1-4f99-94a9-883885ec1352)

* Click "Login", and complete the authentication in your browser to the source tenant. 
* Repeat the same steps for "destination".

If done correctly you will see a visual cue in the left menu indicating that both tenants have been authenticated to.

![image](https://github.com/user-attachments/assets/4398ea45-76b0-4888-b4e5-5a937a7c05ec)


## Select content from source tenant

You may now select the content you want to migrate from the source tenant. 

Click the content types (Settings catalog, device compliance, etc...) and either search for a name or list all. 

The result will be displayed in the data grid below. 

All content that remains in the data grid will be imported when you click the _Import_ button, so you must remove the content you don't want to deploy by highlighting them and clicking _Clear Selected_ button


## (Optional) Select group assignment

If you would like to add group assignments you can check the box for that, and search and find the groups you want to include.

Remove the groups you don't want to assign, just like you did with the Intune content.


## (Optional) Select assignment filters

If you would like to add assignment filters you can check the box for that, and then highlight the filter you want.

Please note that only one filter can be applied for each import, and filters are platform specific. If you include a Windows filter for a macOS settings catalog, things will not work out so good.

## Import content

When you are happy with the content, assignments (optional) and filters (optional) you click the _Import_ button. 

A summary page will appear that details the import process.

Further details are available in the deployment log, located at C:\users\\$USERNAME\appdata\local\IntuneAssignments

# Known bugs and limitations

Below is a list of known bugs and limitations. These will be fixed in a coming patch (Soon TM).


* **Device compliance policies**

Scheduled actions for non compliance aren't being properly migrated.

* **Device configurations**

The template type _iOS Features_ is bugged in the Graph API.

* **ADMX ingested template**

Currently not supported.

* **Hybrid Autopilot profiles**

Currently not supported (who cares about it anyway...)

* **Windows Update rings**

There is a known bug where if you try to import 2 or more of these in the same import process only the first is imported. 

