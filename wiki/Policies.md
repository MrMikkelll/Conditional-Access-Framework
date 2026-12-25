# Policy catalog

One list of policies in this baseline. Source of truth: [`Config/ConditionalAccess/`](https://github.com/MrMikkelll/Conditional-Access-Framework/tree/main/Config/ConditionalAccess) (**35 JSON files**).

```mermaid
flowchart LR
  Levels["By level L1–L5"] --> Catalog["This page"]
  Personas["By persona 000–500"] --> Catalog
```

Browse by [level](#by-level) or by [persona](#by-persona). Intent lines are short summaries — open the JSON for exact conditions.

Grant controls that require more than one control use **Require all the selected controls**.

---

## By level

### Level 1 — Every tenant

| ID | Persona | Intent |
|----|---------|--------|
| CA001 | Global | MFA (auth strength) when registering security info; guests excluded |
| CA030 | Global | Block legacy authentication |
| CA050 | Global | MFA (auth strength) when registering or joining a device |
| CA200 | Users | MFA (auth strength) for all users; break glass and service accounts excluded |
| CA300 | Guests | MFA for guests / external users |
| CA400 | Break glass | Require the custom BreakGlass authentication strength |
| CA420 | Break glass | Sign-in frequency (4 hours) for break glass |
| CA421 | Break glass | Never persistent browser for break glass |

### Level 2 — Strengthen, low employee impact

| ID | Persona | Intent |
|----|---------|--------|
| CA004 | Global | MFA (auth strength) for Microsoft admin portals |
| CA031 | Global | Block authentication transfer |
| CA032 | Global | Block device code flow |
| CA033 | Global | Block unknown / unwanted platforms |
| CA100 | Admins | Phishing-resistant MFA for privileged roles |
| CA101 | Admins | Phishing-resistant MFA or TAP when registering security info |
| CA120 | Admins | Sign-in frequency (9 hours) for admins |
| CA121 | Admins | Never persistent browser for admins |
| CA200 | Users | Phishing-resistant MFA for members; guests and admin roles excluded |
| CA320 | Guests | Sign-in frequency (12 hours) for guests |
| CA321 | Guests | Never persistent browser for guests |
| CA500 | Service accounts | MFA (auth strength) for the service-accounts group |
| CA520 | Service accounts | Continuous Access Evaluation (strict location) |
| CA530 | Service accounts | Block service accounts outside trusted countries and networks |

### Level 3 — Users and devices

| ID | Persona | Intent |
|----|---------|--------|
| CA220 | Users | Sign-in frequency (1 hour) on unmanaged devices |
| CA221 | Users | Never persistent browser on unmanaged devices |
| CA250 | Users | Require compliant Windows devices |
| CA251 | Users | Require compliant macOS devices |
| CA252 | Users | Require compliant Android devices (company-owned filter) |
| CA253 | Users | Require compliant iOS devices (company-owned filter) |
| CA260 | Users | App protection for unmanaged Android |
| CA260 | Users | App-enforced restrictions for unmanaged browser access to Office 365 |
| CA261 | Users | App protection for unmanaged iOS |

> [!NOTE]
> CA260 Office 365 app-enforced restrictions also need extra SharePoint / OneDrive configuration in the tenant before the control takes effect.

### Level 4 — Security over convenience

| ID | Persona | Intent |
|----|---------|--------|
| CA034 | Global | Block sign-ins from high-threat countries |
| CA122 | Admins | Disable authentication resilience defaults for admins |

### Level 5 — Maximum foundation

| ID | Persona | Intent |
|----|---------|--------|
| CA330 | Guests | Block guests from non-guest apps |
| CA331 | Guests | Block guests from Microsoft admin portals |

### Agents track

Band **600** is reserved. This baseline does not include CA600–CA604 yet. See [TODO](TODO.md).

---

## By persona

### 000 Global

CA001, CA004, CA030, CA031, CA032, CA033, CA034, CA050

### 100 Admins

CA100, CA101, CA120, CA121, CA122

### 200 Users

CA200 (L1 MFA), CA200 (L2 phishing-resistant MFA), CA220, CA221, CA250, CA251, CA252, CA253, CA260 (Android app protection), CA260 (Office 365 app-enforced restrictions), CA261

### 300 Guests

CA300, CA320, CA321, CA330, CA331

### 400 Break glass

CA400, CA420, CA421

### 500 Service accounts

CA500, CA520, CA530

### 600 Agents

None in this baseline yet.

---

## Related

- [Levels](Levels.md) — where to start
- [Personas](Personas.md) — who policies protect
- [Naming](Naming.md) — how names are built
- [Deploy](Deploy.md) — import and enable safely
