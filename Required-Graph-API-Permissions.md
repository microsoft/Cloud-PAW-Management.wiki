# Overview

The below Microsoft Graph API permissions are necessary for the operation of this web app.   
To grant these permissions, you will need to have [Global Administrator](https://docs.microsoft.com/en-us/azure/active-directory/roles/permissions-reference#groups-administrator) rights in Azure AD.      

# Permission List

- `User.Read.All`   
   Used to list all users so that they can be added to security groups and device configurations.
- `Group.ReadWrite.All`   
   Used to Manage security group existence and their membership in Azure AD.
- `Device.ReadWrite.All`  
   Used to list all AAD devices so that end users can select from a list instead of having to manually put in a GUID.   
   Also used for tagging the extension attribute of the PAW device so that CA can pick it up properly on the hardware enforcement side of things.
- `DeviceManagementManagedDevices.Read.All`
   Used to list all AAD devices so that end users can select from a list instead of having to manually put in a GUID.
- `DeviceManagementConfiguration.ReadWrite.All`   
   Used to manage configuration profiles and their assignments in MS Endpoint manager.   
- `DeviceManagementServiceConfig.ReadWrite.All`   
   Used to manage Autopilot Profiles and read Autopilot device data
- `DeviceManagementManagedDevices.PrivilegedOperations.All`   
   Used to issue Wipe commands to devices
- `DeviceManagementRBAC.ReadWrite.All`   
   Used to manage the scope tag that the app uses as well as store the app's config in the specified scope tag to eliminate the need for a DB.
- `RoleManagement.ReadWrite.Directory`   
   Used to manage role assigned security groups (SGs that can have AAD Roles assigned to them).
- `Policy.Read.All` and `Policy.ReadWrite.ConditionalAccess`   
   Used to manage the conditional access policies for individual users during the lifecycle management and for when the initial deployment occurs to implement health checks, and identity partitioning.   
_`Policy.Read.All` is necessary due to a known issue with the current Graph API, in the future `Policy.ReadWrite.ConditionalAccess` is all that will be necessary: https://docs.microsoft.com/en-us/graph/known-issues#permissions_