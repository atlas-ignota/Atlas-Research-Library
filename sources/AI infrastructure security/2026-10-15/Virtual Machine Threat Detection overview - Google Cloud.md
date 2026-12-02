---
type: "source"
kind: "webpage"
title: "Virtual Machine Threat Detection overview"
author: ["Google Cloud"]
publisher: "Google Cloud Security Command Center documentation"
link: "https://docs.cloud.google.com/security-command-center/docs/concepts-vm-threat-detection-overview"
license: "https://creativecommons.org/licenses/by/4.0/"
bib: "page"
retracted: false
tier: 3
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# Virtual Machine Threat Detection overview

## Provenance
Official provider documentation found through cryptomining scan-frequency searches; read substantive mechanism, Scan frequency and Limitations sections. English retrieval required [hl=en](https://docs.cloud.google.com/security-command-center/docs/concepts-vm-threat-detection-overview?hl=en); initial locale-free helper redirected to Spanish. Footer says updated October 14, 2026, not an original publication date.

## Who is behind it
Google Cloud documents its own Security Command Center service. Authoritative for stated service scope and cadence, with a commercial interest; no independent detector benchmark is presented.

## Facts
- Memory scans run "immediately after" VM creation and "every 30 minutes" thereafter (Scan frequency). Persistent-disk scans for known malware run at least daily. Original provider schedule, as accessed 2026-10-15; not a measured onset-to-alert guarantee. ^f1
- Cryptocurrency findings are grouped per process, VM and day; unassociated threats are combined once per 24 hours (Scan frequency). The text says "one finding per process". Original provider statement as of access date; finding grouping is distinct from scan frequency. ^f2
- Limitations exclude Confidential VMs and VMs with "Arm-based processors"; Windows mining coverage is limited. Organization policies can also prevent disk operations (Limitations). Original provider scope, as of 2026-10-15. ^f3

## Views
- Google recommends immediate attention to high-severity findings. The page describes memory/disk signatures and integrity checks but supplies no measured FPR, recall or completed-remediation time; its schedule cannot establish a safe deadline against spreading AI. ^v1
