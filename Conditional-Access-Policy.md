Conditional Access Policies are critical to how Azure AD secures sign in.   
Below are the list of policies that are automatically deployed and why they are necessary for securing privileged access.

Quick Links:
- [Paw Compliance](#paw---compliance)
- Policy 2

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