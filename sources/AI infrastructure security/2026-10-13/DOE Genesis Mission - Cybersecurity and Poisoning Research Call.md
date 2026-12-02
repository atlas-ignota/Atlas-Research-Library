---
type: source
kind: report
title: "The Genesis Mission: Transforming Science and Energy with AI"
author: ["U.S. Department of Energy"]
issued: 2026-03-17
publisher: "U.S. Department of Energy"
report-number: "DE-FOA-0003612, Amendment 000003"
link: "https://science.osti.gov/grants/FOAs/FOAs/2026/DE-FOA-0003612"
tier: 1
accessed: 2026-10-14
topics: ["Backdoor scanning and poisoning forensics", "Backdoors, data poisoning and secret loyalties"]
areas: ["AI infrastructure security"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Genesis Mission: Transforming Science and Energy with AI

**Provenance.** Primary federal funding call found in the programme search. Read cover, funding table and Topic 20, Amendment 000003 of April 20: https://apply07.grants.gov/grantsws/rest/opportunity/att/download/350588. The OSTI PDF route failed; Grants.gov served the official 166-page document. Earlier amendments are editions of the same call.

**Who is behind it.** DOE's participating offices; Topic 20 is owned by Advanced Scientific Computing Research. The sponsor emphasizes science, energy and national security. Aspirational impact and detection requirements are not evidence that proposed systems work.

## Facts

- Topic 20 calls for tools to "detect subtle data poisoning and model manipulation in real-time" (printed p.53; PDF p.57). April 2026 edition; original funding requirement, covering science workflows. ^f1
- Expected total funding is "$293.76 million" (printed p.2; PDF p.6). April 2026; original anticipated RFA-wide amount, not Topic 20's allocation or obligated spending. ^f2
- The Phase I-to-II recipient deadline is "December 17, 2026" (cover). April 2026; original deadline; new Phase I applications/Phase II letters were due May 1, new Phase II applications May 19. ^f3

## Views

- DOE recommends integrated adversarial-robustness benchmarking, data-provenance verification and training/inference monitoring (Topic 20, pp.52–54). Its rationale is preserving scientific integrity in high-consequence HPC workflows. ^v1

## Summary

Topic 20 explicitly requests defenses against poisoning, backdoors and model manipulation in scientific AI. It includes integrity checks for training and inference data and autonomous probing of model vulnerabilities. The call provides an adjacent federal research route, rather than a dedicated replacement for TrojAI's model-level benchmark.

Library assessment (inference): this is relevant to poisoning that covertly changes scientific conclusions, one of the plausible consequential uses of compromised assistants. The scientific workflow setting also offers a practical place to test whether data lineage and preserved outputs let an investigator trace an erroneous conclusion to admitted training material.

Funding and effectiveness should remain separate evidence questions. The RFA-wide headline spans many topics and cannot be assigned to model integrity. Likewise, the call's insistence on benchmarks makes future project results worth watching, but supplies no present sensitivity, false-positive rate or completeness guarantee. It should also distinguish inference-dataset manipulation from changes learned into weights. These are proposed follow-up questions; this source is the funding request itself. The lane log records subsequent selection and university-award leads separately.

## Key numbers

- $293.76m anticipated across the RFA (f2).
- May 1/May 19 initial deadlines; December 17 recipient progression deadline (f3).

## Methods and limits

Requirements and anticipated funds, not experimental results. Topic 20 allocation and a general-purpose LLM forensic capability are not established by this call.

## October 14 follow-through: evaluation and funding milestones

Re-fetched Amendment 000003 from Grants.gov on October 14 and read the funding table, Topic 20, performance goals, programmatic guidance and award-notice provisions. The current Simpler.Grants listing also exposes Amendment 000003; the new selection and project descriptions are separate works, linked below.

### Additional facts

- Phase I projects face a "go/no go evaluation at six months" (printed p.61; PDF p.65). April 20, 2026 amendment; original review expectation, not a promised public report or a verified project-specific review date. ^f4
- FY27 progression guidance permits "up to a three-months extension" of the review date; teams without continuation end after nine months (printed p.56; PDF p.60). April 20, 2026 amendment; original progression rules. ^f5
- Topic 20A states that "Benchmarks, either existing or new, must be used to demonstrate effectiveness" and requires showing robustness/accuracy tradeoffs (printed p.53; PDF p.57). April 20, 2026; original evidence requirement, without a common detector threshold. ^f6
- The funding table specifies "Phase I: $500,000 to $750,000" and nine-month projects (printed p.2; PDF p.6). April 20, 2026; anticipated award range, not the verified amount for any selected security team. ^f7
- DOE describes both milestone-payment and cost-reimbursement OT options; the former pays "only upon the successful completion of a negotiated milestone" (printed p.100; PDF p.104). April 20, 2026; options in the call, not proof that a particular team's award uses milestone payments. ^f8

### Award follow-through and public evidence boundary

The July roster names concrete security selections: [[Genesis Mission RFA Awards List - July 2026]]. Later recipient evidence is now retained in [[NC State Genesis Mission Phase I Awards]], [[Tennessee Genesis Mission - Adaptive Defense in a Materials Lab]], [[PARSE - Scientific AI Poisoning Defense Research Opening]], [[JLab Physics-Aware Guardrails - Backdoor Goals and Metrics]], [[SPOTTER-AI - Gnosis Project Participation and Status]] and [[SPOTTER-AI - Nicolae Project Mechanism]]. These replace an undifferentiated “no award found” picture with named selections, recipient funding claims, activity and proposed tests. They do not establish a hidden-loyalty/post-training detector or demonstrated performance.

Library inference: the review date is an administrative checkpoint at which to seek public evidence, not evidence itself. The call does not promise publication of review dossiers. ODU/JLab's ingestion AUC >0.90 and recovery of ≥80% of flagged samples are separate proposed endpoints; neither is a disclosed backdoor-detection score. Track the signed award/start date before calculating a particular team's review date. The call's July 1 budget assumption (printed p.63) is not its verified actual start.
