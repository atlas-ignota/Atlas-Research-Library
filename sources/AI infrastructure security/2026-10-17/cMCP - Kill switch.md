---
type: source
kind: webpage
title: "Kill switch"
author: ["cMCP project"]
publisher: "agentrust-io"
link: "https://cmcp.agentrust-io.com/tutorials/kill-switch/"
accessed: 2026-10-17
tier: 3
areas: ["AI infrastructure security"]
topics: ["Cloud cancellation and workload termination"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Kill switch

**Provenance.** Escher draft imported after root checked the original tutorial's trip, restart and evidence sections and the hardware-validation overview. No code or live stop test. Undated page; no identifier.

**Who is behind it.** Implementation documentation by the cMCP project, which is describing its own product. No independent validation or named byline established.

## Facts

- An operator trip stops new admissions: "From the moment the trip starts no new call is admitted." Existing calls finish or are cancelled at the configured drain deadline (Trip the switch by hand). As of 2026-10-17; original documented behavior, not an observed cessation test. ^f1
- Blocks persist, but recent decision windows do not: "restarting the gateway does not lift it" and "After a restart it starts empty" (What a tripped gateway does). Same date; original implementation claims. ^f2
- The records "do not show what the agent did outside the gateway" (What the evidence shows, and what it does not). Same date; original explicit scope limit. ^f3

## Views

- Library reading: gateway refusal depends on complete mediation; it does not establish process termination, descendant termination or cessation of earlier external effects. The separate [hardware-validation overview](https://cmcp.agentrust-io.com/testing/hardware-validation/) distinguishes quote-verifier validation from serving actual traffic inside protected hardware. ^v1
