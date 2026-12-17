# 2. Risk Register

[Overview](README.md) · [Method](01-context-and-methodology.md) · [Risk register](02-risk-register.md) · [Impact assessment](03-risk-impact-assessment.md) · [Control matrix](04-control-matrix.md) · [KRIs](05-kri-dashboard.md) · [Board report](06-board-risk-report.md)

![Risk register](images/risk-register.png)

**Colour key:** 🔴 Critical (20–25) · 🟠 High (12–19) · 🟡 Medium (6–11) · 🟢 Low (1–5)

| ID | Category | Risk | Owner | Inherent | Rating | Controls | Residual | Rating | Target | Treatment | Status |
|---|---|---|---|:-:|---|---|:-:|---|:-:|---|---|
| **MM-R01** | Fraud | SIM-swap account takeover | Head of Fraud | 5×4 = **20** | 🔴 Critical | 🟡 Partially effective | 4×3 = **12** | 🟠 High | 🟡 6 | Mitigate | In progress |
| **MM-R02** | Fraud | Agent fraud and float misuse | Head of Agent Network | 4×3 = **12** | 🟠 High | 🟡 Partially effective | 2×3 = **6** | 🟡 Medium | 🟢 4 | Mitigate | In progress |
| **MM-R03** | Fraud | Social engineering and reversal scams | Head of Fraud | 5×3 = **15** | 🟠 High | 🟡 Partially effective | 3×3 = **9** | 🟡 Medium | 🟢 4 | Mitigate | In progress |
| **MM-R04** | Fraud | Insider fraud on back-office systems | Chief Operating Officer | 3×5 = **15** | 🟠 High | 🟡 Partially effective | 2×4 = **8** | 🟡 Medium | 🟢 4 | Mitigate | In progress |
| **MM-R05** | Financial crime | Money laundering through wallets | MLRO | 4×5 = **20** | 🔴 Critical | 🟡 Partially effective | 2×5 = **10** | 🟡 Medium | 🟡 8 | Mitigate | In progress |
| **MM-R06** | Financial crime | Weak customer KYC at agent onboarding | MLRO | 4×4 = **16** | 🟠 High | 🟡 Partially effective | 2×3 = **6** | 🟡 Medium | 🟢 3 | Mitigate | In progress |
| **MM-R07** | Financial crime | Sanctions and PEP screening failure | MLRO | 2×5 = **10** | 🟡 Medium | 🟢 Effective | 1×5 = **5** | 🟢 Low | 🟢 5 | Accept | Monitoring |
| **MM-R08** | Cyber | Merchant API abuse and broken authentication | CISO | 3×5 = **15** | 🟠 High | 🟡 Partially effective | 3×4 = **12** | 🟠 High | 🟡 6 | Mitigate | In progress |
| **MM-R09** | Cyber | Ransomware on the core wallet platform | CISO | 3×5 = **15** | 🟠 High | 🟡 Partially effective | 2×4 = **8** | 🟡 Medium | 🟢 4 | Mitigate | In progress |
| **MM-R10** | Cyber | Breach of customer personal data | Data Protection Officer | 3×5 = **15** | 🟠 High | 🟡 Partially effective | 2×4 = **8** | 🟡 Medium | 🟢 4 | Mitigate | In progress |
| **MM-R11** | Operational | Platform outage on peak days | Chief Technology Officer | 4×4 = **16** | 🟠 High | 🟡 Partially effective | 2×4 = **8** | 🟡 Medium | 🟡 6 | Mitigate | In progress |
| **MM-R12** | Third party | Telco and USSD gateway outage | Head of Partnerships | 4×4 = **16** | 🟠 High | 🟡 Partially effective | 3×4 = **12** | 🟠 High | 🟡 6 | Mitigate | Not started |
| **MM-R13** | Third party | Cloud hosting failure and data location | Chief Technology Officer | 2×4 = **8** | 🟡 Medium | 🟡 Partially effective | 1×4 = **4** | 🟢 Low | 🟢 4 | Accept | Monitoring |
| **MM-R14** | Liquidity | Trust account and e-money reconciliation breaks | Chief Finance Officer | 3×5 = **15** | 🟠 High | 🟢 Effective | 1×5 = **5** | 🟢 Low | 🟢 5 | Mitigate | Complete |
| **MM-R15** | Credit | Nano-loan defaults and over-indebtedness | Head of Digital Lending | 4×3 = **12** | 🟠 High | 🔴 Not effective | 4×3 = **12** | 🟠 High | 🟡 6 | Mitigate | In progress |
| **MM-R16** | Compliance | Consumer protection breaches | Head of Compliance | 3×4 = **12** | 🟠 High | 🟡 Partially effective | 2×3 = **6** | 🟡 Medium | 🟢 3 | Mitigate | In progress |
| **MM-R17** | Compliance | Late or missed regulatory reporting | Head of Compliance | 3×4 = **12** | 🟠 High | 🟢 Effective | 1×4 = **4** | 🟢 Low | 🟢 4 | Mitigate | Complete |
| **MM-R18** | Model | Outdated fraud detection rules | Head of Fraud | 3×3 = **9** | 🟡 Medium | 🔴 Not effective | 3×2 = **6** | 🟡 Medium | 🟢 4 | Mitigate | In progress |

