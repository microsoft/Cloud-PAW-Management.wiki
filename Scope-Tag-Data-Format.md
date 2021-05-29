### Overview

The application stores its configuration in the Microsoft Endpoint Manager scope tag description field rather than needing to store it in a database.   
Because of this, do not change the scope tag that was configured by the application, otherwise you could cause issues with the management of your PAWs.   
Order of the description's items does not matter, the below config is displayed in a logical order, but the actual values may be in any order depending on the initialization of features and which order they were turned on.   
The maximum size of the description field is `1024` characters (including whitespaces and newlines).

### The current configuration specification lays out the below sections:
- [PAWSecGrp](#PAWSecGrp)
- [UsrSecGrp](#UsrSecGrp)
- [SiloRootGrp](#SiloRootGrp)
- [CondPol](#CondPol)

### Example Config:

```
Configuration Data for the Cloud PAW Management App.
DO NOT EDIT THIS!
PAWSecGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e
UsrSecGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e
SiloRootGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e
CondPol=9ed1e179-e179-9ed1-79e1-d19e79e1d19e
```

### PAWSecGrp
Expected Data: The GUID of the Security Group that is the parent of all of the individual PAW security groups.   
Description:   
lorem ipsum   
Example:   
`PAWSecGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e`

### UsrSecGrp
Expected Data: lorem ipsum   
Description:   
lorem ipsum   
Example:   
`UsrSecGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e`

### SiloRootGrp
Expected Data: lorem ipsum   
Description:   
lorem ipsum   
Example:   
`SiloRootGrp=9ed1e179-e179-9ed1-79e1-d19e79e1d19e`

### CondPol
Expected Data: lorem ipsum   
Description:   
lorem ipsum   
Example:   
`CondPol=9ed1e179-e179-9ed1-79e1-d19e79e1d19e`