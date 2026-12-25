# Changelog

This baseline is a continuation of [Cloudshield-io/Conditional-Access-Framework](https://github.com/Cloudshield-io/Conditional-Access-Framework). The entries below record name changes, targeting updates, grant and session changes, group model changes, and documentation updates in this repository.

Policy JSON under [`Config/ConditionalAccess/`](Config/ConditionalAccess/) is the source of truth.

## Groups

Per-policy exclude groups were replaced with category exclude groups. Persona groups were renamed. Category exclude groups are role-assignable so membership changes require a privileged role.

### Persona groups

| Original name | Current name |
|---------------|--------------|
| `SGU - CSB - CA400-BreakGlassAccounts` | `CSB - CA - Persona - BreakGlassAccounts` |
| `SGU - CSB - CA500-ServiceAccounts` | `CSB - CA - Persona - ServiceAccounts` |

### Category exclude groups

| Current name | Used by |
|--------------|---------|
| `CSB - CA - Exclusion - Multifactor Authentication` | CA000, CA200, CA202 |
| `CSB - CA - Exclusion - Phishing Resistant Authentication` | CA100, CA201 |
| `CSB - CA - Exclusion - Legacy Authentication` | CA030 |
| `CSB - CA - Exclusion - Authentication Flows` | CA031, CA032 |
| `CSB - CA - Exclusion - Session Protection` | CA120, CA121, CA220, CA221 |
| `CSB - CA - Exclusion - Device Compliance` | CA250, CA251, CA252, CA253, CA254 |
| `CSB - CA - Exclusion - App Protection` | CA260, CA261, CA262 |

Original per-policy groups used the pattern `SGU - CSB - CA###-… - Exclude`.

## Named locations

| Original name | Current name | Used by |
|---------------|--------------|---------|
| `HIGH RISK COUNTRIES` | `HIGH THREAT COUNTRIES` | CA034 |
| `ALLOWED COUNTRIES - SERVICE ACCOUNTS` | `ALLOWED COUNTRIES - SERVICE ACCOUNTS` | CA530 |
| `ALLOWED NETWORKS - SERVICE ACCOUNTS` | `ALLOWED NETWORKS - SERVICE ACCOUNTS` | CA530 |

Country and IP values remain placeholders and must be set per tenant before those policies are enforced.

## Authentication strengths

Custom strengths are unchanged in purpose:

- `BreakGlass` — FIDO2
- `Phishing-resistant MFA or TAP` — Windows Hello for Business, FIDO2, certificate MFA, and Temporary Access Pass

MFA grants that used the built-in MFA control now use the built-in **Multifactor authentication** authentication strength where the policy requires MFA.

## Policy number and name changes

Every current policy has a unique `CA{NNN}`. Numbering is compact inside each persona band.

| Original | Current | Change |
|----------|---------|--------|
| `CA000` Global MFA, Level 1 | `CA200` Users MFA, Level 1 | Persona moved from Global to Users. Guests and service accounts are excluded. |
| `CA001` Global register security info, Level 1 | `CA000` Global register security info, Level 3 | Number and level updated. Guests are included. |
| — | `CA202` Users register security info, Level 1 | Added so members can be covered before the Global policy is enforced. |
| `CA004` Global admin portals MFA | `CA001` Global admin portals MFA | Number updated. |
| `CA200` Users phishing-resistant MFA | `CA201` Users phishing-resistant MFA | Number updated. |
| `CA020` Global unmanaged sign-in frequency | `CA220` Users unmanaged sign-in frequency | Persona moved from Global to Users. |
| `CA021` Global unmanaged persistent browser | `CA221` Users unmanaged persistent browser | Persona moved from Global to Users. |
| `CA060` Global Office 365 app-enforced restrictions | `CA261` Users Office 365 app-enforced restrictions | Persona moved from Global to Users. Number updated. |
| `CA261` Users iOS app protection | `CA262` Users iOS app protection | Number updated. |
| `CA034` `HighRiskCountries` | `CA034` `HighThreatCountries` | Control token matches the named location. |
| — | `CA254` Users Linux compliant device, Level 3 | Added. |

## Policy updates

### Global

- **CA000** — Register security info stays MFA. Level is now **L3**. Guests are included so the Global policy can cover everyone after the Users policy is in place.
- **CA001** — Admin portals MFA. Guests stay in scope.
- **CA030**, **CA031**, **CA032** — Version suffix updated. Category exclude groups replace the original per-policy exclude groups.
- **CA033** — Unknown platforms block. Break glass remains excluded.
- **CA034** — High-threat country block. Named location is `HIGH THREAT COUNTRIES`. Version is `v1.2`.
- **CA050** — Device register or join still requires MFA authentication strength.

### Admins

Admin include and exclude lists now contain **40** roles. The original 24 roles are kept. These 16 roles were added:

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

- **CA100**, **CA101**, **CA121**, **CA122** — Role lists updated. Version suffixes updated.
- **CA120** — Sign-in frequency changed from **9 hours** to **10 hours**. Version is `v1.3`.

### Users

- **CA200** — Level 1 MFA for members. Guests and service accounts are excluded. Version is `v1.4`.
- **CA201** — Level 2 phishing-resistant MFA. Admin exclude list matches the 40-role admin persona. Guests stay excluded. Version is `v1.3`.
- **CA202** — Level 1 MFA when members register security info. Guests, break glass, and service accounts are excluded.
- **CA220** — Unmanaged-device sign-in frequency changed from **1 hour** to **10 hours**. Guests and service accounts are excluded. Version is `v1.3`.
- **CA221** — Unmanaged-device never-persistent browser. Guests and service accounts are excluded. Version is `v1.2`.
- **CA250**, **CA251** — Compliant Windows and macOS. Admin exclude list updated to 40 roles. Service accounts excluded.
- **CA252**, **CA253** — Compliant Android and iOS. Device filter is now `device.deviceOwnership -eq "Company"` so a company-owned phone that is not compliant still matches the policy. Admin exclude list updated to 40 roles.
- **CA254** — Compliant Linux device, Level 3, same exclusion pattern as CA250 and CA251.
- **CA260**, **CA262** — Android and iOS app protection. Admin exclude list updated to 40 roles. Service accounts excluded.
- **CA261** — Office 365 app-enforced restrictions. Persona is Users. Guests, the 40 admin roles, and service accounts are excluded.

Guests are excluded from every Users-persona policy.

### Guests

- **CA300** — Guest MFA now uses the built-in Multifactor authentication strength. Version is `v1.1`.
- **CA320**, **CA321** — Guest session controls unchanged in duration and browser mode.
- **CA330** — Guest types now include `serviceProvider`. Allowed apps now include Office 365, My Apps, Microsoft Invitation Acceptance Portal, My Sign-ins, and Microsoft Intune Enrollment. Version is `v1.2`.
- **CA331** — Guest admin-portal block unchanged.

### Break glass

- **CA400**, **CA420** — Unchanged controls.
- **CA421** — Client apps set to **browser**. Version is `v1.1`.

### Service accounts

- **CA500**, **CA520**, **CA530** — Same controls. Persona group name updated. CA530 still uses the placeholder country and network allow-lists.

## Documentation

- README points at this repository, the new group names, custom authentication strengths, and CA261 SharePoint / OneDrive setup.
- Wiki pages were rewritten for this baseline: personas, levels, policy catalog, deploy, exclusions, named locations, naming, and TODO.
- Naming rules require a unique `CA{NNN}` and a version bump when a policy or a referenced named location changes.
- [`MigrationTable.json`](Config/MigrationTable.json) maps the current group, named location, and authentication strength display names.

## Deploy notes

1. Import custom authentication strengths before policies that reference them.
2. Add break-glass accounts to `CSB - CA - Persona - BreakGlassAccounts` before enforcement.
3. Replace named-location placeholders before CA034 or CA530.
4. Enable CA202 at Level 1 if members should register security info with MFA before CA000 is enforced at Level 3.
5. Complete SharePoint / OneDrive unmanaged-device settings before enforcing CA261.
