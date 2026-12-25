# Named locations

Named locations are allow-lists (or country lists) that location policies use. Customize them **per customer before** turning those policies on.

```mermaid
flowchart LR
  SignIn["Sign-in"] --> Policy["Location policy"]
  Policy -->|"from allow-list / expected set"| Allow["Allowed"]
  Policy -->|"everywhere else"| Block["Blocked"]
```

## Locations in this baseline

| Name | What it is | Typical use |
|------|------------|-------------|
| `ALLOWED COUNTRIES - SERVICE ACCOUNTS` | Country allow-list for automation | Service-account location pin (CA530) |
| `ALLOWED NETWORKS - SERVICE ACCOUNTS` | Network list for automation | Service-account location pin (CA530) |
| `HIGH RISK COUNTRIES` | High-threat country list | High-threat country block (CA034) |

JSON: [`Config/NamedLocations/`](https://github.com/MrMikkelll/Conditional-Access-Framework/tree/main/Config/NamedLocations).

The shipped country and IP values are **placeholders** from the export tenant (for example `NL` and `192.168.1.2/32`). Replace them before you enable CA530 or CA034.

## How policies use them

Location policies typically either:

1. **Include** a named list (block only those countries — CA034 + `HIGH RISK COUNTRIES`), or  
2. Include **All** locations and **exclude** the trusted allow-list (CA530 — sign-ins from allowed countries **or** allowed networks pass; others are blocked)

CA500 includes All locations and does not pin service accounts to a country.

## Customize per customer

- Set country codes to where people and automation actually work  
- Keep service-account country and network lists separate when automation must be tighter than users  
- Review the high-threat country list against the customer’s travel and partner footprint  

Keep display names stable — import remapping relies on them via [`MigrationTable.json`](https://github.com/MrMikkelll/Conditional-Access-Framework/blob/main/Config/MigrationTable.json).

Next: [Deploy](Deploy.md) · [Exclusions](Exclusions.md)