Full data: [risk-register.csv](data/risk-register.csv) · colour-coded version with formulas: [Excel workbook](Rwenzori-Pay-Mobile-Money-Risk-and-Controls-Pack.xlsx)

## Risk details

### MM-R01 · SIM-swap account takeover  🟠

| | |
|---|---|
| **Category** | Fraud |
| **Cause** | Weak SIM replacement checks at telco outlets; wallet PIN reset relies on SMS |
| **Consequence** | Customer wallets drained; refunds, complaints and press coverage |
| **Owner** | Head of Fraud |
| **Scores** | Inherent 🔴 Critical (20) → Residual 🟠 High (12) → Target 🟡 Medium (6) |
| **Key controls** | C05 Real-time SIM-swap check, C06 Strong customer authentication, C07 Real-time fraud monitoring and velocity limits, C08 Customer fraud awareness campaigns |
| **Action plan** | Go live with real-time SIM-swap check API for all telco partners; 48-hour limit on high-value transfers after a SIM change (due 2027-03-31, in progress) |

### MM-R02 · Agent fraud and float misuse  🟡

| | |
|---|---|
| **Category** | Fraud |
| **Cause** | Agents split deposits to earn extra commission, perform transactions on behalf of customers or misuse float |
| **Consequence** | Commission leakage, customer losses, damage to agent channel trust |
| **Owner** | Head of Agent Network |
| **Scores** | Inherent 🟠 High (12) → Residual 🟡 Medium (6) → Target 🟢 Low (4) |
| **Key controls** | C09 Agent due diligence and onboarding, C10 Agent transaction and commission analytics, C11 Agent mystery shopping and spot checks, C12 Agent training and certification |
| **Action plan** | Extend commission anomaly analytics to all 18,000 agents; suspend agents above threshold (due 2027-02-28, in progress) |

### MM-R03 · Social engineering and reversal scams  🟡

| | |
|---|---|
| **Category** | Fraud |
| **Cause** | Fraudsters call customers claiming money was sent by mistake or posing as company staff |
| **Consequence** | Customer losses, complaints, reputational harm |
| **Owner** | Head of Fraud |
| **Scores** | Inherent 🟠 High (15) → Residual 🟡 Medium (9) → Target 🟢 Low (4) |
| **Key controls** | C07 Real-time fraud monitoring and velocity limits, C08 Customer fraud awareness campaigns, C26 Complaints handling with service levels |
| **Action plan** | Add in-app and USSD warning before reversals; local-language radio campaign (due 2027-03-31, in progress) |

### MM-R04 · Insider fraud on back-office systems  🟡

| | |
|---|---|
| **Category** | Fraud |
| **Cause** | Staff with broad access can adjust balances or approve reversals without second review |
| **Consequence** | Direct financial loss; regulatory and reputational damage |
| **Owner** | Chief Operating Officer |
| **Scores** | Inherent 🟠 High (15) → Residual 🟡 Medium (8) → Target 🟢 Low (4) |
| **Key controls** | C01 Maker-checker on balance adjustments and reversals, C02 Privileged access management and quarterly access reviews, C03 Security logging and SIEM monitoring, C13 Staff background screening |
| **Action plan** | Close remaining privileged-access review gaps; quarterly recertification (due 2027-01-31, in progress) |

### MM-R05 · Money laundering through wallets  🟡

