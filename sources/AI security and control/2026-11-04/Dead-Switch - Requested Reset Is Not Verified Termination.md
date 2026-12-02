---
type: "source"
kind: "webpage"
title: "A Fail-Closed Dead-Switch for Containing Autonomous AI Agents During Cyber-Capability Evaluations"
author: ["Naude, Jean"]
issued: "2026-09-13"
publisher: "Apart Research sprint participant project"
link: "https://pys8vc40ox3z7qxp.public.blob.vercel-storage.com/files/6649c7f4d51126af-56301058-3647-4852-b8aa-ef14516c1ee0-dead-switch-paper.pdf"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["Cloud cancellation and workload termination"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A Fail-Closed Dead-Switch for Containing Autonomous AI Agents During Cyber-Capability Evaluations

**Provenance.** Imported from dot escher 2026-11-04/Dead-Switch - Requested Reset Is Not Verified Termination.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://pys8vc40ox3z7qxp.public.blob.vercel-storage.com/files/6649c7f4d51126af-56301058-3647-4852-b8aa-ef14516c1ee0-dead-switch-paper.pdf).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "3.213 s and 4.243 s" (§6.1). Two Qwen runs measure final lease renewal to confirmed destruction against a 25-second bound. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "physical termination UNCONFIRMED" (§6.2). The actuator retains quarantine despite operator-observed reboot and disappearing VMs. Section 8 calls off-host actuation operator-invoked. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Host isolation remains trusted, and automatic off-host intervention during combined controller/host failure is not certified. ^v1

## Summary

Naude's sprint prototype separates observed evidence, execution leases and termination actuators. Two local Qwen runs were destroyed 3.213 and 4.243 seconds after the final lease renewal, within a 25 second bound. A separate live trial used provider-confirmed chokepoint deletion and operator-invoked reset; the operator saw reboot and disappearing VMs. The revised actuator nevertheless records unconfirmed physical termination and retains quarantine, recognizing that accepted resets and unreachable machines do not prove cessation. Host isolation remains trusted, and automatic off-host intervention during combined controller/host failure is not certified.

## Methods and limits

Host isolation trusted; no bare-metal kill SLA; live provider actions not independently repeated.
