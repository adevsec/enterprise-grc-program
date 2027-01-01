# Enterprise Governance, Risk Management & Executive Reporting

**Case study 04 | Enterprise Cybersecurity, Governance & AI Assurance Program**  
Alexander Amarante · Independent simulated enterprise lab · December 2026

## Executive summary

I developed a governance and risk reporting workstream for a three-system Windows enterprise environment. Building on the architecture, identity and control-assurance projects, I translated infrastructure inventory, security configuration and audit evidence into a management-level view of exposure, control implementation, test coverage, accountability and remediation.

**Business objective:** enable management to understand which assets support critical business processes, which risks remain after existing controls, and where additional security expenditure may be justified.

### Management reporting snapshot — December 28, 2026

| Indicator | Reported result |
|---|---:|
| Known in-scope systems registered and verified | 3/3 (100%) |
| Data assets classified | 7 |
| Risks identified | 6 |
| Security controls mapped | 12 |
| Controls implemented | 10/12 (83.33%) |
| Control tests completed | 10/12 (83.33%) |
| Recorded pass rate of completed tests | 10/10 (100%) |
| High-priority remediation findings open | 2 |
| Remediation closure | 0/2 (0%) |

These are the lab management workbook's recorded results, not an independent assurance opinion. Configuration checks and functional tests are distinguished in [control assurance](CONTROL-ASSURANCE.md). The original spreadsheet and raw evidence exports are not included; screenshots document the workbook and selected technical outputs.

![Executive cybersecurity risk report](evidence/G15-executive-summary.png)

## Governance operating model

```mermaid
flowchart TD
  A["Discover systems and business services"] --> B["Assign ownership and classify data"]
  B --> C["Assess inherent risk"]
  C --> D["Map risk to security controls"]
  D --> E["Collect evidence and assess controls"]
  E --> F["Assess residual risk"]
  F --> G["Assign findings, owners and deadlines"]
  G --> H["Quantify a financial risk scenario"]
  H --> I["Report KPIs and management recommendations"]
  I --> J["Proposed: validate remediation and refresh risk"]
```

### 1. Asset governance and data classification

Registered DC01 (authentication/DNS), CLIENT01 (employee productivity) and FILE01 (departmental file storage). Assigned business functions, fictional organizational owners, technical custodians and criticality. Classified seven data assets using confidentiality, integrity and availability ratings.

[Asset inventory and data classification](ASSET-GOVERNANCE.md) · [Asset inventory screenshot](evidence/G07-asset-inventory.png) · [Data register](evidence/G09-data-classification.png)

### 2. Enterprise risk assessment

Assessed six risk scenarios using a 4×4 likelihood-impact matrix. The residual assessment identifies two critical risks (domain controller outage and ransomware), two high risks (financial fraud and undetected activity), and two medium risks (account compromise and HR data exposure). All six remain open at the recorded snapshot.

[Risk register and methodology](RISK-REGISTER.md) · [Residual risk screenshot](evidence/G14-residual-risk-register.png)

### 3. Control assurance and audit evidence

Mapped twelve security controls to NIST SP 800-53 references, documented test procedures, and indexed ten evidence references. PowerShell exports across DC01, CLIENT01 and FILE01 support the evidence-collection process.

![FILE01 evidence collection](evidence/G05-file01-evidence-exports.png)

The management workbook shows ten completed tests with recorded passes. The supplied evidence demonstrates export creation and selected configurations but does not expose all raw records or end-to-end outcomes. No claim of NIST compliance or certification is made.

[Control assurance and evidence traceability](CONTROL-ASSURANCE.md) · [Evidence index](EVIDENCE.md)

### 4. Prioritized remediation and executive risk reporting

The workbook retains two high-priority gaps: backup restoration validation and centralized monitoring. Assigned role-based owners and target dates, and proposed independent validation before closure.

The illustrative ransomware financial model estimates a reduction in annual loss exposure from $54,600 to $18,200 under assumed incident frequencies, with proposed annual security expenditure of $15,000 and projected net benefit of $21,400 (142.67% ROSI). These are hypothetical projections, not actual realized savings.

[Executive reporting, KPI definitions and financial assumptions](EXECUTIVE-REPORT.md)

## Deliverables

- [Asset governance and data inventory](ASSET-GOVERNANCE.md)
- [Risk register and scoring methodology](RISK-REGISTER.md)
- [Control register, testing and evidence traceability](CONTROL-ASSURANCE.md)
- [Executive report and remediation plan](EXECUTIVE-REPORT.md)
- [Indexed screenshot evidence](EVIDENCE.md)
- [AI-assisted methodology and limitations](AI-METHODOLOGY.md)

## Portfolio alignment

This project demonstrates hands-on GRC engineering, risk assessment, control mapping, audit evidence management, remediation tracking, quantitative decision support and executive communication. It is intended for cybersecurity risk management, security governance, senior GRC and security assurance roles. It is one workstream of a shared independent lab, not an engagement with an external client.

**Implementation walkthrough:** Part 3 — Governance, Risk Management & Reporting. Video link to be added once published.
