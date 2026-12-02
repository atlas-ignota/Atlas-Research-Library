---
type: "source"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "webpage"
title: "Known issues: Azure VMware Solution"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/azure-vmware/azure-vmware-solution-known-issues"
updated: "2026-09-14"
imported-from: "dot escher 2026-10-17/Known issues - Azure VMware Solution.md"
---

# Known issues: Azure VMware Solution

## Provenance
Escher draft checked against original operator documentation and both advisory rows in the HTML table, including column alignment. Initial publication date is not established; the page's September 14, 2026 update is not used as issued. No fleet inspection.

## Who is behind it
Microsoft operates Azure VMware Solution. This is an operator status report, with no independent patch-uptake measurement.

## Facts
- The VMSA-2025-0004 row gives discovery "March 2025" and adjusted environmental score 9.4 (Issue/Date discovered/Workaround columns). Original operator assessment, page updated September 2026. ^f1
- Its Date resolved cell says "March 2025 - Resolved in ESXi 8.0_U2d" (same row). Original operator resolution label, retrieved October 17, 2026; no precise day or completed-host denominator. ^f2
- The VMSA-2025-0013 row gives discovery "July 15, 2025" and adjusted environmental score 9.3 (corresponding columns). Original operator assessment, page updated September 2026. ^f3
- Its Date resolved cell says "July 29, 2025 - Resolved in ESXi 8.0_U3f" (same row). Original operator resolution label, retrieved October 17, 2026; not an independently verified fleet-completion endpoint. ^f4

## Views
- Microsoft advises precautions when granting guest-VM administrator access pending updates (Workaround cells). This is vendor mitigation advice, not evidence of its effectiveness or residual compromise. ^v1

## Summary
The page links service-specific severity assessments to version-associated resolution labels. The table separates discovery and resolution dates, which should remain separate records. It does not disclose host counts, rollout completion criteria or an independent retest. The July entries therefore cannot be converted into a fourteen-day measured fleet-remediation result.

## Key numbers
Environmental scores 9.4 and 9.3; July discovery and resolution labels July 15/29, 2025 (named rows). Scores are Microsoft environmental assessments, not unchanged vendor base scores.

## Methods and limits
Live documentation snapshot; both rows retain precaution language. A resolved label does not establish every host's installation or eradication of pre-existing compromise.
