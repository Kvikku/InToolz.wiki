# Introduction

Functionality is being worked on that allows you to copy content from tenant A to tenant B (source to destination). This will help streamline the setup process of a new tenant.

# Feedback wanted

This feature is actively being developed and tested, so please feel free to submit feedback and bug reports! Everything is appreciated.

# Pre reqs

You will need to create an app registration in both tenants. In the source tenant you will need read rights, and in the destination tenant you will need read and write.

[Please see the pre reqs section for details ](https://github.com/Kvikku/IntuneAssignments/wiki/Getting-started#prerequisites).




# How to use

1. In the Settings page (gear icon), log in as source and destination tenant
2. Open the Import page
3. List all content in the source tenant
4. Highlight the content **you do not want to import** and use the **clear selected** button to remove them from the grid
5. (Optional) Add groups and filters as assignment. They will be retrieved from the destination tenant
6. Click the **Import** button



Please note that only one filter can be applied for each import, and filters are platform specific. If you include a Windows filter for a macOS settings catalog, things will not work out so good.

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

