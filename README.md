# Enterprise Governance, Risk Management & Executive Reporting

**Case Study 04 | Enterprise Cybersecurity, Governance & AI Assurance Program**

Alexander Amarante · Independent simulated enterprise lab · December 2026

## Executive Summary

Developed an enterprise governance and risk management workstream within a three-system Windows enterprise environment, translating technical security controls, infrastructure inventories and audit evidence into actionable management reporting.

**Business objective:** Establish visibility into enterprise risk exposure, control effectiveness, organizational accountability and security investment priorities.

## Management Reporting Snapshot

December 28, 2026

| Performance Indicator | Reported Result |
|---|---:|
| In-scope systems registered and verified | 3/3 (100%) |
| Data assets classified | 7 |
| Risk scenarios assessed | 6 |
| Security controls mapped | 12 |
| Controls implemented | 10/12 (83.33%) |
| Control testing coverage | 10/12 (83.33%) |
| Recorded pass rate of completed tests | 10/10 (100%) |
| Open high-priority remediation findings | 2 |
| Remediation closure | 0/2 (0%) |

These metrics represent recorded results from the simulated enterprise management workbook, not an independent assurance opinion.

![Executive Cybersecurity Risk Report](G15-executive-summary.png)

## Governance Operating Model

```mermaid
flowchart TD
    A["Asset Discovery & Classification"] --> B["Inherent Risk Assessment"]
    B --> C["Control Mapping & Implementation"]
    C --> D["Control Testing & Evidence Collection"]
    D --> E["Residual Risk Assessment"]
    E --> F["Remediation Planning & Accountability"]
    F --> G["Financial Risk Modeling"]
    G --> H["Executive Reporting & Recommendations"]
    H -.-> I["Proposed Remediation Validation & Risk Reassessment"]
```

## 1. Asset Governance & Data Classification

Established an enterprise asset inventory covering:

- DC01 — Authentication and DNS
- CLIENT01 — Employee productivity
- FILE01 — Departmental file storage

Assigned business functions, fictional organizational owners, technical custodians and asset criticality. Classified seven data assets according to confidentiality, integrity and availability requirements.

![Enterprise Asset Inventory](G07-asset-inventory.png)

**Supporting documentation:**

- [Asset Governance](ASSET-GOVERNANCE.md)
- [Data Classification Register](G09-data-classification.png)

## 2. Enterprise Risk Assessment

Assessed six risk scenarios using a 4×4 likelihood-impact matrix.

| Residual Risk Classification | Count |
|---|---:|
| Critical | 2 |
| High | 2 |
| Medium | 2 |
| Total Open Risks | 6 |

Risk scenarios included ransomware, domain controller outages, financial fraud, undetected activity, account compromise and unauthorized HR data exposure.

![Residual Risk Register](G14-residual-risk-register.png)

**Supporting documentation:**

- [Risk Register and Methodology](RISK-REGISTER.md)
- [Inherent Risk Register](G10-inherent-risk-register.png)

## 3. Control Assurance & Audit Evidence

Mapped twelve security controls to NIST SP 800-53 references, documented testing procedures and established evidence traceability.

- 12 security controls mapped
- 10 controls implemented
- 10 control tests completed
- 10 evidence references indexed

![Security Control Testing Register](G12-control-testing-register.png)

Technical evidence was collected through PowerShell exports across DC01, CLIENT01 and FILE01.

![FILE01 Evidence Collection](G05-file01-evidence-exports.png)

The completed tests recorded passing results in the management workbook. Available evidence demonstrates selected configurations and evidence collection activities but does not establish independent assurance or formal NIST compliance.

**Supporting documentation:**

- [Control Assurance](CONTROL-ASSURANCE.md)
- [Security Control Register](G11-control-register.png)
- [Evidence Register](G13-evidence-register.png)
- [Evidence Index](EVIDENCE.md)

## 4. Financial Risk Modeling

Developed an illustrative ransomware financial risk scenario to demonstrate how security investments can be evaluated against projected loss exposure.

| Financial Risk Indicator | Estimated Value |
|---|---:|
| Inherent annual loss exposure | $54,600 |
| Projected residual annual loss exposure | $18,200 |
| Projected annual risk reduction | $36,400 |
| Proposed annual security expenditure | $15,000 |
| Projected net annual benefit | $21,400 |
| Projected return on security investment | 142.67% |

These figures are hypothetical estimates based on simulation assumptions and do not represent realized financial savings.

## 5. Management Recommendations

Identified two high-priority remediation findings:

- Backup restoration validation
- Centralized security monitoring

Assigned role-based accountability and remediation target dates, with independent validation proposed before closure.

![Management Recommendations](G16-management-recommendations.png)

[Executive Reporting, KPI Definitions & Financial Assumptions](EXECUTIVE-REPORT.md)

## Project Deliverables

| Deliverable | Documentation |
|---|---|
| Asset governance and classification | [Asset Governance](ASSET-GOVERNANCE.md) |
| Enterprise risk assessment | [Risk Register](RISK-REGISTER.md) |
| Control mapping and assurance | [Control Assurance](CONTROL-ASSURANCE.md) |
| Audit evidence and traceability | [Evidence Index](EVIDENCE.md) |
| Executive reporting and remediation | [Executive Report](EXECUTIVE-REPORT.md) |
| AI-assisted methodology and limitations | [AI Methodology](AI-METHODOLOGY.md) |

## Portfolio Alignment

This project demonstrates capabilities in:

- Security Governance
- Enterprise Risk Management
- Security Control Assurance
- Audit Evidence Management
- Quantitative Risk Analysis
- Executive Security Reporting

This project is one workstream of an integrated independent enterprise simulation, not an engagement with an external client. All organizational roles and financial scenarios are simulated.

The original spreadsheet and raw evidence exports are not included. Supporting screenshots document the management workbook and selected technical outputs.

**Implementation Walkthrough:** Part 3 — Governance, Risk Management & Reporting. Video link to be added once published.
