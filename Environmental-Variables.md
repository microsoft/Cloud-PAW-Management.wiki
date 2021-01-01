# Environmental Variables
### The environmental variables that are used to configure the web app are as follows:

* [Client_GUID](#Client_GUID)
* [Client_Secret](#Client_Secret)
* [Tenant_ID](#Tenant_ID)
* [Managed_ID_GUID](#Managed_ID_GUID)

---

## Client_GUID

* Mandatory: true
* Expected string format: GUID, no braces
* Description:   
The Client GUID is the Application (client) ID of the application registration in Azure AD.
* Example:   
`123e4567-e89b-12d3-a456-426614174000`

---

## Client_Secret

* Mandatory: true
* Expected string format: String
* Description:   
The Client Secret variable is the password that was generated in the application registration.
* Example:   
`Lz5T42u0.PMMAZg2wn-yy.6I.5EV4n6KYc`

---

## Tenant_ID

* Mandatory: true
* Expected string format: GUID, no braces
* Description:   
This is the ID of the tenant that the application registration is registered in.
* Example:   
`123e4567-e89b-12d3-a456-426614174000`

---

## Managed_ID_GUID

* Mandatory: false
* Expected string format: GUID, no braces
* Description:   
This variable is only necessary if you would like to use a user assigned managed identity. This variable is not necessary for system assigned managed identities.
If it is not specified, the application will attempt to retrieve a system managed identity authentication token.
If this variable is specified, the system will attempt to retrieve a access token using a user assigned managed identity.
* Example:   
`123e4567-e89b-12d3-a456-426614174000`