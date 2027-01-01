# Executive cybersecurity risk report

**Reporting date:** December 28, 2026 · **Prepared by:** Alexander Amarante  
Simulated organization CORP. Source: [executive summary](evidence/G15-executive-summary.png) and [management recommendations](evidence/G16-management-recommendations.png).

## Management performance indicators

| KPI | Definition | Recorded value | Target | Status |
|---|---|---:|---:|---|
| Asset registration coverage | Registered / known in-scope assets | 3/3 = 100% | 100% | Target met |
| Asset verification coverage | Registered and verified / known in-scope assets | 3/3 = 100% | 100% | Target met |
| Control implementation coverage | Implemented / identified controls | 10/12 = 83.33% | 100% | Below target |
| Control testing coverage | Completed tests / planned tests | 10/12 = 83.33% | 100% | Below target |
| Executed test pass rate | Passed / completed tests | 10/10 = 100% | 100% | Target met |
| Remediation closure rate | Closed / total tracked findings | 0/2 = 0% | 100% | Below target |

The original dashboard displays rounded percentages. Definitions above are normalized by the recorded counts; original formulas cannot be inspected without the workbook. A 100% pass rate applies only to the ten recorded completed tests, not all twelve controls or all security risks. Where a denominator is empty, report N/A rather than implying zero performance. Maintain the known asset scope independently of the inventory so registration coverage does not become self-referential.

## Remediation and accountability

| Finding | Risk priority | Accountable owner (simulated) | Required action | Target date | Status at report |
|---|---|---|---|---|---|
| Backup and recovery | High | IT Infrastructure | Implement and validate backup restoration | January 11, 2027 | Open |
| Centralized monitoring | High | Security Operations | Implement centralized event collection | January 27, 2027 | Open |

Recommended closure criteria (proposed): retain a successful restoration test and recovery-time evidence for the first finding; demonstrate ingestion and detection of a representative event for the second. Have a reviewer independent of the implementer validate evidence, record closure, then update associated residual risk. Dates are historical planned deadlines in the simulation, not evidence of subsequent closure.

## Illustrative ransomware financial risk model

| Metric | Amount |
|---|---:|
| Assumed loss per ransomware incident | $182,000 |
| Inherent annual loss exposure | $54,600 |
| Projected residual annual loss exposure | $18,200 |
| Estimated annual risk reduction | $36,400 |
| Proposed annual security expenditure | $15,000 |
| Estimated net annual financial benefit | $21,400 |
| Projected return on security investment (ROSI) | 142.67% |

Arithmetic inferred from the displayed values (the source workbook financial-input sheet was not supplied):

- Annual loss exposure = assumed loss per incident × annualized expected incident frequency. The displayed figures imply 0.30 and 0.10 incidents/year respectively if loss severity is unchanged.
- Risk reduction = $54,600 − $18,200 = $36,400.
- Net benefit = $36,400 − $15,000 = $21,400.
- ROSI = net benefit / proposed cost = 142.67%.
- Projected exposure reduction = $36,400 / $54,600 = 66.67%.

These are hypothetical assumptions and projections from a simulated business case, not actual incident data, realized savings, calibrated probability estimates or a guaranteed return. The ordinal risk register is separate from this financial model; its 1–4 scores cannot be substituted for incident probabilities.

## Management recommendation

Prioritize the two high-risk control deficiencies, evaluate the proposed annual security expenditure using validated assumptions and alternatives, and require independent evidence validation before closing findings. Address the continuing critical domain-controller outage exposure separately through an appropriate continuity/redundancy assessment. No expenditure approval, risk acceptance or completed remediation is claimed.
