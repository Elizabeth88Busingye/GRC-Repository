# Internal Audit Checklist: Access Control and Incident Management

| Field | Value |
|---|---|
| Organization | Lakeside Data Services Ltd (fictional) |
| Audit reference | IA-2026-02 |
| Criteria | ISO/IEC 27001:2022 Clauses 9.2, Annex A 5.15 to 5.18, 5.24 to 5.26, 8.5; GDPR Art 33 |
| Scope | Production cloud environment, HR offboarding, incident response |
| Auditor | Elizabeth Busingye (independent of the areas audited) |
| Period | 1 July to 30 November 2026 |

## Audit checklist

| # | Control tested | Audit question | Evidence requested | Test method | Result |
|---|---|---|---|---|---|
| 1 | Access policy (5.15) | Is there an approved, current access control policy? | Policy document, approval record | Inspection | Conforms |
| 2 | Unique IDs (5.16) | Does every user have a unique account? | User list from identity provider | Inspection of full list | Conforms |
| 3 | MFA (8.5) | Is MFA enforced for all remote and admin access? | MFA enrollment report | Inspection; sample 25 users | **Minor NC** |
| 4 | Leavers (5.18) | Is access removed within 24 hours of leaving? | HR leaver list; account disable dates | Sample 15 leavers | **Major NC** |
| 5 | Access reviews (5.18) | Are quarterly access reviews done and acted on? | Review sign-offs for Q2 and Q3 | Inspection | Conforms |
| 6 | Privileged access (8.2) | Are admin accounts separate and logged? | Admin account list; log samples | Inspection; walkthrough | Observation |
| 7 | IR plan (5.24) | Is there a tested incident response plan? | IR plan; tabletop exercise report | Inspection | Conforms |
| 8 | Breach notification (GDPR Art 33) | Can the team assess and notify within 72 hours? | Breach assessment procedure; incident log | Walkthrough of 1 past incident | Opportunity for improvement |

## Findings summary

**Finding 1: Major nonconformity (control 5.18).** 4 of 15 sampled leavers (27%) kept active accounts for 3 to 11 days after leaving. Root cause: offboarding relies on a manual email from HR to IT. *Recommendation:* connect the HR system to the identity provider to disable accounts automatically, and run a monthly leaver reconciliation. *Linked risk:* R-003.

**Finding 2: Minor nonconformity (control 8.5).** 2 of 25 sampled users (8%) were exempt from MFA without a documented exception. *Recommendation:* remove the exemptions or record them through the exception process. *Linked risk:* R-002.

**Observation (control 8.2).** Two engineers use their admin accounts for daily work. *Recommendation:* remind staff of the separation requirement and monitor admin sign-ins.

**Opportunity for improvement (GDPR Art 33).** The breach assessment procedure has no template for the regulator notification. *Recommendation:* add a pre-filled notification template to the IR plan.

## Corrective action tracking

| Finding | Action owner | Due date | Status |
|---|---|---|---|
| 1 | HR Director / Head of IT | 2027-02-28 | Open |
| 2 | Head of IT | 2027-01-31 | Open |
