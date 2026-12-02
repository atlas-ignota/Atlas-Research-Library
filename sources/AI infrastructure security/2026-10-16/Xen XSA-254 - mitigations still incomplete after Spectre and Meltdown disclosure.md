---
type: "source"
kind: "webpage"
title: "Xen Security Advisory 254: Information leak via side effects of speculative execution"
author: ["Xen.org security team"]
issued: "2018-01-12"
publisher: "Xen Project / oss-security"
link: "https://www.openwall.com/lists/oss-security/2018/01/12/2"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
report-number: "XSA-254, version 5"
status: "unreviewed"
standing: "noncanonical"
---

# Xen Security Advisory 254: Information leak via side effects of speculative execution

**Provenance.** Read the signed January 12 advisory, version 5, archived by oss-security; this is not its initial January 3 version.

**Who is behind it.** Xen's own security team reports its mitigation status. Public technical advisory, not a deployment audit.

## Facts
- Public disclosure was "originally scheduled" for January 9 and accelerated when an issue became public (Note on timing). As of January 12, 2018; original process account. ^f1
- The advisory still said "There is no available resolution for SP1" and SP2 patches were not yet available (Resolution). Original status for Xen; do not generalize to every cloud provider's private mitigation. ^f2
- Its PV shim could protect hosts but "leaves the guest vulnerable" even with a KPTI-patched guest (Updates; Mitigation). Original limitation, not evidence of deployed shim coverage. ^f3

## Views
- The team planned an eventual timeline/process review and public development of remaining fixes (Note on lack of embargo; Resolution). No protection-rate estimate. ^v1
