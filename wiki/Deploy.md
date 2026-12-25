# Deploy this baseline

Bring the Cloud Shield Conditional Access baseline into a tenant, then turn it on safely — in this order.

```mermaid
flowchart LR
  Prep["Security Defaults + auth strengths"] --> Import["Import Off / Report-only"]
  Import --> Groups["Break glass + service accounts"]
  Groups --> Report["Report-only for 1+ month"]
  Report --> Analyze["Analyze in Entra ID"]
  Analyze --> Activate["Activate"]
```

Policies, groups, named locations, authentication strengths, and the migration map live under [`Config/`](https://github.com/MrMikkelll/Conditional-Access-Framework/tree/main/Config).

## Deployment steps

1. **Turn off Security Defaults**  
 They conflict with Conditional Access.

2. **Confirm authentication strengths**  
 Make sure the built-in **Multifactor authentication** and **Phishing-resistant MFA** strengths exist in the tenant.  
 Import the custom strengths from [`Config/AuthenticationStrengths/`](https://github.com/MrMikkelll/Conditional-Access-Framework/tree/main/Config/AuthenticationStrengths):
   - `BreakGlass` — FIDO2 only (used by CA400)
   - `Phishing-resistant MFA or TAP` — used by CA101 so admins can register passkeys with a Temporary Access Pass

3. **Import the baseline**  
 Import in **Off** or **Report-only** state — do not enforce on first import. Use either:

| Tool | Link | Notes |
|------|------|-------|
| **CA Importer** | [ca-importer.mikkeldamgaard.dk](https://ca-importer.mikkeldamgaard.dk) | Web app to import, export, and maintain this baseline across tenants. Uses [`MigrationTable.json`](https://github.com/MrMikkelll/Conditional-Access-Framework/blob/main/Config/MigrationTable.json) to remap IDs by display name. |
| **IntuneManagement** | [Micke-K/IntuneManagement](https://github.com/Micke-K/IntuneManagement) | PowerShell/GUI bulk import for CA policies, groups, and named locations. |

 After import, customize [named locations](Named-Locations.md) (country lists and service-account networks) to match the customer.

4. **Break-glass accounts**  
 Create emergency access accounts, or reuse existing ones, and add them to `CSB - CA - Persona - BreakGlassAccounts`. Register a FIDO2 key on those accounts before you enable CA400.

> [!IMPORTANT]
> Break-glass accounts must be in that group **before** you activate policies.

5. **Service accounts**  
 Add automation / service accounts to `CSB - CA - Persona - ServiceAccounts` if you use that persona. Exclude those same accounts from user-scoped policies only where the JSON already does so (MFA, phishing-resistant MFA, sessions, device compliance, app protection).

6. **Report-only period**  
 Set the Conditional Access policies you intend to use to **Report-only**. Keep them in report-only for **at least one month** before activating.  
 We recommend starting with **[Level 1](Levels.md)** and advancing from there (then Level 2, 3+, and Level 5 guest locks).

7. **Analyze impact in Entra ID**  
 Review Conditional Access impact in Microsoft Entra ID — sign-in logs, What If, and related insights. Fix exclusions or scope before you enforce. Prefer the matching [category exclude group](Exclusions.md); do not use Break glass for day-to-day exceptions.

8. **SharePoint for CA260 app-enforced restrictions**  
 Before you enforce `CA260-CSB-L3-Users-DataProtection-Office365-AnyPlatform-Browser-Unmanaged-AppEnforcedRestrictions`, complete the extra SharePoint / OneDrive unmanaged-device settings in the tenant. The Conditional Access policy alone is not enough.

9. **Activate**  
 Switch policies to **On** when the report-only impact looks acceptable. Activate in waves (by level), and watch sign-in logs after each wave.

## After changes in Git

When you change a policy in this repo:

1. Bump the `-v{major}.{minor}` suffix ([Naming](Naming.md)).  
2. Pull the update in the target environment.  
3. Re-import the updated policies with CA Importer or IntuneManagement (Off / Report-only first).

Next: [Levels](Levels.md) · [Exclusions](Exclusions.md) · [Policies](Policies.md)
