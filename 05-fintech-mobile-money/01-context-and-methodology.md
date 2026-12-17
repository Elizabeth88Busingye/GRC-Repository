# 1. Context and Methodology

[Overview](README.md) · [Method](01-context-and-methodology.md) · [Risk register](02-risk-register.md) · [Impact assessment](03-risk-impact-assessment.md) · [Control matrix](04-control-matrix.md) · [KRIs](05-kri-dashboard.md) · [Board report](06-board-risk-report.md)

> **Fictional company.** Rwenzori Pay Ltd and all figures are invented for a portfolio. Uganda law references show the area of the law a control supports; confirm exact sections against the current official text before relying on them.

## The company

| Item | Detail |
|---|---|
| Name | Rwenzori Pay Ltd (fictional) |
| Licence | Payment service provider and issuer of electronic money under the National Payment Systems Act 2020 |
| Customers | About 4.2 million active wallets, mostly via USSD; smartphone app for about 30% |
| Distribution | 18,000 agents across Uganda handling cash-in and cash-out |
| Products | Person-to-person transfers, bill payments, merchant payments API, nano-loans with a partner bank |
| Key partners | Two mobile network operators, one USSD aggregator, one cloud hosting provider, trust account bank |

## Scope

Fraud, financial crime, cyber, operational, third-party, liquidity, credit, compliance and model risk across the wallet, agent, merchant and lending services. Period: Q4 2026.

## Scoring

**Risk score = Likelihood × Impact**, each from 1 to 5. Impact is the highest score across five dimensions (see the [risk impact assessment](03-risk-impact-assessment.md)).

| Score | Likelihood | Impact |
|:-:|---|---|
| 1 | Rare: less than once in 5 years | Negligible: under UGX 20m; no customer effect |
| 2 | Unlikely: once in 2 to 5 years | Minor: UGX 20m to 200m; under 1,000 customers affected |
| 3 | Possible: about once a year | Moderate: UGX 200m to 1bn; regulator may enquire |
| 4 | Likely: several times a year | Major: UGX 1bn to 5bn; formal regulatory finding; national press |
| 5 | Almost certain: monthly or more | Severe: over UGX 5bn; licence action; mass customer harm |

| Likelihood ↓ / Impact → | 1 | 2 | 3 | 4 | 5 |
|---|:-:|:-:|:-:|:-:|:-:|
| **5** | 🟢 5 | 🟡 10 | 🟠 15 | 🔴 20 | 🔴 25 |
| **4** | 🟢 4 | 🟡 8 | 🟠 12 | 🟠 16 | 🔴 20 |
| **3** | 🟢 3 | 🟡 6 | 🟡 9 | 🟠 12 | 🟠 15 |
| **2** | 🟢 2 | 🟢 4 | 🟡 6 | 🟡 8 | 🟡 10 |
| **1** | 🟢 1 | 🟢 2 | 🟢 3 | 🟢 4 | 🟢 5 |

| Rating | Score | Required action |
|---|---|---|
| 🔴 Critical | 20 to 25 | Treat immediately; report to the board |
| 🟠 High | 12 to 19 | Treatment plan within 30 days; board approval needed to accept |
| 🟡 Medium | 6 to 11 | Treat within 90 days, or accept with risk owner and CRO sign-off |
| 🟢 Low | 1 to 5 | Accept and monitor |

## Three scores per risk

- **Inherent:** before any controls.
- **Residual:** after current controls, based on Q4 2026 control testing.
- **Target:** expected after the action plan is complete.

## Risk appetite (summary)

- **Zero appetite** for breaches of AML, sanctions or e-money safeguarding rules.
- **Low appetite** for customer data breaches, fraud losses above 2 basis points of value and outages over 4 hours.
- **Moderate appetite** for credit risk in nano-lending, within approved loss limits.

## Control testing scale

| Result | Meaning |
|---|---|
| 🟢 Effective | Designed well and operated as intended for the full period |
| 🟡 Partially effective | Gaps in design or exceptions in operation; remediation agreed |
| 🔴 Not effective | Control missing or failed; risk owner must act within 30 days |
