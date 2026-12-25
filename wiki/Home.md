# CloudShield Conditional Access Framework

Microsoft Entra Conditional Access as code. Policies, groups, named locations, and authentication strengths live under [`Config/`](https://github.com/MrMikkelll/Conditional-Access-Framework/tree/main/Config) in the main repo.

The baseline is organized by **personas** (who a policy protects) and **levels** (recommended rollout order). Source of truth for policy files: [`Config/ConditionalAccess/`](https://github.com/MrMikkelll/Conditional-Access-Framework/tree/main/Config/ConditionalAccess) (**35 policies**).

> [!IMPORTANT]
> Add emergency access accounts to **`CSB - CA - Persona - BreakGlassAccounts`** before enabling policies.

## Wiki pages

| Page | Description |
|------|-------------|
| [Personas](Personas.md) | Who each band protects (000–600) |
| [Levels](Levels.md) | Where to start (L1 → L5) |
| [Policies](Policies.md) | Full catalog by level and persona |
| [Deploy](Deploy.md) | Import, report-only, analyze, activate |
| [Exclusions](Exclusions.md) | Break glass, persona groups, and category excludes |
| [Named locations](Named-Locations.md) | Country and network lists |
| [Naming](Naming.md) | `CA{NNN}-CSB-L{#}-…-vX.Y` formula and number ranges |
| [TODO](TODO.md) | Working checklist (maintained separately) |

## Start here

1. Learn [Personas](Personas.md)
2. Pick a starting [level](Levels.md) — Level 1 for every tenant
3. Follow [Deploy](Deploy.md)

Repo: [MrMikkelll/Conditional-Access-Framework](https://github.com/MrMikkelll/Conditional-Access-Framework)
