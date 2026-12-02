---
type: "source"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "webpage"
title: "Security bulletins | Google Cloud VMware Engine"
author: ["Google Cloud"]
publisher: "Google Cloud"
link: "https://docs.cloud.google.com/vmware-engine/docs/security-bulletins"
updated: "2026-10-13"
report-number: "GCP-2025-011; GCP-2025-040"
license: "CC BY 4.0 (page content, except where noted)"
imported-from: "dot escher 2026-10-17/Security bulletins - Google Cloud VMware Engine.md"
---

# Security bulletins | Google Cloud VMware Engine

## Provenance
Escher draft checked against original GCP-2025-011 and GCP-2025-040 entries. Aggregate page last updated October 13, 2026; issued is omitted because entry publication dates differ. No console inspection or testing.

## Who is behind it
Google Cloud operates the service. These are operator reports of patching activity, not independent deployment measurements.

## Facts
- GCP-2025-011 is marked "Published: 2025-03-06" and reports clouds "either already patched or are in the process" of update (VMware Engine impact). Original March 2025 operator status; target 7.0u3s build 24534642 is stated equivalent to build 24585291. ^f1
- GCP-2025-040 is marked "Published: 2025-07-15" and similarly reports "already patched these vulnerabilities or are in the process" (Description). Original July 2025 status; targets are ESXi 7.0U3w or 8.0U3f or greater. ^f2
- The March entry describes dedicated, physically isolated bare-metal hosts and scopes the reported exposure to guests within the customer's private cloud (VMware Engine impact). Its phrase is "dedicated bare metal hosts". Original operator architecture/exposure claim, March 2025. ^f3

## Views
- Google directs customers to standard patch notifications and applicable mitigations. Its architecture claim and remediation status remain operator assertions, with no independent assurance supplied in these entries. ^v1

## Summary
These entries document provider-reported deployment activity beyond the release of vendor patches. Their wording covers both already patched and still-updating clouds, so neither entry is a completed-fleet statement. Dates label publication; target versions describe the expected patched state. The March entry also supplies an isolation-based account of exposure scope, which is useful context but is not an independent containment test.

## Key numbers
March 6 and July 15, 2025 bulletin publication dates; corresponding target builds/versions above (entry text).

## Methods and limits
No patched-host denominator, completed-fleet date, compromise-eradication assessment or independent retest. The October 2026 page update does not retrospectively turn the 2025 status wording into closure evidence.
