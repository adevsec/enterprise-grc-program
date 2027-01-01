# Asset governance and data classification

Source: [asset register](evidence/G07-asset-inventory.png), [verification status](evidence/G08-asset-verification.png), [data register](evidence/G09-data-classification.png), [file-server discovery](evidence/G06-file-server-service-discovery.png).

## Known in-scope systems

| Asset ID | Host / IP | Business function | Asset owner | Criticality | Classification |
|---|---|---|---|---|---|
| AST-001 | DC01 / 10.10.50.10 | Authentication and DNS | IT Director | Critical | Restricted |
| AST-002 | CLIENT01 / 10.10.50.20 | Employee productivity | Operations Manager | Medium | Internal |
| AST-003 | FILE01 / 10.10.50.30 | Departmental file storage | IT Director | High | Confidential |

All three rows are recorded as Registered and Verified. The organization, owners and data classifications are simulated. The visible operational status field still contains “Confirm actual status”; final operational status is not established by the registration KPI. The known scope is three systems; it is not a discovery completeness measurement for a wider network.

## Data register

| ID | Data asset | Host | Owner | Classification | C | I | A | Impact | Criticality |
|---|---|---|---|---|---:|---:|---:|---:|---|
| DAT-001 | Domain identities | DC01 | IT Director | Restricted | 4 | 4 | 4 | 4 | Critical |
| DAT-002 | Finance requests | FILE01 | Finance Director | Confidential | 3 | 3 | 2 | 3 | High |
| DAT-003 | Finance approvals | FILE01 | Finance Director | Confidential | 3 | 3 | 3 | 3 | High |
| DAT-004 | Employee records | FILE01 | HR Director | Restricted | 3 | 3 | 2 | 3 | High |
| DAT-005 | IT documentation | FILE01 | IT Director | Confidential | 3 | 3 | 2 | 3 | High |
| DAT-006 | GRC documentation | FILE01 | Risk Manager | Confidential | 3 | 3 | 2 | 3 | High |
| DAT-007 | Employee working documents | CLIENT01 | Operations Manager | Internal | 2 | 2 | 2 | 2 | Medium |

CIA = confidentiality, integrity, availability. The visible impact scores match the maximum of the three CIA ratings; the source workbook formula is not available to verify. Classification describes handling sensitivity; impact/criticality describes business consequence. The file server's asset-level classification does not supersede the stricter classification for employee records stored on it.
