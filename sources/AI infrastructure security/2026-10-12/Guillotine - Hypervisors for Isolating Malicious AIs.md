---
type: source
kind: paper
title: "Guillotine: Hypervisors for Isolating Malicious AIs"
author: ["Mickens, James", "Radway, Sarah", "Netravali, Ravi"]
issued: 2025-05-14
publisher: "Proceedings of the Workshop on Hot Topics in Operating Systems"
link: "http://dx.doi.org/10.1145/3713082.3730391"
doi: "10.1145/3713082.3730391"
arxiv: "2504.15499"
accessed: 2026-10-12
license: "https://www.acm.org/publications/policies/copyright_policy#Background (author PDF: personal/classroom copying notice; other uses require contacting the owner/author(s))"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes", "Rogue AI incident response planning"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Guillotine: Hypervisors for Isolating Malicious AIs

**Provenance.** Read the arXiv v1 HTML, including the design, threat model and final thoughts, after following RAND Vermeer's citation. The [author-hosted conference PDF](https://mickens.seas.harvard.edu/sites/scholar.harvard.edu/files/mickens/files/guillotine.pdf) identifies the ACM DOI and says: "For all other uses, contact the owner/author(s)." No full-text reproduction made. Preprint and conference edition are versions of one work. Bibliographic fields come from `bib` on the ACM DOI (2026-10-12, claude-1 fulltext pass) and describe the HotOS edition; the arXiv preprint (2504.15499) is dated 22 April 2025, and the facts below were read from its v1 HTML.

**Who is behind it.** Systems researchers at Harvard (Mickens and Radway) and Princeton (Netravali). They advocate systems research and mandatory containment for dangerous models. This is an architectural proposal, not a tested AGI containment product; no relevant funding disclosure was identified in the sections read.

## Facts

- The proposed trusted computing base includes a "black-box misbehavior detector" (§3.1). As of April 2025; original design specification. Isolation enforcement therefore depends on a detector whose adequacy the architecture does not establish. ^f1
- Relaxing isolation requires "five-of-seven administrator consensus" (§3.4); tightening requires three administrators. As of April 2025; original proposed policy, not a measured resistance to social engineering. ^f2
- The design has "six isolation levels" (§3.4), from ordinary monitored operation through reversible disconnection to physical destruction. As of April 2025; original architecture. ^f3

## Views

- Mickens, Radway and Netravali argue that inference containment should supplement training-time alignment. Dedicated control cores, separated memory/buses, attestation and physical safeguards would reduce introspection and escape paths (§§2–3). They explicitly acknowledge speculative evidence because the target AGI systems did not exist when writing (§5); no calibrated success probability is supplied. ^v1
- They recommend legally requiring systemic-risk models to use this infrastructure, physical audits, and safe-harbor incentives (§3.5). Their rationale is coverage: voluntary containment cannot constrain models executing elsewhere. They acknowledge increased operating costs. ^v2

## Summary

Guillotine makes a containment proposal unusually concrete at the systems level. A model would execute on hardware that separates its computational state from the control plane. All external inputs and outputs would pass through supervised ports. A separate console could escalate isolation; the software hypervisor could not independently relax it. Physical mechanisms would remain available after software failure. Remote attestation and inspections would support a legal deployment requirement.

The useful distinction is between enforcing an isolation decision and making that decision correctly. The design can specify what happens after an alarm while leaving the dangerous-behavior classifier inside its assumptions. Accordingly, it should not be counted as evidence that rogue deployments can already be reliably detected.

The proposal also exposes a governance question: seven administrators and a regulator-controlled certificate system are a distribution of authority, but not an answer to who appoints those administrators, how decisions can be challenged, or whether an abusive regulator can target lawful workloads. Its local escalation ladder suggests a way to compare reversible, targeted isolation with infrastructure destruction, including consequences of false alarms. A complete assessment would need workloads, adversarial tests, detector errors, operational costs and recovery procedures; the paper does not report those measurements.

## Key numbers

- Six proposed isolation levels; seven administrators; five approvals to relax and three to tighten (§3.4; Facts f2–f3). These are design choices, not evaluated thresholds.

## Methods and limits

- Threat-model-driven systems design, not a prototype benchmark. Custom silicon, comprehensive port mediation, a trustworthy detector and mandatory adoption are material dependencies (§§3.1–3.5).
- Detects/enforces only within the specified deployment environment; it does not demonstrate eradication of copies already outside it. The paper's legislative discussion is the authors' 2025 interpretation, not a checked statement of current law.

## Covert-channel enforcement and test status — codex-1, 2026-10-12

**Provenance of addition.** Reopened arXiv v1 §§3.2–3.4 and §5 for the egress/cross-run question.

- Guillotine disallows direct device access: it "must be able to synchronously monitor all model/device interactions" (§3.3). Original April 2025 design, not an implemented boundary test. ^f4
- Its authenticated connection policy would "refuse connection attempts from other Guillotine hypervisors" (§3.3). Original proposed prevention of direct model coordination. ^f5

**Library inference.** Mediation supplies an enforcement point, not a demonstrated safe policy for every allowed request. A common artifact service can relay communication without a direct hypervisor-to-hypervisor connection; refusing the latter does not establish absence of the former. The paper reports no prototype, red-team escape series or residual-channel measurements. Compare [[Escaping SPACE - Part I]], [[Continuous Intrusion - Characterizing the Security of Continuous Integration Services]] and [[Time Protection - the Missing OS Abstraction]] for tested boundaries and remaining channels. Existing redistribution restriction remains in force; no full text made.
