# Control assurance and evidence traceability

Source: [control register](evidence/G11-control-register.png), [test register](evidence/G12-control-testing-register.png), [evidence register](evidence/G13-evidence-register.png). Transcription of the lab workbook, not an independent audit.

| Control | Objective | NIST SP 800-53 reference | Related risk | Recorded test scope and result | Evidence ID |
|---|---|---|---|---|---|
| CTL-001 | Session locking | AC-11 | RSK-004 | Functional: session locked after inactivity; Pass | EVD-001 |
| CTL-002 | Password policy | IA-5 | RSK-004 | Configuration: policy baseline checked; Pass | EVD-002 |
| CTL-003 | Account lockout | AC-7 | RSK-004 | Configuration: 10 attempts, 15-minute lockout setting; Pass | EVD-003 |
| CTL-004 | Least privilege | AC-6 | RSK-004, RSK-005 | Functional: elevation denied; Pass | EVD-004 |
| CTL-005 | RBAC | AC-3 | RSK-002, RSK-005 | Functional: departmental restrictions enforced; Pass | EVD-005 |
| CTL-006 | Segregation of duties | AC-5 | RSK-002 | Functional: requester denied approval access; Pass | EVD-006 |
| CTL-007 | Security auditing | AU-2, AU-12 | RSK-002, RSK-005, RSK-006 | Functional: relevant activity recorded; Pass | EVD-007 |
| CTL-008 | Endpoint protection | SI-3 | RSK-003 | Configuration: Defender checked; Pass | EVD-008 |
| CTL-009 | Host firewall | SC-7 | RSK-003 | Configuration: firewall profiles checked; Pass | EVD-009 |
| CTL-010 | SMB encryption | SC-8 | Not directly mapped in workbook | Configuration: encryption setting checked; Pass | EVD-010 |
| CTL-011 | Backup and recovery | CP-9, CP-10 | RSK-001, RSK-003 | Functional: restore not demonstrated; Not Tested | Pending |
| CTL-012 | Centralized monitoring | AU-6 | RSK-006 | Functional: centralized monitoring not implemented; Not Tested | Pending |

The workbook records CTL-001–010 as Implemented; CTL-011–012 as Not Implemented. Functional tests are reported at a point in time, not proof of continuous effectiveness. Configuration review does not establish runtime enforcement.

## Evidence trail

| Reference | Source artifact recorded in workbook | Visible corroboration |
|---|---|---|
| EVD-001 | CLIENT01 GPResult + session-lock test screenshot | [GPResult summary](evidence/G04-client01-gpresult.png); actual lock event not displayed here |
| EVD-002 / 003 | DC01-PasswordPolicy.txt | [Nonempty export listed](evidence/G01-dc01-evidence-exports.png); settings not shown here |
| EVD-004 | LocalAdmins.csv + elevation test | [CLIENT01 export listed](evidence/G03-client01-evidence-folder.png); functional result not shown here |
| EVD-005 | GroupMemberships.csv + permission tests | [DC01 group export](evidence/G01-dc01-evidence-exports.png); see case study 03 for earlier configuration evidence |
| EVD-006 | SharePermissions.csv + access test | [FILE01 export](evidence/G05-file01-evidence-exports.png); denial output not shown here |
| EVD-007 | FILE01-AuditEvents.csv | [Nonempty 114,027-byte CSV listed](evidence/G05-file01-evidence-exports.png); individual event records not shown |
| EVD-008 | Defender.txt exports | [CLIENT01](evidence/G03-client01-evidence-folder.png) and [FILE01](evidence/G05-file01-evidence-exports.png) exports listed |
| EVD-009 | Firewall.txt exports | [Opened CLIENT01 domain profile](evidence/G02-client01-firewall-export.png): enabled, default inbound Block; full profile coverage not shown |
| EVD-010 | FILE01-Shares.csv | [Nonempty export listed](evidence/G05-file01-evidence-exports.png); encryption values not displayed |

The register records collection on December 24 and review status Reviewed for ten references; test register records December 28. The author is the lab operator, not an independent third-party reviewer. Underlying files were not supplied to this repository packaging step, so their contents and complete test outcomes cannot be independently revalidated.

## Reconciliation and review notes

- Case study 03 used a more granular screenshot-based assurance matrix with 14 checks and six reviewer observations. This case uses the original management workbook's 12 controls, 12 planned tests and two remediation findings. These are different scopes and denominators; the management pass rate does not close the case study 03 evidence qualifications.
- The testing register visibly places Pass/Not Tested in the Actual Result column and descriptive outcome in Test Status; the table above normalizes the wording. Check the underlying KPI formulas against the true status field before relying on them; a visible interim formula suggestion referenced the descriptive column.
- The test register shows EVD-10 where the evidence register uses EVD-010. Cross-reference normalized here, not silently changed in the original.
- The evidence register says Reviewed while an earlier control register capture says Pending Review. Confirm final reconciliation and preserve collection timestamps.
- A SHA-256 manifest is included for the published screenshot files only. An original source-export manifest is not demonstrated by these captures.
- Source-control mappings are illustrative; mapping a control reference is not proof of framework-wide implementation or compliance.
