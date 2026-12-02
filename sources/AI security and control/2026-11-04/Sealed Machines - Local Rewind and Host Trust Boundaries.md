---
type: "source"
kind: "report"
title: "Sealed Machines for Autonomous Agents"
author: ["kosa8 Labs Research"]
issued: "2026-10-17"
publisher: "kosa8 Labs"
link: "https://www.kosa8.com/research/kosa8-research-paper"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["Agent harness and host-side execution boundaries"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Sealed Machines for Autonomous Agents

**Provenance.** Imported from dot escher 2026-11-04/Sealed Machines - Local Rewind and Host Trust Boundaries.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://www.kosa8.com/research/kosa8-research-paper).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "a malicious host root" (3.3 Explicitly out of scope). Host-root can stop daemon/rewrite local state;side/timing channels and semantics of permitted traffic also excluded. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "All 1,142 top-level tests passed" (6.2 Correctness). Authors ran released v0.9.36 tests on AppleM4;six skipped for missing hardware;not external pentest. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The report also expressly restricts reproduction. ^v1

## Summary

kosa8's report presents a local agent infrastructure combining microVM isolation, host-side egress enforcement, credential brokering, approvals and authenticated logs. Its threat model permits a compromised guest while trusting the host and explicitly excluding malicious host-root behavior, side channels and misuse of deliberately allowed traffic. The authors report 1,142 passing release tests and six hardware-dependent skips on one AppleM4 system. Those test results are vendor-produced functional evidence, rather than an external penetration assessment. Local rewind and machine removal cannot undo external effects, and a compromised host holding the local log key can forge records unless earlier evidence survives off-host. The report also expressly restricts reproduction.

## Methods and limits

Vendor affiliation;one-host measurements and documentation-only comparison. No independent replication or external penetration test.

**Import corrections.** full-text unavailable. Notice: 'No part of this report may be copied, reproduced, redistributed, adapted or republished, in whole or in part, without the prior written permission of kosa8 Labs.' Brief attribution/commentary exception stated.

## Reproduction

The report states: "No part of this report may be copied, reproduced, redistributed, adapted or republished, in whole or in part, without the prior written permission of kosa8 Labs." Its brief attribution/commentary exception does not permit a full text.
