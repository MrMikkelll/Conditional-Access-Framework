# Changelog

## 000 Global

### CA000-DMG-L3-Global-IdentityProtection-RegisterSecurityInfo-AnyPlatform-StrengthMFA

| Version | Changes |
|---------|---------|
| Original `CA001` `v1.0` | MFA when registering security info. Guests excluded. Break glass and a per-policy exclude group. |
| `CA001` `v1.1` | Exclude group changed to `DMG - CA - Exclusion - Multifactor Authentication`. |
| `CA000` `v1.2` | Number changed from `CA001` to `CA000`. Guests included. |
| `CA000` `v1.3` | Level changed from `L1` to `L3`. |
| `CA000` `v1.4` | Renamed policy and group prefix to `DMG`. |

### CA001-DMG-L2-Global-IdentityProtection-AdminPortals-AnyPlatform-StrengthMFA

| Version | Changes |
|---------|---------|
| Original `CA004` `v1.0` | MFA for Microsoft admin portals. Break glass and a per-policy exclude group. |
| `CA001` `v1.1` | Number changed from `CA004` to `CA001`. Exclude groups are now only the break-glass group. |
| `CA001` `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA030-DMG-L1-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-LegacyAuthentication-BLOCK

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block legacy authentication. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `DMG - CA - Exclusion - Legacy Authentication`. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA031-DMG-L2-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-AuthenticationTransfer-BLOCK

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block authentication transfer. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `DMG - CA - Exclusion - Authentication Flows`. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA032-DMG-L2-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-DeviceCodeFlow-BLOCK

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block device code flow. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `DMG - CA - Exclusion - Authentication Flows`. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA033-DMG-L2-Global-AttackSurfaceReduction-AnyApp-UnknownPlatforms-BLOCK

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block unknown platforms. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA034-DMG-L4-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-HighThreatCountries-BLOCK

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block `HIGH RISK COUNTRIES`. Break glass, a per-policy exclude group, and a service-account location exclude group. |
| `v1.1` | Name token changed to `HighThreatCountries`. Exclude groups are now only the break-glass group. |
| `v1.2` | Named location renamed from `HIGH RISK COUNTRIES` to `HIGH THREAT COUNTRIES`. |
| `v1.3` | Renamed policy and group prefix to `DMG`. |

### CA050-DMG-L1-Global-DeviceProtection-RegisterOrJoin-AnyPlatform-StrengthMFA

| Version | Changes |
|---------|---------|
| Original `v1.0` | MFA when registering or joining a device. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

## 100 Admins

### CA100-DMG-L2-Admins-IdentityProtection-AnyApp-AnyPlatform-StrengthPhishingResistantMFA

| Version | Changes |
|---------|---------|
| Original `v1.0` | Phishing-resistant MFA for 24 admin roles. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `DMG - CA - Exclusion - Phishing Resistant Authentication`. Admin role list expanded from 24 to 40. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA101-DMG-L2-Admins-IdentityProtection-RegisterSecurityInfo-AnyPlatform-StrengthPhishingResistantMFAorTAP

| Version | Changes |
|---------|---------|
| Original `v1.0` | Phishing-resistant MFA or TAP when admins register security info. 24 roles. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. Admin role list expanded from 24 to 40. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA120-DMG-L2-Admins-SessionProtection-AnyApp-AnyPlatform-SigninFrequency

| Version | Changes |
|---------|---------|
| Original `v1.0` | 9-hour sign-in frequency for 24 admin roles. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `DMG - CA - Exclusion - Session Protection`. |
| `v1.2` | Admin role list expanded from 24 to 40. |
| `v1.3` | Sign-in frequency changed from 9 hours to 10 hours. |
| `v1.4` | Renamed policy and group prefix to `DMG`. |

### CA121-DMG-L2-Admins-SessionProtection-AnyApp-AnyPlatform-PersistentBrowser

| Version | Changes |
|---------|---------|
| Original `v1.0` | Never-persistent browser for 24 admin roles. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude group changed to `DMG - CA - Exclusion - Session Protection`. |
| `v1.2` | Admin role list expanded from 24 to 40. |
| `v1.3` | Renamed policy and group prefix to `DMG`. |

### CA122-DMG-L4-Admins-SessionProtection-AnyApp-AnyPlatform-DisableResilience

| Version | Changes |
|---------|---------|
| Original `v1.0` | Disable authentication resilience defaults for 24 admin roles. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. Admin role list expanded from 24 to 40. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

## 200 Users

### CA200-DMG-L1-Users-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA

| Version | Changes |
|---------|---------|
| Original `CA000` `v1.0` | Global MFA for all users. Break glass and a per-policy exclude group. |
| `CA200` `v1.3` | Persona changed from Global to Users. Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - Multifactor Authentication`. |
| `CA200` `v1.4` | Guests excluded. |
| `CA200` `v1.5` | Renamed policy and group prefix to `DMG`. |

### CA201-DMG-L2-Users-IdentityProtection-AnyApp-AnyPlatform-StrengthPhishingResistantMFA

