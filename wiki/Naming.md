# Naming

Names are built so Entra, Git, and the importer stay aligned.

## Conditional Access policies

```text
CA{NNN}-CSB-L{#}-{Persona}-{Category}-{AppsScope}-{Platform}-{Control}[-BLOCK]-v{major}.{minor}
```

| Part | Meaning | Example |
|------|---------|---------|
| `CA{NNN}` | Policy number / persona band | `CA001`, `CA100`, `CA250` |
| `CSB` | Cloud Shield Baseline | `CSB` |
| `L{#}` | Baseline level | `L1` … `L5` |
| Persona | Who it targets | `Global`, `Admins`, `Users`, `Guests`, `BreakGlass`, `ServiceAccounts` |
| Category | Control family | `IdentityProtection`, `SessionProtection`, `AttackSurfaceReduction`, `DeviceProtection`, `DataProtection` |
| Control | What it does | `StrengthMFA`, `DeviceCodeFlow`, … |
| `-BLOCK` | Grant control is block | optional |
| `-vX.Y` | Version | `-v1.0` |

**Rule:** `displayName` matches the filename without `.json`.

Example:

```text
CA001-CSB-L1-Global-IdentityProtection-RegisterSecurityInfo-AnyPlatform-StrengthMFA-v1.1
```

Status.md also records the earlier Global MFA example:

```text
CA000-CSB-LVL1-Global-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA-v1.0
```

Current files use `L1` (not `LVL1`). The Global MFA catch-all is now **CA200 L1** under the Users persona.

### Persona bands

| Range | Persona |
|-------|---------|
| 000–099 | Global |
| 100–199 | Admins |
| 200–299 | Users |
| 300–399 | Guests |
| 400–499 | Break glass |
| 500–599 | Service accounts |
| 600–699 | Agents (reserved; no policies in this baseline yet) |

Within a band, the last two digits of `CA{NNN}` map to category ranges:

| Policy number (last two digits) | Category |
|---------------------------------|----------|
| 00–19 | IdentityProtection |
| 20–29 | SessionProtection |
| 30–49 | AttackSurfaceReduction |
| 50–59 | DeviceProtection |
| 60–69 | DataProtection |
| 70–99 | Reserved |

Shared control order inside a category (skip a row if that persona does not have it):

- IdentityProtection: auth strength → register security info → admin-portals MFA
- SessionProtection: sign-in frequency → persistent browser → CAE → disable resilience
- AttackSurfaceReduction: legacy auth → authentication transfer → device code flow → unknown platforms → high-threat countries → untrusted locations → non-guest apps → admin-portals BLOCK
- DeviceProtection: register/join → Windows → macOS → Android → iOS
- DataProtection: Android App Protection / Office 365 app-enforced restrictions → iOS App Protection

### Category tokens

| Token | Use |
|-------|-----|
| `IdentityProtection` | MFA, register security info, admin-portals MFA |
| `SessionProtection` | Sign-in frequency, persistent browser, CAE, resilience |
| `AttackSurfaceReduction` | Blocks (country, apps, platforms, networks, auth flows) |
| `DeviceProtection` | Device join / compliance |
| `DataProtection` | App restrictions / app protection |

### Exceptions you will see

- **CA200** is used twice: Level 1 MFA and Level 2 phishing-resistant MFA. Distinguish them by `L1` / `L2` and the control token.
- **CA260** is used twice: Android app protection and Office 365 app-enforced restrictions (the former Global CA060 control, now in the Users band).
- Break glass persona token is `BreakGlass` (policies CA400, CA420, CA421).
- Agents band 600 is reserved; filenames for future agent policies are not in Config yet.

## Groups

```text
CSB - CA - Persona - BreakGlassAccounts
CSB - CA - Persona - ServiceAccounts
CSB - CA - Exclusion - Multifactor Authentication
CSB - CA - Exclusion - Phishing Resistant Authentication
CSB - CA - Exclusion - Legacy Authentication
CSB - CA - Exclusion - Authentication Flows
CSB - CA - Exclusion - Session Protection
CSB - CA - Exclusion - Device Compliance
CSB - CA - Exclusion - App Protection
```

Exclude group names do **not** include a policy number or version suffix. One category group can be referenced by several policies.

## Version bumps

When you change a policy:

1. Edit JSON under [`Config/ConditionalAccess/`](https://github.com/MrMikkelll/Conditional-Access-Framework/tree/main/Config/ConditionalAccess)  
2. Bump `-v{major}.{minor}` in **filename** and `displayName`  
3. Leave group names unchanged unless the logical group identity changes  

Next: [Policies](Policies.md) · [Deploy](Deploy.md)
