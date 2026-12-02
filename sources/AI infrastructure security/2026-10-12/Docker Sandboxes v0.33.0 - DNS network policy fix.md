---
type: source
kind: report
title: "Docker Sandboxes v0.33.0"
author: ["Docker"]
issued: 2026-06-17
publisher: "Docker GitHub releases"
link: "https://github.com/docker/sbx-releases/releases/tag/v0.33.0"
report-number: "CVE-2026-12039; CVE-2026-12539"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Docker Sandboxes v0.33.0

**Provenance.** Official release and linked [DNS advisory](https://github.com/advisories/GHSA-4crj-qc6g-g3xj); one release work, with advisory as supporting record.

**Who is behind it.** Vendor remediation announcement; public release notes, not an independent test report.

## Facts

- "Sandbox DNS lookups are now gated on the network policy" (Networking & Proxy). As of June 17, 2026; original fix claim for CVE-2026-12039. Loopback names are exempt. ^f1
- "Outgoing ICMP from sandboxes is now blocked across daemon restarts." (same section). Original June 17, 2026 fix claim for CVE-2026-12539. ^f2

## Views

- Docker describes these changes as improved network isolation; no measured residual-channel bound. ^v1
