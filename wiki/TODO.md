# TODO

Working checklist for this baseline. Policy JSON under `Config/` is the source of truth.

- [x] Require all selected grant controls
- [x] Separate authentication transfer (CA031) and device code flow (CA032)
- [x] Switch MFA grants to authentication strength where the baseline uses MFA
- [x] Rename groups to persona and category names
- [x] Add Register security information policies (CA001, CA101)
- [x] Add version numbers on admin policies
- [x] Verify admin role groups / role assignments on CA100–CA122
- [x] Exclude guests from CA001 (guest MFA is CA300)
- [x] Test passkey registration via TAP with Register Security Info allowing TAP
- [x] Define policy order based on persona and policy type category
- [x] CAE for service accounts (CA520)
- [ ] Extra SharePoint / OneDrive configuration so CA260 app-enforced restrictions work
- [ ] Passkey requirement blocks sign-in in many cases, e.g. virtual servers — how to account for this
- [ ] Verify exclusions for all CA policies
- [ ] Block / catch-all rule
- [ ] GSA — catalog policies
- [ ] Agents — catalog policies
- [ ] Workload identities — catalog policies
- [ ] PAW — catalog policies
- [ ] Test as final task
- [ ] Architecture — visual diagrams
- [ ] Docs review
