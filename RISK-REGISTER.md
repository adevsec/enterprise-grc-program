# Risk register and scoring methodology

Source: [inherent register](evidence/G10-inherent-risk-register.png), [residual register](evidence/G14-residual-risk-register.png). This is a normalized transcription of the visible workbook entries.

## Method

Likelihood and impact are each assessed on an illustrative ordinal scale from 1 to 4. Risk score = likelihood × impact. Rating thresholds: 12–16 Critical, 8–11 High, 4–7 Medium, 1–3 Low. Scores represent relative prioritization, not incident probabilities or monetary values. Inherent risk is assessed before controls; residual risk reflects judgment about existing controls and unresolved gaps.

| ID | Scenario | Asset | Owner | Inherent L×I / rating | Residual L×I / rating | Existing controls / gaps |
|---|---|---|---|---|---|---|
| RSK-001 | Domain controller outage | AST-001 | IT Director | 3×4 = 12 Critical | 3×4 = 12 Critical | No redundancy established |
| RSK-002 | Unauthorized payment approval / fraud | AST-003 | Finance Director | 3×4 = 12 Critical | 2×4 = 8 High | RBAC and segregation of duties |
| RSK-003 | Ransomware infection | AST-003 | IT Director | 4×4 = 16 Critical | 3×4 = 12 Critical | Defender and restricted file access |
| RSK-004 | Employee account compromise | AST-002 | IT Director | 3×3 = 9 High | 2×3 = 6 Medium | Password policy, account lockout, least privilege |
| RSK-005 | HR records exposure | AST-003 | HR Director | 3×3 = 9 High | 2×3 = 6 Medium | NTFS and SMB access controls |
| RSK-006 | Undetected suspicious activity | AST-003 | Security Manager | 3×3 = 9 High | 3×3 = 9 High | Advanced Windows auditing; centralized monitoring absent |

All six risks are **Open** in the residual snapshot. Initial ratings: 3 Critical, 3 High. Residual ratings: 2 Critical, 2 High, 2 Medium.

## Management interpretation

- Residual domain controller and ransomware risks remain Critical; backup validation alone does not resolve single-controller availability risk.
- Local logging is useful but does not replace centralized event collection and detection.
- Risk reductions are judgment-based illustrative estimates, not measured changes in incident frequency.
- Proposed treatment: prioritize continuity/recovery and centralized monitoring, assess redundancy separately, document risk acceptance authority, and reassess residual risks after remediation has been independently validated.
