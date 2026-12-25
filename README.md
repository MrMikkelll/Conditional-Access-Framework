# CloudShield Conditional Access Baseline

A Microsoft Entra Conditional Access baseline as code. Policies, groups, named locations, and authentication strengths live under [`Config/`](Config/) so you can version, review, and deploy the same guardrails across tenants.

The baseline is organized by **personas** (who a policy protects) and **levels** (recommended rollout order). Inspired by [j0eyv/ConditionalAccessBaseline](https://github.com/j0eyv/ConditionalAccessBaseline) and Microsoft Conditional Access for Zero Trust guidance.

> [!IMPORTANT]
> Add emergency access accounts to **`CSB - CA - Persona - BreakGlassAccounts`** before enabling policies.

## Start here

| Step | What to do |
|-----:|------------|
| 1 | Learn **personas** — who each policy band covers (see below) |
| 2 | Pick a starting **level** — Level 1 for every tenant (see below) |
| 3 | Follow **Deploy this baseline** — import, report-only, analyze, then activate |

## Personas at a glance

Personas answer **who** a policy protects. The number is a band in the policy name (`CA000`, `CA100`, …). Global is the tenant-wide floor; other personas add stricter rules. Break glass accounts are excluded from most policies so emergency access still works.

| Band | Persona | Role |
|------|---------|------|
| 000 | Global | Tenant-wide floor: register security info, legacy auth, device join, attack-surface blocks. Exclusions rare and deliberate |
| 100 | Admins | Privileged Entra roles, including external providers who hold those roles; phishing-resistant MFA and tighter sessions |
| 200 | Users | Member user type, including guest-origin accounts set as Member; MFA, then devices and app protection |
| 300 | Guests | Guest user type; MFA, session limits, and (Level 5) limited apps and admin portals |
| 400 | Break glass | Emergency accounts only; excluded from general policies and covered by dedicated BreakGlass controls |
| 500 | Service accounts | Designated service accounts in a dedicated group; MFA, trusted locations, and CAE |
| 600 | Agents | Reserved band — agent policies are not in this baseline yet |

## Levels at a glance

Levels are a **recommended rollout order** — our opinion on what to enable first — not a hard security standard. Policy names use `L1`–`L5` so you can filter in Entra and Git.

| Level | Meaning |
|------:|---------|
| **1** | Floor for every tenant — whether you have 5 or 5,000 people |
| **2** | Harden security with low impact on standard employees |
| **3** | Critical identities are covered; tighten users and devices next |
| **4** | Prefer security over short workability hits |
| **5** | Maximum foundation for large or high-assurance orgs (guest app / admin-portal blocks) |

Source of truth: [`Config/ConditionalAccess/`](Config/ConditionalAccess/) (37 policies).

## Deploy this baseline

1. Turn off **Security Defaults** (they conflict with Conditional Access).  
2. Confirm built-in **MFA** and **phishing-resistant MFA** authentication strengths exist, and import the custom strengths **BreakGlass** and **Phishing-resistant MFA or TAP** from [`Config/AuthenticationStrengths/`](Config/AuthenticationStrengths/).  
3. **Import** the baseline in **Off** or **Report-only** state using one of these tools:

| Tool | Link |
|------|------|
| **CA Importer** | [ca-importer.mikkeldamgaard.dk](https://ca-importer.mikkeldamgaard.dk) |
| **IntuneManagement** | [Micke-K/IntuneManagement](https://github.com/Micke-K/IntuneManagement) |

4. Create **break-glass** accounts (or reuse existing ones) and add them to `CSB - CA - Persona - BreakGlassAccounts`.  
5. Add automation / service accounts to `CSB - CA - Persona - ServiceAccounts` if you use that persona.  
6. Set the Conditional Access policies you want to use to **Report-only**. Leave them there for **at least one month** before activating. Start with **Level 1**, then advance level by level.  
7. **Analyze** policy impact in Microsoft Entra ID (sign-in logs / What If / insights).  
8. Complete extra **SharePoint / OneDrive** settings before enforcing CA261 app-enforced restrictions.  
9. **Activate** the policies (On) when the impact looks acceptable.

More detail if you need it: [Deploy (wiki)](https://github.com/MrMikkelll/Conditional-Access-Framework/wiki/Deploy).

## Optional deeper docs

The sections above are enough to get started. Use the [wiki](https://github.com/MrMikkelll/Conditional-Access-Framework/wiki) when you need more detail.

| Doc | Description |
|-----|-------------|
| [Personas](https://github.com/MrMikkelll/Conditional-Access-Framework/wiki/Personas) | Who each band protects (000–600) |
| [Levels](https://github.com/MrMikkelll/Conditional-Access-Framework/wiki/Levels) | Where to start (1 → 5) |
| [Policies](https://github.com/MrMikkelll/Conditional-Access-Framework/wiki/Policies) | Catalog by level and persona |
| [Deploy](https://github.com/MrMikkelll/Conditional-Access-Framework/wiki/Deploy) | Full deploy order: import, report-only, analyze, activate |
| [Exclusions](https://github.com/MrMikkelll/Conditional-Access-Framework/wiki/Exclusions) | Break glass, persona groups, and category excludes |
| [Named locations](https://github.com/MrMikkelll/Conditional-Access-Framework/wiki/Named-Locations) | Country and network lists |
| [Naming](https://github.com/MrMikkelll/Conditional-Access-Framework/wiki/Naming) | `CSB`, `L#`, versioning |
| [Changelog](https://github.com/MrMikkelll/Conditional-Access-Framework/wiki/Changelog) | Changes from the original CloudShield baseline |

## Authors

### Philip Ølholm Fredberg Hassing
Cloud Security Consultant  
[GitHub](https://github.com/CloudShieldio) · [LinkedIn](https://www.linkedin.com/in/philip-fredberg-hassing/)

### Mikkel Lyngskov Damgaard
Junior Cloud Infrastructure Consultant  
[GitHub](https://github.com/MrMikkelll) · [LinkedIn](https://www.linkedin.com/in/mikkel-damgaard/)

## License

MIT — see [LICENSE](LICENSE).
