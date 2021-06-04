### Overview

The application stores its configuration in the Microsoft Endpoint Manager scope tag description field rather than needing to store it in a database.   
Because of this, do not change the scope tag that was configured by the application, otherwise you could cause issues with the management of your PAWs.   
Order of the description's items does not matter, the below config is displayed in a logical order, but the actual values may be in any order depending on the initialization of features and which order they were turned on.   
The maximum size of the description field is `1024` characters (including whitespaces and newlines).

### The current configuration specification lays out the below sections:
- [PAWSecGrp](#PAWSecGrp)
- [UsrSecGrp](#UsrSecGrp)
- [SiloRootGrp](#SiloRootGrp)
- [DevIdentCondPol](#DevIdentCondPol)

### Example Config:

```
PAWSecGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e
UsrSecGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e
SiloRootGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e
DevIdentCondPol=9ed1e179-e179-9ed1-79e1-d19e79e1d19e
```

---

### PAWSecGrp
**Expected Data:**   
The GUID of the Security Group that is the parent of all of the individual PAW security groups.

**Description:**   
This is used as the root search point to identify all of the PAW devices.   
The application will treat all device identities and security groups under this SG to be PAW devices (where there is a 1:1 relationship for PAWs and SGs to target individual policies to individual PAWs.

**Example:**   
`PAWSecGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e`

---

### UsrSecGrp
**Expected Data:**   
The GUID of the Security Group that is the parent of all of the privileged users (Tier 0 or 1).

**Description:**   
This security group houses all of the privileged users.   
This is essentially the global silo that all priv users are a part of. All of the sec policies that apply to all priv users are assigned here.   
The SILOs should not be children of this security group. They should have their own top level SG.

**Example:**   
`UsrSecGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e`

---

### SiloRootGrp
**Expected Data:**   
The GUID of the Security Group that is the parent of all of the SILO Security Groups.

**Description:**    
The Root SILO Security Group is used to a relationship to the rest of the SILOs.   
All security groups that are a member of the root SILO group are considered to be individual SILOs from a management perspective.   
This security group should not be the same as the privileged users group that lists all of the privileged users.

**Example:**   
`SiloRootGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e`

---

### DevIdentCondPol
**Expected Data:**   
This is the GUID of the Conditional Access policy that manages device identity enforcement.

**Description:**   
This is the conditional access policy that can do hardware enforcement.   
The PAW Management app will maintain a list of current PAWs and use this conditional access policy to enforce that logins are happening from the proper devices rather than from unauthorized hardware.

**Example:**   
`DevIdentCondPol=9ed1e179-e179-9ed1-79e1-d19e79e1d19e`

---
