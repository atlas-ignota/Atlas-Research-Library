---
type: source
kind: paper
title: "EvilEDR: Repurposing EDR as an Offensive Tool"
author: ["Alachkar, Kotaiba","Gaastra, Dirk","Barbaro, Eduardo","van Eeten, Michel","Zhauniarovich, Yury"]
issued: "2025-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity25/presentation/alachkar"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://www.usenix.org/system/files/usenixsecurity25-alachkar.pdf"
imported-from: "inbox/dot escher 2026-10-15/EvilEDR - Defender Silence Is Not Stopped Execution.md"
---

# EvilEDR: Repurposing EDR as an Offensive Tool

## Provenance

Candidate from dot escher 2026-10-15/EvilEDR - Defender Silence Is Not Stopped Execution.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary proceedings header and selected §§3–5 setup, host isolation, persistence and scenario comparison.

Read text: [primary edition](https://www.usenix.org/system/files/usenixsecurity25-alachkar.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

TU Delft and independent researchers test vendor products; separate replication unestablished.

## Facts

- Scenario comparison includes 12 pairings among four distinct enterprise/offensive EDR products. "12 tests" (§5, p.595). As of 2025-08. Original study or issuing organization’s own account. Each product serves both roles; two instances of the same product cannot coexist. Four products are MDE, Elastic, Sophos and Trend Micro. ^f1

- Host isolation makes enterprise console show endpoint offline and stops further logs while attacker's EDR stays usable. "offline, with no further logs received" (§4.2, pp.592–593). As of 2025-08. Original study or issuing organization’s own account. Loss of defender telemetry does not establish loss of hostile command/control. ^f2

- All tested EDR solutions remained active in the study. "persistent and active" (§4.1, p.592). As of 2025-08. Original study or issuing organization’s own account. No counted reboot/update cycles or elapsed durability are given in this passage. ^f3

## Views

- Kotaiba Alachkar and colleagues: Trusted vendor-signed security software should not automatically be treated as enterprise-authorized. EDR repurposing exploits legitimate management functions and trust. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Researchers show that one security product can serve an attacker while another remains the enterprise's defender. In host-isolation tests, enterprise telemetry stops even though the opposing controller retains access. This demonstrates an ambiguity in interpreting silence as successful containment.

## Key numbers

- Scenario comparison includes 12 pairings among four distinct enterprise/offensive EDR products. (§5, p.595).

## Methods and limits

Cross-product lab pairings and MITRE-inspired scenario comparisons; no independent replication performed. Simulated Windows 11 22 H2 endpoints/Windows Server 2022; installing an agent requires administrative privileges or user-assisted installation. Not a measured production eviction or AI shutdown study. Main paper read, artifact appendix not read this turn.
