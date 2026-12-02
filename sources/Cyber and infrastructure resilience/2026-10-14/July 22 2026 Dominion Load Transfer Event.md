---
type: "source"
kind: "report"
title: "July 22, 2026 Dominion Load Transfer Event"
author: ["Wharton, Matthew","Dominion Energy"]
issued: "2026-08-06"
publisher: "PJM Interconnection; Dominion Energy"
link: "https://www.pjm.com/-/media/DotCom/committees-groups/committees/oc/2026/20260806/20260806-item-05---dominion-july-loss-of-load-event---presentation.pdf"
accessed: "2026-10-14"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# July 22, 2026 Dominion Load Transfer Event

**Provenance.** PJM Operating Committee presentation, followed from its August 11 Inside Lines article, with Dominion's preliminary findings appended. Read event summary, sequence, protections, operational response and conclusions; chart labels inspected as extracted, not independently digitized. Companion: July 22 2026 Dominion Load Transfer Event - Full text.

**Who is behind it.** PJM reliability-engineering manager Matthew Wharton and Dominion, the system operators directly involved. Dominion labels its findings preliminary and subject to change (physical p.21); the operators are reviewing their own performance. The appendix is dated August 5.

## Facts
- A 230 kV fault at 07:56 on July 22, 2026 accompanied about 3,800 MW transferring to backup. Quote: "largest load transfer PJM has experienced" (slide 2). Event as of 2026-07-22; original operator account. ^f1
- The first transfer raised voltage and triggered additional transfers. Quote: "triggered the transfer of additional load" (slide 3). Same event; original preliminary causal account. ^f2
- Line protection cleared correctly, with no relay misoperations or stuck breakers. Quote: "Fault cleared properly" (slide 3). Same event; original. ^f3
- Frequency reached 60.092 Hz, reporting ACE +3,928 MW; the BAAL excursion recovered within nine minutes. Quote: "60.092 Hz" (slide 3). Same event; original measured/operational record. ^f4
- Dominion says transferred demand returned within 30 minutes. Quote: "within 30 minutes" (physical p.33). Same event; preliminary original account. ^f5

## Views
- PJM proposes reviewing interconnection requirements and says Phase I will not prescribe minimum voltage/frequency ride-through; a later standard was expected in 2027 (slides 12,14,17). This is its August expectation, not an enacted completion date. ^v1

## Summary
The review documents propagation from a routine, correctly cleared fault into a much larger demand change. Dominion's appendix identifies a mechanical connector failure as the apparent initiating cause and describes load transfers during reclosing. Reactive-device protection and operator action corrected high voltage; PJM reduced generation to rebalance demand. This is evidence of successful management of a severe imbalance, not an observed cascading blackout or cyberattack.

## Key numbers
- About 3.8 GW transfer; PJM RTO samples 99,984 to 96,205 MW (slide 4); Dominion zone samples imply 3,869 MW (physical p.28).
- Dominion's separate wave estimates are 2,970 and 1,099 MW (physical p.27). They do not sum to either net estimate; do not add them into a more precise event total.

## Methods and limits
- Preliminary operator traces and investigations, not a final root-cause report. Relative timestamps and rounded net/gross estimates differ. The 30-minute load return and nine-minute BAAL recovery measure different things. See also [PJM's August 11 account](https://insidelines.pjm.com/pjm-dominion-review-large-load-transfer-event/), which reports no significant reliability impact.
