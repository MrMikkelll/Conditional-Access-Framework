# Exclusions

Exclusions let you make a **narrow** exception without turning off Conditional Access.

```mermaid
flowchart TB
  Need["Need an exception?"]
  Narrow["Category exclude group"]
  BTG["Break glass persona group"]
  Policy["Matching policies skip the user"]
  AlmostAll["Almost all policies skip the account"]

  Need -->|"day-to-day exception"| Narrow --> Policy
  Need -->|"true emergency access"| BTG --> AlmostAll
```

## Layers

| Layer | Group | Use when |
|-------|-------|----------|
| **Break glass** | `CSB - CA - Persona - BreakGlassAccounts` | Emergency accounts only |
| **Service accounts** | `CSB - CA - Persona - ServiceAccounts` | Put an account **into** the service-account persona, and exclude it from user-scoped controls that those accounts cannot meet |
| **Category exclude** | `CSB - CA - Exclusion - …` | Exempt someone from one **family** of controls |

Groups live under [`Config/Groups/`](https://github.com/MrMikkelll/Conditional-Access-Framework/tree/main/Config/Groups).

## Break glass

> [!IMPORTANT]
> Populate break-glass accounts **before** you enforce policies. Do not use this group for everyday exceptions.

Break-glass accounts are excluded from most user-scoped policies so emergency access still works. Persona **400** also applies dedicated controls to those accounts (BreakGlass auth strength, 4-hour sessions, never-persistent browser). See [Personas](Personas.md).

## Category exclude groups

Prefer the **smallest** exception. Membership in a category group skips every policy that references that group.

| Group | Used by |
|-------|---------|
| `CSB - CA - Exclusion - Multifactor Authentication` | CA001, CA200 L1 MFA |
| `CSB - CA - Exclusion - Phishing Resistant Authentication` | CA100, CA200 L2 |
| `CSB - CA - Exclusion - Legacy Authentication` | CA030 |
| `CSB - CA - Exclusion - Authentication Flows` | CA031, CA032 |
| `CSB - CA - Exclusion - Session Protection` | CA120, CA121, CA220, CA221 |
| `CSB - CA - Exclusion - Device Compliance` | CA250, CA251, CA252, CA253 |
| `CSB - CA - Exclusion - App Protection` | CA260 Android, CA260 Office 365, CA261 |

The MFA exclusion group display name currently starts with a leading space in the exported JSON (` CSB - CA - Exclusion - Multifactor Authentication`). Keep that exact name until the group is renamed, because import remapping matches display names.

Document why the exclusion exists and when it should end. Review membership regularly.

## Policies with no category exclude group

These policies exclude only break glass (or have no exclude list):

- CA004, CA033, CA034, CA050
- CA101, CA122
- CA300, CA320, CA321, CA330, CA331
- CA400, CA420, CA421 (include the break-glass group)
- CA500, CA520, CA530 (include service accounts; exclude break glass)

CA001 also excludes guests and external users so guest registration is covered by CA300.

## Import note

[`Config/MigrationTable.json`](https://github.com/MrMikkelll/Conditional-Access-Framework/blob/main/Config/MigrationTable.json) maps display names → IDs so imports remap groups correctly across tenants.

Next: [Deploy](Deploy.md) · [Named locations](Named-Locations.md)