| | |
|---|---|
| **Category** | Financial crime |
| **Cause** | Structuring below thresholds, mule wallets and rapid cash-in/cash-out patterns |
| **Consequence** | Regulatory sanctions under AML law, licence conditions, correspondent bank exit |
| **Owner** | MLRO |
| **Scores** | Inherent 🔴 Critical (20) → Residual 🟡 Medium (10) → Target 🟡 Medium (8) |
| **Key controls** | C14 AML transaction monitoring, C15 Tiered KYC with national ID verification, C16 Suspicious transaction reporting to FIA, C17 Sanctions and PEP screening |
| **Action plan** | Tune AML scenarios for mule networks; add network analytics (due 2027-04-30, in progress) |

### MM-R06 · Weak customer KYC at agent onboarding  🟡

| | |
|---|---|
| **Category** | Financial crime |
| **Cause** | Agents register wallets with borrowed or fake IDs; National ID checks skipped when systems are slow |
| **Consequence** | Unverified wallets used for fraud and laundering |
| **Owner** | MLRO |
| **Scores** | Inherent 🟠 High (16) → Residual 🟡 Medium (6) → Target 🟢 Low (3) |
| **Key controls** | C15 Tiered KYC with national ID verification, C09 Agent due diligence and onboarding, C12 Agent training and certification |
| **Action plan** | Block wallet activation until national ID verification succeeds (due 2027-02-28, in progress) |

### MM-R07 · Sanctions and PEP screening failure  🟢

| | |
|---|---|
| **Category** | Financial crime |
| **Cause** | Screening lists not updated; fuzzy matching gaps on local names |
| **Consequence** | Breach of sanctions obligations; regulatory fines |
| **Owner** | MLRO |
| **Scores** | Inherent 🟡 Medium (10) → Residual 🟢 Low (5) → Target 🟢 Low (5) |
| **Key controls** | C17 Sanctions and PEP screening |
| **Action plan** | Monitor; within appetite after daily list updates (due 2027-06-30, monitoring) |

### MM-R08 · Merchant API abuse and broken authentication  🟠

| | |
|---|---|
| **Category** | Cyber |
| **Cause** | Weak API keys, missing rate limits and inconsistent authorisation on older API versions |
| **Consequence** | Unauthorised payments, data exposure, merchant losses |
| **Owner** | CISO |
| **Scores** | Inherent 🟠 High (15) → Residual 🟠 High (12) → Target 🟡 Medium (6) |
| **Key controls** | C18 API gateway security, C19 Secure development and annual penetration testing, C04 Encryption of PINs and personal data |
| **Action plan** | Retire API v1; enforce OAuth 2.0 and mutual TLS for all merchants (due 2027-03-31, in progress) |

### MM-R09 · Ransomware on the core wallet platform  🟡

| | |
|---|---|
| **Category** | Cyber |
| **Cause** | Phishing or unpatched servers give attackers a foothold |
| **Consequence** | Full service outage, data loss, regulatory reporting, loss of trust |
| **Owner** | CISO |
| **Scores** | Inherent 🟠 High (15) → Residual 🟡 Medium (8) → Target 🟢 Low (4) |
| **Key controls** | C20 Endpoint protection and patch management, C21 Staff phishing awareness and simulations, C22 Immutable backups and restore testing, C23 Incident response plan |
| **Action plan** | Complete immutable backup rollout; run ransomware tabletop exercise (due 2027-02-28, in progress) |

### MM-R10 · Breach of customer personal data  🟡

| | |
|---|---|
| **Category** | Cyber |
| **Cause** | KYC images and transaction history stored widely; excessive staff access |
| **Consequence** | Notification to the data protection regulator, fines, compensation claims |
| **Owner** | Data Protection Officer |
| **Scores** | Inherent 🟠 High (15) → Residual 🟡 Medium (8) → Target 🟢 Low (4) |
| **Key controls** | C04 Encryption of PINs and personal data, C24 Data protection programme, C03 Security logging and SIEM monitoring, C02 Privileged access management and quarterly access reviews |
| **Action plan** | Minimise KYC image copies; complete DPIA for loan app (due 2027-03-31, in progress) |

### MM-R11 · Platform outage on peak days  🟡

| | |
|---|---|
| **Category** | Operational |
| **Cause** | Capacity not tested for salary-day and festive peaks |
| **Consequence** | Failed transactions, customer complaints, regulatory scrutiny |
| **Owner** | Chief Technology Officer |
| **Scores** | Inherent 🟠 High (16) → Residual 🟡 Medium (8) → Target 🟡 Medium (6) |
| **Key controls** | C22 Immutable backups and restore testing, C25 Capacity monitoring, DR site and BCP testing |
| **Action plan** | Load test to 3x normal peak before each festive season (due 2027-01-15, in progress) |

