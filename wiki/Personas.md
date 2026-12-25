# Personas

Personas answer **who** a policy protects. Number bands make policies easy to scan in Entra and in Git.

```mermaid
flowchart TB
  subgraph floor [Floor for everyone]
    G["000 Global — tenant-wide floor"]
  end

  subgraph layers [Stricter layers on top]
    A["100 Admins"]
    U["200 Users"]
    Gu["300 Guests"]
    S["500 Service accounts"]
    Ag["600 Agents"]
  end

  subgraph emergency [Emergency path]
    B["400 Break glass"]
  end

  G --> A
  G --> U
  G --> Gu
  G --> S
  G --> Ag
  B -.->|excluded from most policies| G
```

## At a glance

| Band | Persona | Plain-language role |
|------|---------|---------------------|
| **000** | Global | Tenant-wide floor: register security info, legacy auth, device join, attack-surface blocks |
| **100** | Admins | Privileged Entra roles — phishing-resistant MFA and tighter sessions |
| **200** | Users | Member user type — MFA, then devices, unmanaged sessions, and app protection |
| **300** | Guests | Guest user type — MFA, session limits, and (Level 5) app / admin-portal blocks |
| **400** | Break glass | Emergency access only — separate, tightly controlled |
| **500** | Service accounts | Designated automation accounts in a dedicated group |
| **600** | Agents | Reserved band — agent policies are not in this baseline yet |

## 000 Global

These policies apply across personas in the tenant. Break-glass accounts are the only general exception and should be excluded where needed to preserve emergency access.

As a general rule, accounts should not be excluded from Global policies unless there is a specific and documented reason.

This band covers:

- MFA when registering security info (guests excluded — they use CA300)
- Block legacy authentication
- MFA when registering or joining a device
- MFA for Microsoft admin portals
- Block authentication transfer and device code flow
- Block unknown platforms
- Block high-threat countries (Level 4)

Everyday-user MFA, device compliance, unmanaged-session controls, and app protection live under **200 Users**, not Global.

## 100 Admins

This persona targets accounts assigned **privileged Microsoft Entra ID roles**. It includes both internal administrators and external service providers, such as consultants or partners, if their accounts hold the relevant privileged roles in the tenant.

Admins are high-value targets, so this persona raises the bar: phishing-resistant MFA, phishing-resistant MFA or TAP when registering security info, shorter sessions, and (Level 4) disabled authentication resilience defaults.

## 200 Users

This persona targets all user accounts with the **Member** user type in the tenant. That includes Member accounts for internal users and for external identities. Guest-origin accounts configured with the Member user type are also included.

Level 1 starts with MFA for all users (break glass and service accounts excluded). Level 2 adds phishing-resistant MFA for members who are not in privileged admin roles. Level 3 adds unmanaged-session controls, compliant devices, and app protection.

Two policies share the `CA200` number: Level 1 MFA and Level 2 phishing-resistant MFA. Filter by `L1` / `L2` in the display name.

## 300 Guests

This persona targets all accounts with the **Guest** user type, regardless of origin or affiliation. That includes external collaborators, partners, suppliers, and other invited users.

Guests should not get the same access surface as employees. This persona requires MFA, hardens sessions, and (Level 5) limits apps and admin portals.

## 400 Break glass

This persona is reserved for dedicated **emergency access accounts**. Filename token: `BreakGlass`.

These accounts are excluded from general Conditional Access policies and are only targeted by policies designed for the BreakGlass persona. That keeps emergency access available if standard authentication or security controls become unavailable.

Break-glass controls: custom `BreakGlass` authentication strength (FIDO2), 4-hour sign-in frequency, and never-persistent browser.

> [!IMPORTANT]
> Add break-glass accounts to `CSB - CA - Persona - BreakGlassAccounts` **before** you enforce other policies. See [Exclusions](Exclusions.md).

## 500 Service accounts

This persona targets specifically designated user accounts used for service-related purposes. These accounts may have unique operational requirements, such as an inability to perform interactive MFA. Govern them with dedicated policies, and exclude them from general policies only where a documented technical or operational requirement justifies the exception.

These identities are **included** via `CSB - CA - Persona - ServiceAccounts` (not “all users”). Controls focus on MFA, trusted locations, and continuous access evaluation.

Prefer managed / workload identities when you can; use this persona for accounts that still need Conditional Access coverage.

## 600 Agents

The Agents band is reserved for Microsoft Entra agent identities and agent users. This baseline does **not** ship CA600–CA604 policies yet. Catalog work for Agents is still open — see [TODO](TODO.md).

Next: [Levels](Levels.md) · [Policies](Policies.md) · [Exclusions](Exclusions.md)
