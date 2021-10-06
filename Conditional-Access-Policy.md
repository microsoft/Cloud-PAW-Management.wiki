Conditional Access Policies are critical to how Azure AD secures sign in.   
Below are the list of policies that are automatically deployed and why they are necessary for securing privileged access.

Quick Links:
- [Paw - Compliance](#paw---compliance)
- [Paw - User Risk](#paw---user-risk)
- [Paw - Sign-in Risk](#paw---sign-in-risk)
- [Paw - OS Enforcement](#paw---os-enforcement)
- [Paw - Location](#paw---location)
- [Paw - Legacy Auth](#paw---legacy-auth)
- [Paw - Hardware Enforcement](#paw---hardware-enforcement)
- [Paw - MCAS](#paw---mcas)
- [Paw - MFA](#paw---mfa)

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

## Paw - Legacy Auth
- **Setting Name:** Paw - Legacy Auth
- **Description:**   
Prevents signing in if user is utilizing legacy authentication such as Exchange ActiveSync, POP, IMAP, SMTP. 
- **Why it is needed (what does it secure against):**   
Ensures sign ins are only coming from modern authentication.
- **Who this applies to:**   
Azure AD Groups: PAW Devices & Privileged Users
- **When the policy triggers:**   
A sign in will be blocked if a user in PAW Devices or Privileged Users attempts to sign into any cloud app utilizing legacy authentication

## Paw - Hardware Enforcement
- **Setting Name:** Paw - Hardware Enforcement
- **Description:**   
Prevents signing in if user is not signing in from a PAW configured device. Devices must meet the naming convention set through Intune Autopilot and a custom extension attribute to be allowed sign in from this policy.
- **Why it is needed (what does it secure against):**   
Ensures sign ins are only coming from PAW configured devices
- **Who this applies to:**   
Azure AD Groups: PAW Devices & Privileged Users
- **When the policy triggers:**   
A sign in will be blocked if a user in PAW Devices or Privileged Users attempts to sign into any cloud app utilizing a device not meeting the custom extension attribute and not falling under the autopilot naming convention.

## Paw - MCAS
- **Setting Name:** Paw - MCAS
- **Description:**   
Sends all cloud sessions over to Microsoft Cloud App Security
- **Why it is needed (what does it secure against):**   
Ensures sessions are going over to Microsoft Cloud App Security for tracking, additional policy configuration, and security controls.
- **Who this applies to:**   
Azure AD Groups: PAW Devices & Privileged Users
- **When the policy triggers:**   
When any user from PAW Devices or Privileged Users accesses any cloud app.


## Paw - MFA
- **Setting Name:** Paw - MFA
- **Description:**   
Requires a multi-factor credential when signing in. 
- **Why it is needed (what does it secure against):**   
Ensures sign ins are protected through multi-factor authentication
- **Who this applies to:**   
Azure AD Groups: PAW Devices & Privileged Users
- **When the policy triggers:**   
All sign-ins by members of PAW Devices and Privileged Users will require a MFA token


