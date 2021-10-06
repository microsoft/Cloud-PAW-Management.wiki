Conditional Access Policies are critical to how Azure AD secures sign in.   
Below are the list of policies that are automatically deployed and why they are necessary for securing privileged access.

Quick Links:
- [Paw - Compliance](#paw---compliance)
- [Paw - User Risk](#paw---user-risk)
- [Paw - Sign-in Risk](#paw---sign-in-risk)
- [Paw - OS Enforcement](#paw---os-enforcement)
- [Paw - Location](#paw--location)

## Paw - Compliance
- **Setting Name:** Paw - Compliance
- **Description:**   
Requires devices to be marked as compliant and requires MFA sign in
- **Why it is needed (what does it secure against):**   
Forces devices to be managed devices and requires MFA to protect all cloud apps
- **Who this applies to:**   
Azure AD Groups: PAW Devices & Privileged Users
- **When the policy triggers:**   
When a user in the PAW Devices or Privileged User group attempts to access any cloud app.

## Paw - User Risk
- **Setting Name:** Paw - User Risk
- **Description:**   
Prevents signing in if user has a user risk of Low/Medium/High
- **Why it is needed (what does it secure against):**   
If a user risk of Low/Medium/High is detected, it will block the sign in
- **Who this applies to:**   
Azure AD Groups: PAW Devices & Privileged Users
- **When the policy triggers:**   
When a user in the PAW Devices or Privileged User group attempts to access any cloud app with a user risk of Low/Medium/High, their sign in will be blocked. 

## Paw - Sign-in Risk
- **Setting Name:** Paw - Sign-in Risk
- **Description:**   
Prevents signing in if user has a sign-in risk of Low/Medium/High
- **Why it is needed (what does it secure against):**   
If a sign-in risk of Low/Medium/High is detected, it will block the sign in
- **Who this applies to:**   
Azure AD Groups: PAW Devices & Privileged Users
- **When the policy triggers:**   
When a user in the PAW Devices or Privileged User group attempts to access any cloud app with a sign-in risk of Low/Medium/High, their sign in will be blocked. 

## Paw - OS Enforcement
- **Setting Name:** Paw - OS Enforcement
- **Description:**   
Prevents signing in if user is NOT using Windows OS
- **Why it is needed (what does it secure against):**   
Ensures sign ins are only coming from Windows OS machines
- **Who this applies to:**   
Azure AD Groups: PAW Devices & Privileged Users
- **When the policy triggers:**   
A sign in will be blocked if a user in PAW Devices or Privileged Users attempts to sign into any cloud app from a NON Windows OS

## Paw - Location
- **Setting Name:** Paw - Location
- **Description:**   
Prevents signing in if user is NOT in the United States
- **Why it is needed (what does it secure against):**   
Ensures sign ins are only coming from United States based IPs
- **Who this applies to:**   
Azure AD Groups: PAW Devices & Privileged Users
- **When the policy triggers:**   
A sign in will be blocked if a user in PAW Devices or Privileged Users attempts to sign into any cloud app from outside the United States