---
type: "source"
kind: "paper"
title: "TrInc: Small Trusted Hardware for Large Distributed Systems"
author: ["Levin, Dave","Douceur, John R.","Lorch, Jacob R.","Moscibroda, Thomas"]
issued: 2009-04
publisher: "USENIX"
link: "https://www.usenix.org/conference/nsdi-09/trinc-small-trusted-hardware-large-distributed-systems"
original: "https://www.usenix.org/legacy/event/nsdi09/tech/full_papers/levin/levin_html/index.html"
venue: "6th USENIX Symposium on Networked Systems Design and Implementation"
accessed: 2026-10-16
license: "USENIX NSDI 2009 consent, section 5: noncommercial reproduction for educational or research purposes"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# TrInc: Small Trusted Hardware for Large Distributed Systems

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/legacy/event/nsdi09/tech/full_papers/levin/levin_html/index.html.

## Who is behind it
Maryland/Microsoft Research; Microsoft fellowship; authors evaluate their design.

## Facts

- QueueQ permits retrieval after power loss; needed attestations must be written to disk before kth next request. Startup removes queued attestations beyond committed counter. Exact wording: "most recent attestations" (§ 3.5.5,). As of 2009 paper; original design ^f1
- Local users can impersonate or deny service to each other; non-equivocation does not establish local user isolation. Exact wording: "They can impersonate each other" (§ 3.6,). As of 2009 paper; original threat-model/design limit ^f2

## Views

- Authors call deployment practical; minimality is a storage argument (§§ 4.3,8). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
TrInc proposes a small trusted incrementer that prevents equivocation using a counter and cryptographic identity, then applies it to distributed-system protocols. Its persistent-state behavior is part of that design: retaining recent attestations and coordinating their durable storage matters when power is lost. The mechanism does not make local users distinguishable when its access interface permits impersonation, nor does it establish that every external event was recorded. The paper separates prototype hardware, protocol integrations and simulations, which must remain distinct when assessing practicality. Its author evaluation supports the proposed abstraction under stated trust assumptions. The import verifies selected recovery and access-boundary passages without rerunning the artifacts or claiming a crash-injection validation campaign.

## Key numbers

- The checked design uses a queue of recent attestations with a specified persistence/eviction order (§ 3.5.5). Prototype latency and confidence-interval table values are not adopted without independent cell checks.

## Methods and limits
Author prototype and simulations under a trusted hardware/counter and cryptographic model. This import did not rerun the artifacts or validate crash injection. Smart-card timing and table-derived performance values from the draft are omitted because their row/column alignment was not independently checked.
