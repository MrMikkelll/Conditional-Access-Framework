# Baseline levels

Levels show **where to start**. They are a recommended rollout order — our opinion on what matters most — not a hard security standard.

```mermaid
flowchart BT
  L5["Level 5 — Maximum foundation"]
  L4["Level 4 — Security over convenience"]
  L3["Level 3 — Users and devices"]
  L2["Level 2 — Strengthen with low employee impact"]
  L1["Level 1 — Every tenant starts here"]

  L1 --> L2 --> L3 --> L4 --> L5
```

## Pick your level

| Level | Who it is for | What it means |
|------:|---------------|---------------|
| **1** | Every tenant | Put these policies in place whether you have 5 or 5,000 people. This is the floor. |
| **2** | Teams ready to harden | Strengthen security while keeping impact on standard employees low. |
| **3** | After critical assets | Admins and service accounts are covered. Now raise the bar for users and devices. |
| **4** | Security-first orgs | You accept short workability hits. A blocked user for a day or two is better than a weak control. |
| **5** | Large / high-assurance | Maximum foundational posture for large enterprises or special environments. Guest app and admin-portal blocks ship here. |

## How levels work with policies

Policy names include `L1` … `L5` so you can filter in Entra and Git.

| In Config | Docs meaning |
|-----------|--------------|
| `L1` | Level 1 |
| `L2` | Level 2 |
| `L3` | Level 3 |
| `L4` | Level 4 |
| `L5` | Level 5 (CA330, CA331) |

**Agents** (band 600) are reserved. This baseline does not ship agent policies yet.

Full list: [Policies](Policies.md).

## Suggested path

1. Deploy **Level 1** (including break-glass hygiene).
2. Add **Level 2** when MFA and exclusions are stable (admins, guests, service accounts, phishing-resistant MFA for users).
3. Add **Level 3** when device management is ready (Users compliant-device, unmanaged sessions, app protection).
4. Add **Level 4** when leadership accepts stricter location and admin session controls.
5. Add **Level 5** for maximum guest surface reduction (non-guest apps, admin portals).

Next: [Personas](Personas.md) · [Policies](Policies.md) · [Deploy](Deploy.md)