### MM-R12 · Telco and USSD gateway outage  🟠

| | |
|---|---|
| **Category** | Third party |
| **Cause** | Single USSD aggregator; limited contractual service levels |
| **Consequence** | Customers cannot transact; agent cash shortages |
| **Owner** | Head of Partnerships |
| **Scores** | Inherent 🟠 High (16) → Residual 🟠 High (12) → Target 🟡 Medium (6) |
| **Key controls** | C27 Third-party risk management, C25 Capacity monitoring, DR site and BCP testing |
| **Action plan** | Contract a second USSD aggregator; add service credits to telco contracts (due 2027-06-30, not started) |

### MM-R13 · Cloud hosting failure and data location  🟢

| | |
|---|---|
| **Category** | Third party |
| **Cause** | Reliance on one hosting region; unclear data location terms |
| **Consequence** | Extended outage; breach of data transfer rules |
| **Owner** | Chief Technology Officer |
| **Scores** | Inherent 🟡 Medium (8) → Residual 🟢 Low (4) → Target 🟢 Low (4) |
| **Key controls** | C27 Third-party risk management, C24 Data protection programme, C22 Immutable backups and restore testing |
| **Action plan** | Within appetite; review at contract renewal (due 2027-09-30, monitoring) |

### MM-R14 · Trust account and e-money reconciliation breaks  🟢

| | |
|---|---|
| **Category** | Liquidity |
| **Cause** | Manual reconciliation of e-money issued against trust account balances |
| **Consequence** | E-money not fully backed; breach of payment systems law |
| **Owner** | Chief Finance Officer |
| **Scores** | Inherent 🟠 High (15) → Residual 🟢 Low (5) → Target 🟢 Low (5) |
| **Key controls** | C28 Daily trust account reconciliation, C29 Reconciliation break escalation |
| **Action plan** | Automate daily reconciliation with maker-checker sign-off (due 2027-01-31, complete) |

### MM-R15 · Nano-loan defaults and over-indebtedness  🟠

| | |
|---|---|
| **Category** | Credit |
| **Cause** | Loan limits based on airtime and wallet history only; customers borrow from several apps |
| **Consequence** | Rising bad loans, consumer harm, conduct findings |
| **Owner** | Head of Digital Lending |
| **Scores** | Inherent 🟠 High (12) → Residual 🟠 High (12) → Target 🟡 Medium (6) |
| **Key controls** | C30 Credit scoring and affordability limits, C31 Transparent pricing and fee disclosure |
| **Action plan** | Add credit bureau check and affordability cap; review pricing disclosure (due 2027-03-31, in progress) |

### MM-R16 · Consumer protection breaches  🟡

| | |
|---|---|
| **Category** | Compliance |
| **Cause** | Fees not shown before confirmation; complaints not resolved on time |
| **Consequence** | Regulatory findings, refunds, reputational harm |
| **Owner** | Head of Compliance |
| **Scores** | Inherent 🟠 High (12) → Residual 🟡 Medium (6) → Target 🟢 Low (3) |
| **Key controls** | C26 Complaints handling with service levels, C31 Transparent pricing and fee disclosure |
| **Action plan** | Show full fee before every USSD confirmation (due 2027-02-28, in progress) |

### MM-R17 · Late or missed regulatory reporting  🟢

| | |
|---|---|
| **Category** | Compliance |
| **Cause** | Many reports (central bank returns, suspicious transaction reports, breach notices) tracked by email |
| **Consequence** | Penalties and loss of regulator confidence |
| **Owner** | Head of Compliance |
| **Scores** | Inherent 🟠 High (12) → Residual 🟢 Low (4) → Target 🟢 Low (4) |
| **Key controls** | C32 Regulatory reporting calendar, C16 Suspicious transaction reporting to FIA |
| **Action plan** | Regulatory reporting calendar with owners and reminders (due 2026-12-31, complete) |

### MM-R18 · Outdated fraud detection rules  🟡

| | |
|---|---|
| **Category** | Model |
| **Cause** | Rules not tuned since launch; high false positives hide real fraud |
| **Consequence** | Missed fraud and blocked genuine customers |
| **Owner** | Head of Fraud |
| **Scores** | Inherent 🟡 Medium (9) → Residual 🟡 Medium (6) → Target 🟢 Low (4) |
| **Key controls** | C07 Real-time fraud monitoring and velocity limits, C33 Fraud model and rule governance |
| **Action plan** | Quarterly rule tuning with model validation sign-off (due 2027-03-31, in progress) |