| Version | Changes |
|---------|---------|
| Original `CA200` `v1.0` | Phishing-resistant MFA for members. 24 admin roles excluded. Break glass and a per-policy exclude group. |
| `CA200` `v1.1` | Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - Phishing Resistant Authentication`. |
| `CA201` `v1.2` | Number changed from `CA200` to `CA201`. |
| `CA201` `v1.3` | Admin exclude list expanded from 24 to 40. |
| `CA201` `v1.4` | Renamed policy and group prefix to `DMG`. |

### CA202-DMG-L1-Users-IdentityProtection-RegisterSecurityInfo-AnyPlatform-StrengthMFA

| Version | Changes |
|---------|---------|
| `v1.0` | Added. MFA when members register security info. Guests, break glass, and service accounts excluded. |
| `v1.1` | Renamed policy and group prefix to `DMG`. |

### CA220-DMG-L3-Users-SessionProtection-AnyApp-AnyPlatform-Unmanaged-SigninFrequency

| Version | Changes |
|---------|---------|
| Original `CA020` `v1.0` | Global 1-hour sign-in frequency on unmanaged devices. Break glass and a per-policy exclude group. |
| `CA220` `v1.2` | Persona changed from Global to Users. Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - Session Protection`. |
| `CA220` `v1.3` | Sign-in frequency changed from 1 hour to 10 hours. Guests excluded. |
| `CA220` `v1.4` | Renamed policy and group prefix to `DMG`. |

### CA221-DMG-L3-Users-SessionProtection-AnyApp-AnyPlatform-Unmanaged-PersistentBrowser

| Version | Changes |
|---------|---------|
| Original `CA021` `v1.0` | Global never-persistent browser on unmanaged devices. Break glass and a per-policy exclude group. |
| `CA221` `v1.1` | Persona changed from Global to Users. Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - Session Protection`. |
| `CA221` `v1.2` | Guests excluded. |
| `CA221` `v1.3` | Renamed policy and group prefix to `DMG`. |

### CA250-DMG-L3-Users-DeviceProtection-AnyApp-Windows-RequireCompliantDevice

| Version | Changes |
|---------|---------|
| Original `v1.0` | Compliant Windows device. 24 admin roles excluded. Break glass and a per-policy exclude group. |
| `v1.1` | Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - Device Compliance`. |
| `v1.2` | Admin exclude list expanded from 24 to 40. |
| `v1.3` | Renamed policy and group prefix to `DMG`. |

### CA251-DMG-L3-Users-DeviceProtection-AnyApp-MacOS-RequireCompliantDevice

| Version | Changes |
|---------|---------|
| Original `v1.0` | Compliant macOS device. 24 admin roles excluded. Break glass and a per-policy exclude group. |
| `v1.1` | Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - Device Compliance`. Admin exclude list expanded from 24 to 40. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA252-DMG-L3-Users-DeviceProtection-AnyApp-Android-RequireCompliantDevice

| Version | Changes |
|---------|---------|
| Original `v1.0` | Compliant Android device. Filter: `device.deviceOwnership -eq "Company" -and device.isCompliant -eq True`. 24 admin roles excluded. |
| `v1.1` | Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - Device Compliance`. |
| `v1.2` | Filter changed to `device.deviceOwnership -eq "Company"`. Admin exclude list expanded from 24 to 40. |
| `v1.3` | Renamed policy and group prefix to `DMG`. |

### CA253-DMG-L3-Users-DeviceProtection-AnyApp-iOS-RequireCompliantDevice

| Version | Changes |
|---------|---------|
| Original `v1.0` | Compliant iOS device. Filter: `device.deviceOwnership -eq "Company" -and device.isCompliant -eq True`. 24 admin roles excluded. |
| `v1.1` | Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - Device Compliance`. |
| `v1.2` | Filter changed to `device.deviceOwnership -eq "Company"`. Admin exclude list expanded from 24 to 40. |
| `v1.3` | Renamed policy and group prefix to `DMG`. |

### CA254-DMG-L3-Users-DeviceProtection-AnyApp-Linux-RequireCompliantDevice

| Version | Changes |
|---------|---------|
| `v1.0` | Added. Compliant Linux device. Guests, 24 admin roles, break glass, and service accounts excluded. |
| `v1.1` | Admin exclude list expanded from 24 to 40. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA260-DMG-L3-Users-DataProtection-AnyApp-Android-Unmanaged-AppProtection

| Version | Changes |
|---------|---------|
| Original `v1.0` | App protection for unmanaged Android. 24 admin roles excluded. Break glass and a per-policy exclude group. |
| `v1.1` | Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - App Protection`. |
| `v1.2` | Admin exclude list expanded from 24 to 40. |
| `v1.3` | Renamed policy and group prefix to `DMG`. |

### CA261-DMG-L3-Users-DataProtection-Office365-AnyPlatform-Browser-Unmanaged-AppEnforcedRestrictions

