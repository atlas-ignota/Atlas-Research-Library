---
type: "source"
kind: "report"
title: "Lights Out: The server in your server, exposed and disclosed"
author: ["Beardsley, Tod"]
publisher: "runZero"
link: "https://www.runzero.com/blog/lights-out-exposed/"
edition: "HTML updated October 13, 2026, 9:00 a.m. EDT; separately dated advisories"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Revoking and stopping AI agent workloads"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Lights Out: The server in your server, exposed and disclosed

**Provenance.** Imported from Escher’s dot draft (Lights Out - Fault-Specific Management Recovery Boundaries.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://www.runzero.com/blog/lights-out-exposed/); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Tod Beardsley reports runZero research; runZero sells exposure-management tools.

## Facts

- HPE "availability flaws" are distinguished from administrative takeover (October 13 update). As of 2026-10-15; original source account/analysis. ^f1
- Corroboration: reported firmware 2.30 retained IPMI during HTTPS loss; management recovery is reported at "about 30 seconds" without host power-cycling ([CVE-2026-65209](https://www.runzero.com/advisories/hpe-ilo-redfish-nested-json-dos-cve-2026-65209/), Attacker value). As of 2026-10-15; original source account/analysis. ^f2
- Corroboration: another fault on firmware 2.30 stopped HTTPS, IPMI and SSH; the management processor required being "hard power-cycled" ([CVE-2026-65207](https://www.runzero.com/advisories/hpe-ilo-truncated-json-unicode-escape-dos-cve-2026-65207/), Technical details/Attacker value). As of 2026-10-15; original source account/analysis. ^f3
- Vendor context: [HPE bulletin](https://support.hpe.com/hpesc/public/docDisplay?docId=hpesbhf05170en_us&docLocale=en_US) lists iLO 5 v3.22, iLO 6 v1.79 and iLO 7 v1.25.01 or later as fixes ("RESOLUTION"); it does not cover iLO 4. As of 2026-10-15; original source account/analysis. ^f4

## Views

Beardsley recommends management-network separation (October 13 update). The fault-specific outcomes support checking recovery dependencies, not claiming universally reliable external shutdown. ^v1

## Summary

runZero distinguishes HPE management-service denial of service from administrator takeover and reports sharply different recovery paths across two faults. In one firmware 2.30 test, management HTTPS recovery remained possible through IPMI; another fault also disabled IPMI and SSH, illustrating why management-plane recovery must be assessed per failure rather than assumed from an external controller.

## Key numbers

About 30 s management recovery in the stated firmware 2.30 fault (CVE-2026-65209; f2); the second fault required a management-processor power cycle (f3).

## Methods and limits

Researcher tests, not independent replication. Management-network reachability is required. No reported patch retest, recovery-time distribution, host-availability measurement or current fleet-exposure estimate.
