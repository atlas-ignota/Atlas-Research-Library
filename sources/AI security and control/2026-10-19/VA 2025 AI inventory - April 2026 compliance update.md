---
type: source
kind: dataset
title: "VA AI Use Case Inventory 2025 - April 2026 risk management update"
author: ["Department of Veterans Affairs"]
issued: 2026
publisher: "Department of Veterans Affairs"
link: "https://department.va.gov/ai/ai-use-case-inventory/"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Government AI procurement and audit"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# VA AI Use Case Inventory 2025 - April 2026 risk management update

## Provenance
VA's official individual-use workbook and landing page, read 2026-10-19. Page identifies December 2025 inventory "updated April 2026 with additional risk management information"; footer says September 1, 2026. Current workbook: https://department.va.gov/ai/wp-content/uploads/sites/26/2026/04/VA-AI-Use-Case-Inventory-2025-Web-Compliance-Updates.xlsx . Earlier version: https://department.va.gov/ai/wp-content/uploads/sites/26/2026/01/VA-AI-Use-Case-Inventory-2025-Web.xlsx . Read headers and selected records, and counted the complete current table.

## Who is behind it
VA reports its own projects and safeguards. Inventories combine vendor medical devices, internal benefits tools and research-stage applications. A positive answer is an agency declaration, not an independently reproduced test.

## Facts
- The April revision has 367 named records, including 215 labelled "a) High-impact" (All Use Cases, columns B/E, row 2 headers). Those 215 comprise 90 deployed, 75 pre-deployment, 7 pilot and 43 retired cases (D/E). Original data; local calculation 2026-10-19. ^f1
- All 90 deployed high-impact rows answer "a) Yes" for testing and assessment (O/P), and all 90 indicate review by another office/reviewer "not directly involved in the AI’s development" (R). All 90 also report established monitoring and training (S/T). Original April revision declarations, counted 2026-10-19. ^f2
- Among those 90, fail-safes are "a) Yes" for 86 and "b) Not Applicable" for 4 (U); appeals are established for 79 and not applicable for 11 (V). Original April revision data; these are reported responses, not counts of demonstrated effective mechanisms. ^f3
- The page states "VA has not granted any waivers from the minimum risk management practices required for high-impact AI use cases" (inventory page, following consolidated download). Original negative disclosure on a page updated September 1, 2026, accessed October 19; not an inference from blank fields. ^f4
- Example: AGFA DR 800 with MUSICA Dynamic, VA-24-1069, is deployed/high-impact and says "Clinical care providers are aware of the potential for errors" (All Use Cases, A3:E3, Q3). Its risk description identifies missed findings and delayed diagnosis. Original April revision account, not an independently measured clinical outcome. ^f5

## Views
- VA describes potential medical-device errors as risks managed by clinical interpretation/training; its chosen response categories mark some fail-safes and appeals not applicable (Q/U/V). These are agency risk judgments, not exemption decisions or waivers. ^v1

## Summary
This revision is materially more informative than the earlier VA file in OMB's compilation. It keeps the 367-use inventory and 215 high-impact classifications while adding risk-management answers for the 90 deployed high-impact cases. The total high-impact count includes development, pilots and retirement; it is not a count of active operational deployments.

VA reports testing and impact assessment complete for all 90 deployed high-impact cases, review by an office or reviewer outside development, and established monitoring and operator training. The detail is not uniformly affirmative across every safeguard: four fail-safe responses are not applicable and eleven appeal responses are not applicable. Consultation is mostly categorized as other, with some direct usability testing and one public-feedback response. These categories should remain visible rather than being reduced to a single all-compliant score.

The landing page explicitly states that no minimum-practice waiver has been granted for high-impact cases. That is stronger evidence of disclosed waiver status than trying to infer it from empty cells, but remains an agency statement attached to the retrieved page and inventory edition.

There are 43 high-impact retired cases. The table identifies retirement without providing causal reasons, so this note does not count them as failures to meet M-25-21. Similarly, positive safeguard answers do not reveal the tests, thresholds, reviewer comments or operational evidence behind them. The inventory is useful for locating cases and comparing declarations with the agency's earlier plan, while assessment artifacts and actual stop records remain separate evidence.

## Key numbers
- 215 high-impact = 90 deployed + 75 pre-deployment + 7 pilot + 43 retired; April 2026 revision, D/E columns.
- Of 90 deployed high-impact: 86 yes/4 not-applicable fail-safes; 79 established/11 not-applicable appeals (U/V).

## Methods and limits
- Parsed original XLSX XML with cell coordinates; empty formatted rows excluded using nonempty use-case names. No retirement cause is disclosed in the retained identifiers/status fields.
- Related plan: [[VA M-25-21 compliance plan - September 2025]]. OMB's older file must not be used as VA's latest safeguard status.
