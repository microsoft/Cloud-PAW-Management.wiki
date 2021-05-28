## The below permissions are necessary for operation of the app.
- `Group.ReadWrite.All` Used to Manage security group existence and their membership in Azure AD
- `DeviceManagementConfiguration.ReadWrite.All` Used to manage configuration profiles and their assignments in MS Endpoint manager
- `DeviceManagementRBAC.ReadWrite.All` Used to manage the scope tag that the app uses as well as store the app's config in the specified scope tag to eliminate the need for a DB
- ?`AdministrativeUnit.ReadWrite.All`? Used to manage Administrative Units and sync user(s) to the specified AUs in Azure AD