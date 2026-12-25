# Changelog

This baseline continues [Cloudshield-io/Conditional-Access-Framework](https://github.com/Cloudshield-io/Conditional-Access-Framework). Each current policy is listed below with its versions and the changes between those versions.

Original CloudShield policies were `v1.0`. A group rename alone does not bump a policy version. A change to targeting, grant, session, filter, named location, or exclude-group model does.

Policy JSON under [`Config/ConditionalAccess/`](Config/ConditionalAccess/) is the source of truth.

## Groups

| Original name | Current name |
|---------------|--------------|
| `SGU - CSB - CA400-BreakGlassAccounts` | `CSB - CA - Persona - BreakGlassAccounts` |
| `SGU - CSB - CA500-ServiceAccounts` | `CSB - CA - Persona - ServiceAccounts` |
| `SGU - CSB - CA###-… - Exclude` | Category groups: `CSB - CA - Exclusion - Multifactor Authentication`, `Phishing Resistant Authentication`, `Legacy Authentication`, `Authentication Flows`, `Session Protection`, `Device Compliance`, `App Protection` |

Category exclude groups are role-assignable.

## Named locations

| Original | Current |
|----------|---------|
| `HIGH RISK COUNTRIES` | `HIGH THREAT COUNTRIES` |

## Admin roles

Admin include and exclude lists now contain 40 roles. The original 24 roles are kept. These 16 roles were added:

- Hybrid Identity Administrator
- Domain Name Administrator
- Groups Administrator
- Identity Governance Administrator
- Lifecycle Workflows Administrator
- External Identity Provider Administrator
- Tenant Governance Administrator
- Directory Writers
- Azure DevOps Administrator
- SharePoint Advanced Management Administrator
- Knowledge Administrator
- Knowledge Manager
- Yammer Administrator
- Partner Tier1 Support
- Partner Tier2 Support
- Customer Delegated Admin Relationship Administrator

## Policies

### CA000 — Global register security info

Current: `CA000-CSB-L3-Global-IdentityProtection-RegisterSecurityInfo-AnyPlatform-StrengthMFA-v1.3`  
Original: `CA001-CSB-L1-Global-IdentityProtection-RegisterSecurityInfo-AnyPlatform-StrengthMFA-v1.0`

| Version | Changes |
|---------|---------|
| Original `CA001` `v1.0` | MFA when registering security info. Guests excluded. Break glass and a per-policy exclude group. |
| `CA001` `v1.1` | Exclude group changed to `CSB - CA - Exclusion - Multifactor Authentication`. |
| `CA000` `v1.2` | Number changed from `CA001` to `CA000`. Guests included. |
| `CA000` `v1.3` | Level changed from `L1` to `L3`. |

### CA001 — Global admin portals MFA

Current: `CA001-CSB-L2-Global-IdentityProtection-AdminPortals-AnyPlatform-StrengthMFA-v1.1`  
Original: `CA004-CSB-L2-Global-IdentityProtection-AdminPortals-AnyPlatform-StrengthMFA-v1.0`

| Version | Changes |
|---------|---------|
| Original `CA004` `v1.0` | MFA for Microsoft admin portals. Break glass and a per-policy exclude group. |
| `CA001` `v1.1` | Number changed from `CA004` to `CA001`. Exclude groups are now only the break-glass group. |

### CA030 — Block legacy authentication

Current: `CA030-CSB-L1-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-LegacyAuthentication-BLOCK-v1.1`  
Original: `CA030-CSB-L1-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-LegacyAuthentication-BLOCK-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block legacy authentication. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `CSB - CA - Exclusion - Legacy Authentication`. |

### CA031 — Block authentication transfer

Current: `CA031-CSB-L2-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-AuthenticationTransfer-BLOCK-v1.1`  
Original: `CA031-CSB-L2-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-AuthenticationTransfer-BLOCK-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block authentication transfer. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `CSB - CA - Exclusion - Authentication Flows`. |

### CA032 — Block device code flow

Current: `CA032-CSB-L2-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-DeviceCodeFlow-BLOCK-v1.1`  
Original: `CA032-CSB-L2-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-DeviceCodeFlow-BLOCK-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block device code flow. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `CSB - CA - Exclusion - Authentication Flows`. |

### CA033 — Block unknown platforms

Current: `CA033-CSB-L2-Global-AttackSurfaceReduction-AnyApp-UnknownPlatforms-BLOCK-v1.1`  
Original: `CA033-CSB-L2-Global-AttackSurfaceReduction-AnyApp-UnknownPlatforms-BLOCK-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block unknown platforms. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. |

### CA034 — Block high-threat countries

Current: `CA034-CSB-L4-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-HighThreatCountries-BLOCK-v1.2`  
Original: `CA034-CSB-L4-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-HighRiskCountries-BLOCK-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block `HIGH RISK COUNTRIES`. Break glass, a per-policy exclude group, and a service-account location exclude group. |
| `v1.1` | Name token changed to `HighThreatCountries`. Exclude groups are now only the break-glass group. |
| `v1.2` | Named location renamed from `HIGH RISK COUNTRIES` to `HIGH THREAT COUNTRIES`. |

### CA050 — MFA for device register or join

Current: `CA050-CSB-L1-Global-DeviceProtection-RegisterOrJoin-AnyPlatform-StrengthMFA-v1.1`  
Original: `CA050-CSB-L1-Global-DeviceProtection-RegisterOrJoin-AnyPlatform-StrengthMFA-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | MFA when registering or joining a device. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. |

### CA100 — Admin phishing-resistant MFA

Current: `CA100-CSB-L2-Admins-IdentityProtection-AnyApp-AnyPlatform-StrengthPhishingResistantMFA-v1.1`  
Original: `CA100-CSB-L2-Admins-IdentityProtection-AnyApp-AnyPlatform-StrengthPhishingResistantMFA-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Phishing-resistant MFA for 24 admin roles. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `CSB - CA - Exclusion - Phishing Resistant Authentication`. Admin role list expanded from 24 to 40. |

### CA101 — Admin register security info

Current: `CA101-CSB-L2-Admins-IdentityProtection-RegisterSecurityInfo-AnyPlatform-StrengthPhishingResistantMFAorTAP-v1.1`  
Original: `CA101-CSB-L2-Admins-IdentityProtection-RegisterSecurityInfo-AnyPlatform-StrengthPhishingResistantMFAorTAP-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Phishing-resistant MFA or TAP when admins register security info. 24 roles. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. Admin role list expanded from 24 to 40. |

### CA120 — Admin sign-in frequency

Current: `CA120-CSB-L2-Admins-SessionProtection-AnyApp-AnyPlatform-SigninFrequency-v1.3`  
Original: `CA120-CSB-L2-Admins-SessionProtection-AnyApp-AnyPlatform-SigninFrequency-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | 9-hour sign-in frequency for 24 admin roles. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `CSB - CA - Exclusion - Session Protection`. |
| `v1.2` | Admin role list expanded from 24 to 40. |
| `v1.3` | Sign-in frequency changed from 9 hours to 10 hours. |

### CA121 — Admin persistent browser

Current: `CA121-CSB-L2-Admins-SessionProtection-AnyApp-AnyPlatform-PersistentBrowser-v1.2`  
Original: `CA121-CSB-L2-Admins-SessionProtection-AnyApp-AnyPlatform-PersistentBrowser-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Never-persistent browser for 24 admin roles. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `CSB - CA - Exclusion - Session Protection`. |
| `v1.2` | Admin role list expanded from 24 to 40. |

### CA122 — Admin disable resilience defaults

Current: `CA122-CSB-L4-Admins-SessionProtection-AnyApp-AnyPlatform-DisableResilience-v1.1`  
Original: `CA122-CSB-L4-Admins-SessionProtection-AnyApp-AnyPlatform-DisableResilience-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Disable authentication resilience defaults for 24 admin roles. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. Admin role list expanded from 24 to 40. |

### CA200 — Users MFA

Current: `CA200-CSB-L1-Users-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA-v1.4`  
Original: `CA000-CSB-L1-Global-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA-v1.0`

| Version | Changes |
|---------|---------|
| Original `CA000` `v1.0` | Global MFA for all users. Break glass and a per-policy exclude group. |
| `CA200` `v1.3` | Persona changed from Global to Users. Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - Multifactor Authentication`. |
| `CA200` `v1.4` | Guests excluded. |

### CA201 — Users phishing-resistant MFA

Current: `CA201-CSB-L2-Users-IdentityProtection-AnyApp-AnyPlatform-StrengthPhishingResistantMFA-v1.3`  
Original: `CA200-CSB-L2-Users-IdentityProtection-AnyApp-AnyPlatform-StrengthPhishingResistantMFA-v1.0`

| Version | Changes |
|---------|---------|
| Original `CA200` `v1.0` | Phishing-resistant MFA for members. 24 admin roles excluded. Break glass and a per-policy exclude group. |
| `CA200` `v1.1` | Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - Phishing Resistant Authentication`. |
| `CA201` `v1.2` | Number changed from `CA200` to `CA201`. |
| `CA201` `v1.3` | Admin exclude list expanded from 24 to 40. |

### CA202 — Users register security info

Current: `CA202-CSB-L1-Users-IdentityProtection-RegisterSecurityInfo-AnyPlatform-StrengthMFA-v1.0`

| Version | Changes |
|---------|---------|
| `v1.0` | Added. MFA when members register security info. Guests, break glass, and service accounts excluded. |

### CA220 — Users unmanaged sign-in frequency

Current: `CA220-CSB-L3-Users-SessionProtection-AnyApp-AnyPlatform-Unmanaged-SigninFrequency-v1.3`  
Original: `CA020-CSB-L3-Global-SessionProtection-AnyApp-AnyPlatform-Unmanaged-SigninFrequency-v1.0`

| Version | Changes |
|---------|---------|
| Original `CA020` `v1.0` | Global 1-hour sign-in frequency on unmanaged devices. Break glass and a per-policy exclude group. |
| `CA220` `v1.2` | Persona changed from Global to Users. Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - Session Protection`. |
| `CA220` `v1.3` | Sign-in frequency changed from 1 hour to 10 hours. Guests excluded. |

### CA221 — Users unmanaged persistent browser

Current: `CA221-CSB-L3-Users-SessionProtection-AnyApp-AnyPlatform-Unmanaged-PersistentBrowser-v1.2`  
Original: `CA021-CSB-L3-Global-SessionProtection-AnyApp-AnyPlatform-Unmanaged-PersistentBrowser-v1.0`

| Version | Changes |
|---------|---------|
| Original `CA021` `v1.0` | Global never-persistent browser on unmanaged devices. Break glass and a per-policy exclude group. |
| `CA221` `v1.1` | Persona changed from Global to Users. Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - Session Protection`. |
| `CA221` `v1.2` | Guests excluded. |

### CA250 — Users Windows compliant device

Current: `CA250-CSB-L3-Users-DeviceProtection-AnyApp-Windows-RequireCompliantDevice-v1.2`  
Original: `CA250-CSB-L3-Users-DeviceProtection-AnyApp-Windows-RequireCompliantDevice-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Compliant Windows device. 24 admin roles excluded. Break glass and a per-policy exclude group. |
| `v1.1` | Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - Device Compliance`. |
| `v1.2` | Admin exclude list expanded from 24 to 40. |

### CA251 — Users macOS compliant device

Current: `CA251-CSB-L3-Users-DeviceProtection-AnyApp-MacOS-RequireCompliantDevice-v1.1`  
Original: `CA251-CSB-L3-Users-DeviceProtection-AnyApp-MacOS-RequireCompliantDevice-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Compliant macOS device. 24 admin roles excluded. Break glass and a per-policy exclude group. |
| `v1.1` | Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - Device Compliance`. Admin exclude list expanded from 24 to 40. |

### CA252 — Users Android compliant device

Current: `CA252-CSB-L3-Users-DeviceProtection-AnyApp-Android-RequireCompliantDevice-v1.2`  
Original: `CA252-CSB-L3-Users-DeviceProtection-AnyApp-Android-RequireCompliantDevice-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Compliant Android device. Filter: `device.deviceOwnership -eq "Company" -and device.isCompliant -eq True`. 24 admin roles excluded. |
| `v1.1` | Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - Device Compliance`. |
| `v1.2` | Filter changed to `device.deviceOwnership -eq "Company"`. Admin exclude list expanded from 24 to 40. |

### CA253 — Users iOS compliant device

Current: `CA253-CSB-L3-Users-DeviceProtection-AnyApp-iOS-RequireCompliantDevice-v1.2`  
Original: `CA253-CSB-L3-Users-DeviceProtection-AnyApp-iOS-RequireCompliantDevice-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Compliant iOS device. Filter: `device.deviceOwnership -eq "Company" -and device.isCompliant -eq True`. 24 admin roles excluded. |
| `v1.1` | Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - Device Compliance`. |
| `v1.2` | Filter changed to `device.deviceOwnership -eq "Company"`. Admin exclude list expanded from 24 to 40. |

### CA254 — Users Linux compliant device

Current: `CA254-CSB-L3-Users-DeviceProtection-AnyApp-Linux-RequireCompliantDevice-v1.1`

| Version | Changes |
|---------|---------|
| `v1.0` | Added. Compliant Linux device. Guests, 24 admin roles, break glass, and service accounts excluded. |
| `v1.1` | Admin exclude list expanded from 24 to 40. |

### CA260 — Users Android app protection

Current: `CA260-CSB-L3-Users-DataProtection-AnyApp-Android-Unmanaged-AppProtection-v1.2`  
Original: `CA260-CSB-L3-Users-DataProtection-AnyApp-Android-Unmanaged-AppProtection-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | App protection for unmanaged Android. 24 admin roles excluded. Break glass and a per-policy exclude group. |
| `v1.1` | Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - App Protection`. |
| `v1.2` | Admin exclude list expanded from 24 to 40. |

### CA261 — Users Office 365 app-enforced restrictions

Current: `CA261-CSB-L3-Users-DataProtection-Office365-AnyPlatform-Browser-Unmanaged-AppEnforcedRestrictions-v1.2`  
Original: `CA060-CSB-L3-Global-DataProtection-Office365-AnyPlatform-Browser-Unmanaged-AppEnforcedRestrictions-v1.0`

| Version | Changes |
|---------|---------|
| Original `CA060` `v1.0` | Global Office 365 browser app-enforced restrictions. Break glass and a per-policy exclude group. |
| `CA260` `v1.0` | Persona changed from Global to Users. Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - App Protection`. |
| `CA261` `v1.1` | Number changed from `CA260` to `CA261`. Guests excluded. 24 admin roles excluded. |
| `CA261` `v1.2` | Admin exclude list expanded from 24 to 40. |

### CA262 — Users iOS app protection

Current: `CA262-CSB-L3-Users-DataProtection-AnyApp-iOS-Unmanaged-AppProtection-v1.3`  
Original: `CA261-CSB-L3-Users-DataProtection-AnyApp-iOS-Unmanaged-AppProtection-v1.0`

| Version | Changes |
|---------|---------|
| Original `CA261` `v1.0` | App protection for unmanaged iOS. 24 admin roles excluded. Break glass and a per-policy exclude group. |
| `CA261` `v1.1` | Service accounts excluded. Exclude group changed to `CSB - CA - Exclusion - App Protection`. |
| `CA262` `v1.2` | Number changed from `CA261` to `CA262`. |
| `CA262` `v1.3` | Admin exclude list expanded from 24 to 40. |

### CA300 — Guest MFA

Current: `CA300-CSB-L1-Guests-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA-v1.1`  
Original: `CA300-CSB-L1-Guests-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Built-in MFA grant for guests. Break glass and a per-policy exclude group. |
| `v1.1` | Grant changed to the built-in Multifactor authentication strength. Exclude groups are now only the break-glass group. |

### CA320 — Guest sign-in frequency

Current: `CA320-CSB-L2-Guests-SessionProtection-AnyApp-AnyPlatform-SigninFrequency-v1.1`  
Original: `CA320-CSB-L2-Guests-SessionProtection-AnyApp-AnyPlatform-SigninFrequency-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | 12-hour guest sign-in frequency. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. |

### CA321 — Guest persistent browser

Current: `CA321-CSB-L2-Guests-SessionProtection-AnyApp-AnyPlatform-PersistentBrowser-v1.1`  
Original: `CA321-CSB-L2-Guests-SessionProtection-AnyApp-AnyPlatform-PersistentBrowser-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Never-persistent browser for guests. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. |

### CA330 — Guest app block

Current: `CA330-CSB-L5-Guests-AttackSurfaceReduction-AnyApp-AnyPlatform-NoneGuestApps-BLOCK-v1.2`  
Original: `CA330-CSB-L5-Guests-AttackSurfaceReduction-AnyApp-AnyPlatform-NoneGuestApps-BLOCK-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block guests from apps except Office 365 and My Apps. Guest types omitted `serviceProvider`. Break glass and a per-policy exclude group. |
| `v1.2` | Guest types include `serviceProvider`. Exclude groups are now only the break-glass group. Allowed apps also include Microsoft Invitation Acceptance Portal, My Sign-ins, and Microsoft Intune Enrollment. |

### CA331 — Guest admin portals block

Current: `CA331-CSB-L5-Guests-AttackSurfaceReduction-AdminPortals-AnyPlatform-BLOCK-v1.1`  
Original: `CA331-CSB-L5-Guests-AttackSurfaceReduction-AdminPortals-AnyPlatform-BLOCK-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block guests from Microsoft admin portals. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. |

### CA400 — Break glass authentication strength

Current: `CA400-CSB-L1-BreakGlass-IdentityProtection-AnyApp-AnyPlatform-StrengthBreakGlass-v1.0`  
Original: `CA400-CSB-L1-BreakGlass-IdentityProtection-AnyApp-AnyPlatform-StrengthBreakGlass-v1.0`

| Version | Changes |
|---------|---------|
| `v1.0` | BreakGlass authentication strength. Include group renamed to `CSB - CA - Persona - BreakGlassAccounts`. |

### CA420 — Break glass sign-in frequency

Current: `CA420-CSB-L1-BreakGlass-SessionProtection-AnyApp-AnyPlatform-SigninFrequency-v1.0`  
Original: `CA420-CSB-L1-BreakGlass-SessionProtection-AnyApp-AnyPlatform-SigninFrequency-v1.0`

| Version | Changes |
|---------|---------|
| `v1.0` | 4-hour sign-in frequency. Include group renamed to `CSB - CA - Persona - BreakGlassAccounts`. |

### CA421 — Break glass persistent browser

Current: `CA421-CSB-L1-BreakGlass-SessionProtection-AnyApp-AnyPlatform-PersistentBrowser-v1.1`  
Original: `CA421-CSB-L1-BreakGlass-SessionProtection-AnyApp-AnyPlatform-PersistentBrowser-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Never-persistent browser. Client apps `all`. |
| `v1.1` | Client apps changed to `browser`. Include group renamed to `CSB - CA - Persona - BreakGlassAccounts`. |

### CA500 — Service account MFA

Current: `CA500-CSB-L2-ServiceAccounts-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA-v1.1`  
Original: `CA500-CSB-L2-ServiceAccounts-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | MFA for the service-accounts group. Break glass and a per-policy exclude group. |
| `v1.1` | Include group renamed to `CSB - CA - Persona - ServiceAccounts`. Exclude groups are now only the break-glass group. |

### CA520 — Service account CAE

Current: `CA520-CSB-L2-ServiceAccounts-SessionProtection-AnyApp-AnyPlatform-ContinuousAccessEvaluation-v1.1`  
Original: `CA520-CSB-L2-ServiceAccounts-SessionProtection-AnyApp-AnyPlatform-ContinuousAccessEvaluation-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Strict-location Continuous Access Evaluation for service accounts. Break glass and a per-policy exclude group. |
| `v1.1` | Include group renamed to `CSB - CA - Persona - ServiceAccounts`. Exclude groups are now only the break-glass group. |

### CA530 — Service account untrusted locations

Current: `CA530-CSB-L2-ServiceAccounts-AttackSurfaceReduction-AnyApp-AnyPlatform-UntrustedLocations-BLOCK-v1.1`  
Original: `CA530-CSB-L2-ServiceAccounts-AttackSurfaceReduction-AnyApp-AnyPlatform-UntrustedLocations-BLOCK-v1.0`

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block service accounts outside allowed countries and networks. Exclude group was the per-policy exclude group. |
| `v1.1` | Include group renamed to `CSB - CA - Persona - ServiceAccounts`. Break glass excluded. |
