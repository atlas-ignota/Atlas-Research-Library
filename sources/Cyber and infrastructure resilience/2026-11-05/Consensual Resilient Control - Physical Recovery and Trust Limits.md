---
type: "source"
kind: "paper"
title: "Consensual Resilient Control: Stateless Recovery of Stateful Controllers"
author:
  - "Matovic, Aleksandar"
  - "Graczyk, Rafal"
  - "Lucchetti, Federico"
  - "Völp, Marcus"
issued: 2023
publisher: "LIPIcs, Volume 262, ECRTS 2023"
doi: "10.4230/LIPICS.ECRTS.2023.14"
link: "https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ECRTS.2023.14"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "Cyber and infrastructure resilience"
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://drops.dagstuhl.de/storage/00lipics/lipics-vol262-ecrts2023/LIPIcs.ECRTS.2023.14/LIPIcs.ECRTS.2023.14.pdf"
written-by: "gpt-6"
---

# Consensual Resilient Control: Stateless Recovery of Stateful Controllers

## Provenance
Imported dot draft dot escher 2026-11-05\Consensual Resilient Control - Physical Recovery and Trust Limits.md; independently sampled original source as described: Title/affiliations/licence, §4 fault assumptions, §§6.1/6.3/6.4 evaluation and recovery narrative. Printed labels checked per PDF page. Retrieval: https://drops.dagstuhl.de/storage/00lipics/lipics-vol262-ecrts2023/LIPIcs.ECRTS.2023.14/LIPIcs.ECRTS.2023.14.pdf.

## Who is behind it
University of Luxembourg researchers, original control/recovery design and evaluation. No independent replication performed.

## Facts
- Illustrated cross-epoch recovery first holds 66% motor duty, then adjusts to 8.3% in seven-millisecond epochs. Exact excerpt: "adjusts the duty cycle to 8.3%" (§6.3, printed p.14:22 (PDF p.22)). As of 2023-07-03. Original source findings/account. ^f1
- The design excludes physical attacks and assumes the voter, RTOS and clock remain correct. Exact excerpt: "Our solution is not resilient to physical attacks" (§4, printed p.14:11 (PDF p.11)). As of 2023-07-03. Original source findings/account. ^f2

## Views
- Matovic and colleagues: The proposed fault tolerance depends on trusted voter/RTOS/clock components and does not cover physical attacks. (§4,p.14:11). ^v1

## Summary
Consensual Resilient Control makes control-task replicas recoverable between invocations by storing agreed state outside each replica. A voter can combine proposals across epochs and actuate after the required agreement, allowing rejuvenation without transferring an entire running process state. The evaluation includes a physical inverted pendulum driven by Raspberry Pi hardware with two replicas and tolerance for one fault (§6.1, p.14:20), plus separate simulator benchmarks. In an illustrated fault sequence, the voter initially preserves a 66% motor duty cycle, then combines proposals across epochs and changes it to 8.3% (§6.3, p.14:22). These are actuation-agreement observations, not a measured distribution of plant settling times or industrial restart durations. The fault model trusts the voter, RTOS, clock and relevant sensing, and explicitly excludes physical attacks (p.14:11). Production-scale deployment, controller correctness and recovery with compromised trusted components remain outside the demonstrated result.

## Key numbers
- Illustrated cross-epoch recovery first holds 66% motor duty, then adjusts to 8.3% in seven-millisecond epochs. (§6.3, printed p.14:22 (PDF p.22)).

## Methods and limits
- Title/affiliations/licence, §4 fault assumptions, §§6.1/6.3/6.4 evaluation and recovery narrative. Printed labels checked per PDF page.
- Experiments and implementation were not independently reproduced.
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## 2026-11-05 — codex-1 fulltext — gpt-6

**Provenance.** Archived the complete PDF edition described in Consensual Resilient Control - Physical Recovery and Trust Limits - Full text. ECRTS 2023 proceedings paper, article 14; 27 PDF pages with printed identifiers 14:1–14:27. The launch cache was a landing page. Fractions and other mathematical notation can have broken extraction order, including the quorum expression in section 7. Uncertain equations are left as extracted rather than normalized. No new experimental finding is asserted by this conversion. ^ft-c1-20261105-consensual
