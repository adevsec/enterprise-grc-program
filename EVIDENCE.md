# Evidence index

Selected original recording frames, cropped to the relevant application output. Source timecodes are from Premiere still filenames; they are not timestamps for a published edit. These are screenshots, not the underlying source exports or workbook.

| ID | Screenshot | Source still / timecode | What it shows |
|---|---|---|---|
| G01 | [dc01 evidence exports](evidence/G01-dc01-evidence-exports.png) | Still014 / 00:03:13:06 | DC01 export commands and four nonempty files: GPO report, group memberships, organizational units and password policy. Contents not displayed. |
| G02 | [client01 firewall export](evidence/G02-client01-firewall-export.png) | Still015 / 00:04:10:01 | Opened CLIENT01 firewall export; domain profile enabled, inbound Block and outbound Allow; allowed/blocked logging disabled in visible profile. Other profiles not fully visible. |
| G03 | [client01 evidence folder](evidence/G03-client01-evidence-folder.png) | Still016 / 00:05:40:28 | CLIENT01 Defender, firewall, GPResult and LocalAdmins exports listed. |
| G04 | [client01 gpresult](evidence/G04-client01-gpresult.png) | Still017 / 00:07:45:29 | GPResult summary shows domain membership, workstation OU and successful policy components; individual settings not expanded. |
| G05 | [file01 evidence exports](evidence/G05-file01-evidence-exports.png) | Still018 / 00:11:10:16 | FILE01 exports listed, including a nonempty 114027-byte audit CSV and share/NTFS configuration extracts. Query targets 5145, 4663 and 4656; individual records are not displayed. |
| G06 | [file server service discovery](evidence/G06-file-server-service-discovery.png) | Still019 / 00:12:18:22 | Installed Windows features include File Server and Defender; supports asset and service discovery. |
| G07 | [asset inventory](evidence/G07-asset-inventory.png) | Still024 / 00:32:34:23 | Asset IDs, hosts, addresses, business functions, owners and criticality for the three lab machines. |
| G08 | [asset verification](evidence/G08-asset-verification.png) | Still038 / 02:20:10:01 | The inventory has three Registered and Verified rows; operational status still says Confirm actual status. |
| G09 | [data classification](evidence/G09-data-classification.png) | Still026 / 01:15:45:29 | Seven data assets classified with owners, CIA ratings and business criticality. |
| G10 | [inherent risk register](evidence/G10-inherent-risk-register.png) | Still028 / 01:24:40:03 | Six risk scenarios with business impact, ownership and initial likelihood and impact. |
| G11 | [control register](evidence/G11-control-register.png) | Still031 / 01:57:48:29 | Twelve security controls, NIST SP 800-53 references, implementation status and evidence references. |
| G12 | [control testing register](evidence/G12-control-testing-register.png) | Still035 / 02:09:44:29 | Twelve test entries, ten recorded Pass and two Not Tested. Result/status headings appear transposed; EVD-10 is shorthand/typo for EVD-010. |
| G13 | [evidence register](evidence/G13-evidence-register.png) | Still036 / 02:10:07:21 | Ten evidence IDs, source systems, filenames, collection dates and Reviewed status in the workbook. |
| G14 | [residual risk register](evidence/G14-residual-risk-register.png) | Still037 / 02:10:53:04 | Residual likelihood, impact, rating and open status for six risks. |
| G15 | [executive summary](evidence/G15-executive-summary.png) | Still040 / 03:33:50:29 | December 28 executive report: coverage, pass rate, remediation status, estimated financial exposure and decision support. |
| G16 | [management recommendations](evidence/G16-management-recommendations.png) | Still042 / 03:30:49:04 | Executive assessment, financial assumptions and recommended actions; open findings and deadlines shown. |

## Integrity and scope

The SHA-256 manifest covers the published cropped PNGs, not the original video or internal lab exports. File generation is visible in G01, G03 and G05; raw contents are not included. G02/G04 show portions opened in the lab. No original export hash manifest is demonstrated in the supplied frames. No independent reviewer or external audit is claimed.

See [control assurance](CONTROL-ASSURANCE.md) for the distinction between the management workbook and evidence corroboration.
