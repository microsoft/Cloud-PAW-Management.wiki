## The below permissions are necessary for operation of the app.
- `User.Read.All`   
   Used to list all users so that they can be added to security groups and device configurations.
- `Group.ReadWrite.All`   
   Used to Manage security group existence and their membership in Azure AD.
- `Device.Read.All`   
   Used to list all devices so that end users can select from a list instead of having to manually put in a GUID.
- `DeviceManagementConfiguration.ReadWrite.All`   
   Used to manage configuration profiles and their assignments in MS Endpoint manager.
- `DeviceManagementRBAC.ReadWrite.All`   
   Used to manage the scope tag that the app uses as well as store the app's config in the specified scope tag to eliminate the need for a DB.
- `RoleManagement.ReadWrite.Directory`   
   Used to manage role assigned security groups (SGs that cane have AAD Roles assigned to them.
- ?`AdministrativeUnit.ReadWrite.All`?   
   Used to manage Administrative Units and sync user(s) to the specified AUs in Azure AD.