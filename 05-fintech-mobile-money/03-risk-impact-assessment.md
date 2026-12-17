# 3. Risk Impact Assessment

[Overview](README.md) · [Method](01-context-and-methodology.md) · [Risk register](02-risk-register.md) · [Impact assessment](03-risk-impact-assessment.md) · [Control matrix](04-control-matrix.md) · [KRIs](05-kri-dashboard.md) · [Board report](06-board-risk-report.md)

![Risk impact assessment](images/risk-impact-assessment.png)

Each risk is scored from 1 (negligible) to 5 (severe) on five dimensions. The **highest** dimension becomes the impact score in the [risk register](02-risk-register.md), so a risk that is small in money but severe for the regulator is still rated severe.

**Colour key:** 🟢 1–2 Negligible/Minor · 🟡 3 Moderate · 🟠 4 Major · 🔴 5 Severe

| ID | Risk | Financial | Customer | Regulatory | Reputational | Operational | Overall | Inherent rating | Estimated exposure | Worst credible scenario |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|---|---|---|
| **MM-R01** | SIM-swap account takeover | 🟠 4 | 🟠 4 | 🟡 3 | 🟠 4 | 🟢 2 | **4** | 🔴 Critical | UGX 1.5bn a year | Organised group swaps 300 SIMs in a month and drains wallets before customers notice |
| **MM-R02** | Agent fraud and float misuse | 🟡 3 | 🟡 3 | 🟢 2 | 🟡 3 | 🟢 2 | **3** | 🟠 High | UGX 600m a year | Network of agents splits deposits for commission over 6 months |
| **MM-R03** | Social engineering and reversal scams | 🟢 2 | 🟡 3 | 🟢 2 | 🟡 3 | 🟢 1 | **3** | 🟠 High | UGX 150m a year (mostly customer losses) | Scam calls spike during festive season |
| **MM-R04** | Insider fraud on back-office systems | 🔴 5 | 🟡 3 | 🟠 4 | 🟠 4 | 🟡 3 | **5** | 🟠 High | UGX 6bn single event | Back-office staff member inflates balances on linked wallets and cashes out |
| **MM-R05** | Money laundering through wallets | 🟡 3 | 🟢 1 | 🔴 5 | 🔴 5 | 🟢 2 | **5** | 🔴 Critical | Fines plus loss of banking partner | Regulator finds mule networks moving funds undetected |
| **MM-R06** | Weak customer KYC at agent onboarding | 🟢 2 | 🟢 2 | 🟠 4 | 🟡 3 | 🟢 2 | **4** | 🟠 High | UGX 150m plus regulatory action | Audit finds 4% of wallets registered without verified ID |
| **MM-R07** | Sanctions and PEP screening failure | 🟡 3 | 🟢 1 | 🔴 5 | 🔴 5 | 🟢 1 | **5** | 🟡 Medium | Fines; licence conditions | Payment to a sanctioned person goes undetected |
| **MM-R08** | Merchant API abuse and broken authentication | 🟠 4 | 🔴 5 | 🟠 4 | 🔴 5 | 🟡 3 | **5** | 🟠 High | UGX 3bn | Attacker abuses old API version to push unauthorised payouts |
| **MM-R09** | Ransomware on the core wallet platform | 🟠 4 | 🔴 5 | 🟠 4 | 🔴 5 | 🔴 5 | **5** | 🟠 High | UGX 4bn plus 3 days outage | Ransomware encrypts core platform and backups on a salary day |
| **MM-R10** | Breach of customer personal data | 🟡 3 | 🔴 5 | 🔴 5 | 🔴 5 | 🟢 2 | **5** | 🟠 High | Fines plus compensation claims | KYC images of 1 million customers exposed |
| **MM-R11** | Platform outage on peak days | 🟡 3 | 🟠 4 | 🟡 3 | 🟠 4 | 🟠 4 | **4** | 🟠 High | UGX 800m lost revenue and refunds | Platform fails for 6 hours on 25 December |
| **MM-R12** | Telco and USSD gateway outage | 🟡 3 | 🟠 4 | 🟢 2 | 🟠 4 | 🟠 4 | **4** | 🟠 High | UGX 700m lost revenue | USSD aggregator outage for 12 hours |
| **MM-R13** | Cloud hosting failure and data location | 🟢 2 | 🟡 3 | 🟠 4 | 🟡 3 | 🟠 4 | **4** | 🟡 Medium | UGX 400m | Hosting region outage for 24 hours |
| **MM-R14** | Trust account and e-money reconciliation breaks | 🔴 5 | 🟠 4 | 🔴 5 | 🔴 5 | 🟢 2 | **5** | 🟠 High | Shortfall in trust account; licence risk | Reconciliation break hides a shortfall for weeks |
| **MM-R15** | Nano-loan defaults and over-indebtedness | 🟡 3 | 🟡 3 | 🟢 2 | 🟡 3 | 🟢 1 | **3** | 🟠 High | UGX 900m in write-offs | Default rate doubles after a poor harvest season |
| **MM-R16** | Consumer protection breaches | 🟢 2 | 🟡 3 | 🟠 4 | 🟠 4 | 🟢 1 | **4** | 🟠 High | Refunds plus regulatory findings | Central bank inspection finds fees not disclosed on USSD |
| **MM-R17** | Late or missed regulatory reporting | 🟢 2 | 🟢 1 | 🟠 4 | 🟡 3 | 🟢 1 | **4** | 🟠 High | Penalties | Suspicious transaction reports filed late for a quarter |
| **MM-R18** | Outdated fraud detection rules | 🟡 3 | 🟢 2 | 🟢 2 | 🟢 2 | 🟡 3 | **3** | 🟡 Medium | UGX 300m in missed fraud | Fraud pattern changes and rules miss it for 2 months |
| | **Average** | 3.1 | 3.1 | 3.6 | 3.9 | 2.4 | | | | |

## What this tells us

- **Reputational (3.9) and regulatory (3.6) impact are highest on average.** For a mobile money provider, trust and the licence matter more than any single loss.
- **Four risks reach severe (5) regulatory impact:** money laundering, sanctions screening, customer data breach and trust account breaks. These drive the zero-appetite statements.
- **Operational impact is highest for ransomware and outages**, which is why backup, disaster recovery and second-supplier actions are prioritised.

Full data: [risk-impact-assessment.csv](data/risk-impact-assessment.csv)
