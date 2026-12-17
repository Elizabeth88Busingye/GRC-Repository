# 6. Board Risk Report · Q4 2026

[Overview](README.md) · [Method](01-context-and-methodology.md) · [Risk register](02-risk-register.md) · [Impact assessment](03-risk-impact-assessment.md) · [Control matrix](04-control-matrix.md) · [KRIs](05-kri-dashboard.md) · [Board report](06-board-risk-report.md)

📄 **[Download the designed four-page PDF](board-risk-report-Q4-2026.pdf)**

![Board risk report preview](images/board-report-preview.png)

**To:** Board Risk Committee · **From:** Risk and Compliance · **Date:** 2026-12-17 · **Company:** Rwenzori Pay Ltd (fictional)

## Executive summary

| Measure | Result |
|---|---|
| Critical risks (inherent → residual) | 🔴 2 → 0 |
| High risks (inherent → residual) | 🟠 13 → 4 |
| Controls tested effective | 🟢 17 of 33 |
| KRIs at red | 🔴 3 of 14 |

- **Overall risk is falling.** Both critical risks (SIM-swap fraud and money laundering) are below critical after controls. Fraud loss rate fell from 4.6 to 2.8 basis points since July.
- **Four risks remain High after controls** and are outside appetite: SIM-swap takeover, merchant API abuse, telco/USSD outage and nano-loan defaults.
- **Three KRIs are red:** critical vulnerabilities over 30 days, nano-loan NPLs (8.6%) and USSD downtime (7 hours in December).
- **No open regulator findings.** Trust account reconciliation is now automated.

## Decisions requested

1. **Approve** UGX 850m to contract a second USSD aggregator (MM-R12).
2. **Approve** tighter nano-loan limits and a credit bureau check (MM-R15), accepting an expected 10% drop in loan volumes.
3. **Note** temporary acceptance of residual High risk for MM-R01 and MM-R08 until their action plans complete in March 2027.

## Top 5 risks after controls

| ID | Risk | Inherent | Residual | Target | Action plan | Due |
|---|---|---|---|---|---|---|
| MM-R01 | SIM-swap account takeover | 🔴 Critical 20 | 🟠 High 12 | 🟡 Medium 6 | Go live with real-time SIM-swap check API for all telco partners; 48-hour limit on high-value transfers after a SIM change | 2027-03-31 |
| MM-R12 | Telco and USSD gateway outage | 🟠 High 16 | 🟠 High 12 | 🟡 Medium 6 | Contract a second USSD aggregator; add service credits to telco contracts | 2027-06-30 |
| MM-R08 | Merchant API abuse and broken authentication | 🟠 High 15 | 🟠 High 12 | 🟡 Medium 6 | Retire API v1; enforce OAuth 2.0 and mutual TLS for all merchants | 2027-03-31 |
| MM-R15 | Nano-loan defaults and over-indebtedness | 🟠 High 12 | 🟠 High 12 | 🟡 Medium 6 | Add credit bureau check and affordability cap; review pricing disclosure | 2027-03-31 |
| MM-R05 | Money laundering through wallets | 🔴 Critical 20 | 🟡 Medium 10 | 🟡 Medium 8 | Tune AML scenarios for mule networks; add network analytics | 2027-04-30 |

![Heat maps](images/heatmaps.png)

## Regulatory compliance status

| Requirement | Status | Comment |
|---|---|---|
| National Payment Systems Act 2020 and Regulations | 🟡 Amber | SIM-swap control and API security still being rolled out; trust account reconciliation automated |
| Anti-Money Laundering Act and FIA reporting | 🟢 Green | STRs filed on time for 2 months running; mule-network scenarios being tuned |
| Data Protection and Privacy Act 2019 | 🟡 Amber | PDPO registration current; DPIA for loan app and KYC image minimisation open |
| BoU consumer protection guidelines | 🟡 Amber | Fee disclosure on USSD and complaint times below target |
| PCI DSS v4.0.1 (card-linked services) | 🟡 Amber | Patch management control not effective; remediation by Feb 2027 |
| ISO/IEC 27001:2022 alignment | 🟢 Green | 22 of 33 controls mapped to Annex A; internal audit planned Q1 2027 |
