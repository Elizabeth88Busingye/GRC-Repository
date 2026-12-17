# 4. Control Matrix and Framework Mapping

[Overview](README.md) · [Method](01-context-and-methodology.md) · [Risk register](02-risk-register.md) · [Impact assessment](03-risk-impact-assessment.md) · [Control matrix](04-control-matrix.md) · [KRIs](05-kri-dashboard.md) · [Board report](06-board-risk-report.md)

![Control matrix](images/control-matrix.png)

One set of 33 controls is mapped to Uganda law and to international standards, so one test of a control gives evidence for several frameworks at once.

**Test results (Q4 2026):** 🟢 17 effective · 🟡 13 partially effective · 🔴 3 not effective

| ID | Control | Type | Frequency | Owner | Risks | NPS Act 2020 / BoU | AML Act / FIA | Data Protection Act 2019 | ISO 27001:2022 | PCI DSS v4.0.1 | NIST CSF 2.0 | Test result |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **C01** | Maker-checker on balance adjustments and reversals | Preventive | Per transaction | Chief Operating Officer | MM-R04 | NPS Act 2020: risk management and internal controls | – | – | 5.3 Segregation of duties | 7.2 | PR.AA-05 | 🟢 Effective |
| **C02** | Privileged access management and quarterly access reviews | Preventive | Quarterly | CISO | MM-R04, MM-R10 | NPS Act 2020: security of payment systems | – | DPPA 2019: security safeguards | 5.18 Access rights; 8.2 Privileged access | 7.2.4; 8.2 | PR.AA-05 | 🟡 Partially effective |
| **C03** | Security logging and SIEM monitoring | Detective | Continuous | CISO | MM-R04, MM-R10 | NPS Act 2020: security of payment systems | – | DPPA 2019: security safeguards | 8.15 Logging; 8.16 Monitoring | 10.2; 10.4 | DE.CM-03 | 🟢 Effective |
| **C04** | Encryption of PINs and personal data | Preventive | Continuous | CISO | MM-R08, MM-R10 | NPS Act 2020: security of payment systems | – | DPPA 2019: security safeguards | 8.24 Use of cryptography | 3.5; 4.2 | PR.DS-01; PR.DS-02 | 🟢 Effective |
| **C05** | Real-time SIM-swap check | Preventive | Per transaction | Head of Fraud | MM-R01 | NPS Regulations 2021: customer protection and security | – | – | 8.5 Secure authentication | 8.3 | PR.AA-03 | 🟡 Partially effective |
| **C06** | Strong customer authentication | Preventive | Per transaction | CISO | MM-R01 | NPS Regulations 2021: customer protection and security | – | – | 8.5 Secure authentication | 8.3; 8.4 | PR.AA-03 | 🟢 Effective |
| **C07** | Real-time fraud monitoring and velocity limits | Detective | Continuous | Head of Fraud | MM-R01, MM-R03, MM-R18 | NPS Act 2020: risk management | AML Act: ongoing monitoring | – | 8.16 Monitoring activities | 10.4 | DE.AE-02 | 🟡 Partially effective |
| **C08** | Customer fraud awareness campaigns | Preventive | Monthly | Head of Marketing | MM-R01, MM-R03 | BoU consumer protection guidelines: disclosure and education | – | – | – | – | PR.AT-01 | 🟢 Effective |
| **C09** | Agent due diligence and onboarding | Preventive | Per agent | Head of Agent Network | MM-R02, MM-R06 | NPS Agents Regulations 2021: agent due diligence | AML Act: customer due diligence | – | 5.19 Supplier relationships | 12.8 | GV.SC-06 | 🟢 Effective |
| **C10** | Agent transaction and commission analytics | Detective | Daily | Head of Agent Network | MM-R02 | NPS Agents Regulations 2021: agent oversight | – | – | 8.16 Monitoring activities | – | DE.AE-02 | 🟡 Partially effective |
| **C11** | Agent mystery shopping and spot checks | Detective | Monthly | Head of Agent Network | MM-R02 | NPS Agents Regulations 2021: agent oversight | – | – | 5.22 Monitoring of supplier services | 12.8.4 | GV.SC-07 | 🟢 Effective |
| **C12** | Agent training and certification | Preventive | Annual | Head of Agent Network | MM-R02, MM-R06 | NPS Agents Regulations 2021: agent training | AML Act: training | – | 6.3 Awareness and training | 12.6 | PR.AT-01 | 🟢 Effective |
| **C13** | Staff background screening | Preventive | Per hire | Head of HR | MM-R04 | NPS Act 2020: fit and proper requirements | – | – | 6.1 Screening | 12.7 | GV.RR-04 | 🟢 Effective |
| **C14** | AML transaction monitoring | Detective | Daily | MLRO | MM-R05 | – | AML Act: monitoring and record keeping | – | – | – | DE.AE-02 | 🟡 Partially effective |
| **C15** | Tiered KYC with national ID verification | Preventive | Per customer | MLRO | MM-R05, MM-R06 | NPS Regulations 2021: customer identification | AML Act: customer due diligence | DPPA 2019: lawful processing | – | – | PR.AA-02 | 🟡 Partially effective |
| **C16** | Suspicious transaction reporting to FIA | Corrective | Per case | MLRO | MM-R05, MM-R17 | – | AML Act: suspicious transaction reporting | – | – | – | RS.CO-02 | 🟢 Effective |
| **C17** | Sanctions and PEP screening | Preventive | Daily | MLRO | MM-R05, MM-R07 | – | AML Act: sanctions and PEP checks | – | – | – | GV.OC-03 | 🟢 Effective |
| **C18** | API gateway security | Preventive | Continuous | CISO | MM-R08 | NPS Act 2020: security of payment systems | – | DPPA 2019: security safeguards | 8.20 Network security; 8.26 Application security | 6.4; 8.3 | PR.PS-01; PR.IR-01 | 🟡 Partially effective |
| **C19** | Secure development and annual penetration testing | Preventive | Annual | CISO | MM-R08 | NPS Act 2020: security of payment systems | – | DPPA 2019: security safeguards | 8.25 Secure development; 8.29 Security testing | 6.2; 11.4 | PR.PS-06; ID.RA-01 | 🟢 Effective |
| **C20** | Endpoint protection and patch management | Preventive | Continuous | CISO | MM-R09 | NPS Act 2020: security of payment systems | – | – | 8.7 Malware protection; 8.8 Technical vulnerabilities | 5.2; 6.3.3 | PR.PS-02; DE.CM-09 | 🔴 Not effective |
| **C21** | Staff phishing awareness and simulations | Preventive | Monthly | CISO | MM-R09 | – | – | – | 6.3 Awareness and training | 12.6 | PR.AT-01 | 🟡 Partially effective |
| **C22** | Immutable backups and restore testing | Corrective | Quarterly | Chief Technology Officer | MM-R09, MM-R11, MM-R13 | NPS Act 2020: business continuity | – | DPPA 2019: security safeguards | 8.13 Information backup | 12.10.1 | PR.DS-11; RC.RP-03 | 🟡 Partially effective |
| **C23** | Incident response plan | Corrective | Annual | CISO | MM-R09 | NPS Regulations 2021: incident reporting to BoU | – | DPPA 2019: breach notification | 5.24 Incident management planning | 12.10 | RS.MA-01 | 🟢 Effective |
| **C24** | Data protection programme | Preventive | Annual | Data Protection Officer | MM-R10, MM-R13 | – | – | DPPA 2019 and Regulations 2021 | 5.34 Privacy and protection of PII | 3.2 | GV.OC-03 | 🟡 Partially effective |
| **C25** | Capacity monitoring, DR site and BCP testing | Corrective | Semi-annual | Chief Technology Officer | MM-R11, MM-R12 | NPS Act 2020: business continuity | – | – | 5.30 ICT readiness for business continuity | 12.10.1 | PR.IR-04; RC.RP-01 | 🟢 Effective |
| **C26** | Complaints handling with service levels | Corrective | Daily | Head of Customer Service | MM-R03, MM-R16 | BoU consumer protection guidelines: complaints handling | – | DPPA 2019: data subject rights | – | – | RS.MA-01 | 🟡 Partially effective |
| **C27** | Third-party risk management | Preventive | Annual | Head of Partnerships | MM-R12, MM-R13 | NPS Act 2020: outsourcing and risk management | – | DPPA 2019: processors and transfers | 5.19 to 5.22 Supplier security | 12.8 | GV.SC-05; GV.SC-07 | 🟡 Partially effective |
| **C28** | Daily trust account reconciliation | Detective | Daily | Chief Finance Officer | MM-R14 | NPS Act 2020: protection of e-money funds | – | – | – | – | DE.CM-01 | 🟢 Effective |
| **C29** | Reconciliation break escalation | Corrective | Per break | Chief Finance Officer | MM-R14 | NPS Act 2020: protection of e-money funds | – | – | – | – | RS.MA-01 | 🟢 Effective |
| **C30** | Credit scoring and affordability limits | Preventive | Per loan | Head of Digital Lending | MM-R15 | BoU consumer protection guidelines: responsible lending | – | DPPA 2019: lawful processing | – | – | GV.RM-02 | 🔴 Not effective |
| **C31** | Transparent pricing and fee disclosure | Preventive | Per transaction | Head of Compliance | MM-R15, MM-R16 | BoU consumer protection guidelines: disclosure | – | – | – | – | GV.OC-03 | 🟡 Partially effective |
| **C32** | Regulatory reporting calendar | Preventive | Monthly | Head of Compliance | MM-R17 | NPS Act 2020: reporting to BoU | AML Act: reporting to FIA | DPPA 2019: reporting to PDPO | 5.31 Legal and regulatory requirements | 12.4 | GV.OC-03 | 🟢 Effective |
| **C33** | Fraud model and rule governance | Detective | Quarterly | Head of Fraud | MM-R18 | NPS Act 2020: risk management | – | – | – | – | ID.IM-01 | 🔴 Not effective |

## Controls needing remediation

| ID | Control | Result | Remediation |
|---|---|---|---|
| C20 | Endpoint protection and patch management | 🔴 Not effective | Emergency patch cycle; patch SLA reporting to CISO weekly (due Feb 2027) |
| C30 | Credit scoring and affordability limits | 🔴 Not effective | Add credit bureau check and affordability cap (due Mar 2027) |
| C33 | Fraud model and rule governance | 🔴 Not effective | Quarterly tuning with independent validation sign-off (due Mar 2027) |

> **Fictional company.** Rwenzori Pay Ltd and all figures are invented for a portfolio. Uganda law references show the area of the law a control supports; confirm exact sections against the current official text before relying on them.

Full data: [control-matrix.csv](data/control-matrix.csv)