| Version | Changes |
|---------|---------|
| Original `CA060` `v1.0` | Global Office 365 browser app-enforced restrictions. Break glass and a per-policy exclude group. |
| `CA260` `v1.0` | Persona changed from Global to Users. Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - App Protection`. |
| `CA261` `v1.1` | Number changed from `CA260` to `CA261`. Guests excluded. 24 admin roles excluded. |
| `CA261` `v1.2` | Admin exclude list expanded from 24 to 40. |
| `CA261` `v1.3` | Renamed policy and group prefix to `DMG`. |

### CA262-DMG-L3-Users-DataProtection-AnyApp-iOS-Unmanaged-AppProtection

| Version | Changes |
|---------|---------|
| Original `CA261` `v1.0` | App protection for unmanaged iOS. 24 admin roles excluded. Break glass and a per-policy exclude group. |
| `CA261` `v1.1` | Service accounts excluded. Exclude group changed to `DMG - CA - Exclusion - App Protection`. |
| `CA262` `v1.2` | Number changed from `CA261` to `CA262`. |
| `CA262` `v1.3` | Admin exclude list expanded from 24 to 40. |
| `CA262` `v1.4` | Renamed policy and group prefix to `DMG`. |

## 300 Guests

### CA300-DMG-L1-Guests-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA

| Version | Changes |
|---------|---------|
| Original `v1.0` | Built-in MFA grant for guests. Break glass and a per-policy exclude group. |
| `v1.1` | Grant changed to the built-in Multifactor authentication strength. Exclude groups are now only the break-glass group. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA320-DMG-L2-Guests-SessionProtection-AnyApp-AnyPlatform-SigninFrequency

| Version | Changes |
|---------|---------|
| Original `v1.0` | 12-hour guest sign-in frequency. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |
| `v1.3` | Sign-in frequency changed from 12 hours to 10 hours. |

### CA321-DMG-L2-Guests-SessionProtection-AnyApp-AnyPlatform-PersistentBrowser

| Version | Changes |
|---------|---------|
| Original `v1.0` | Never-persistent browser for guests. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA330-DMG-L5-Guests-AttackSurfaceReduction-AnyApp-AnyPlatform-NoneGuestApps-BLOCK

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block guests from apps except Office 365 and My Apps. Guest types omitted `serviceProvider`. Break glass and a per-policy exclude group. |
| `v1.2` | Guest types include `serviceProvider`. Exclude groups are now only the break-glass group. Allowed apps also include Microsoft Invitation Acceptance Portal, My Sign-ins, and Microsoft Intune Enrollment. |
| `v1.3` | Allowed apps restored to Office 365 and My Apps. |
| `v1.4` | Renamed policy and group prefix to `DMG`. |

### CA331-DMG-L5-Guests-AttackSurfaceReduction-AdminPortals-AnyPlatform-BLOCK

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block guests from Microsoft admin portals. Break glass and a per-policy exclude group. |
| `v1.1` | Exclude groups are now only the break-glass group. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

## 400 Break glass

### CA400-DMG-L1-BreakGlass-IdentityProtection-AnyApp-AnyPlatform-StrengthBreakGlass

| Version | Changes |
|---------|---------|
| Original `v1.0` | BreakGlass authentication strength. Include group `SGU - DMG - CA400-BreakGlassAccounts`. |
| `v1.1` | Include group renamed to `DMG - CA - Persona - BreakGlassAccounts`. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA420-DMG-L1-BreakGlass-SessionProtection-AnyApp-AnyPlatform-SigninFrequency

| Version | Changes |
|---------|---------|
| Original `v1.0` | 4-hour sign-in frequency. Include group `SGU - DMG - CA400-BreakGlassAccounts`. |
| `v1.1` | Include group renamed to `DMG - CA - Persona - BreakGlassAccounts`. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA421-DMG-L1-BreakGlass-SessionProtection-AnyApp-AnyPlatform-PersistentBrowser

| Version | Changes |
|---------|---------|
| Original `v1.0` | Never-persistent browser. Client apps `all`. |
| `v1.1` | Client apps changed to `browser`. Include group renamed to `DMG - CA - Persona - BreakGlassAccounts`. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

## 500 Service accounts

### CA500-DMG-L2-ServiceAccounts-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA

| Version | Changes |
|---------|---------|
| Original `v1.0` | MFA for the service-accounts group. Break glass and a per-policy exclude group. |
| `v1.1` | Include group renamed to `DMG - CA - Persona - ServiceAccounts`. Exclude groups are now only the break-glass group. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA520-DMG-L2-ServiceAccounts-SessionProtection-AnyApp-AnyPlatform-ContinuousAccessEvaluation

| Version | Changes |
|---------|---------|
| Original `v1.0` | Strict-location Continuous Access Evaluation for service accounts. Break glass and a per-policy exclude group. |
| `v1.1` | Include group renamed to `DMG - CA - Persona - ServiceAccounts`. Exclude groups are now only the break-glass group. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |

### CA530-DMG-L2-ServiceAccounts-AttackSurfaceReduction-AnyApp-AnyPlatform-UntrustedLocations-BLOCK

| Version | Changes |
|---------|---------|
| Original `v1.0` | Block service accounts outside allowed countries and networks. Exclude group was the per-policy exclude group. |
| `v1.1` | Include group renamed to `DMG - CA - Persona - ServiceAccounts`. Break glass excluded. |
| `v1.2` | Renamed policy and group prefix to `DMG`. |
