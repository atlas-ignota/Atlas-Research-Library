---
type: "source"
kind: "standard"
title: "Anonymous Bot Authentication: Authorization and Rate Limiting for Web Agents"
author: ["Rescorla, Eric","Barnes, Richard"]
issued: "2026-07-19"
publisher: "IETF Datatracker"
link: "https://datatracker.ietf.org/doc/html/draft-rescorla-anonymous-webbotauth-01"
report-number: "draft-rescorla-anonymous-webbotauth-01"
accessed: "2026-10-13"
license: "IETF Trust BCP 78; code components Revised BSD"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Anonymous Bot Authentication: Authorization and Rate Limiting for Web Agents

**Provenance.** Individual Internet-Draft 01, read introduction, architecture, trade-offs and issuance design; found through the Web Bot Auth working-group document list.

**Who is behind it.** Eric Rescorla is listed as independent; Richard Barnes is at Cisco. This is work in progress with no IETF endorsement or formal standing.

## Facts
- The authors warn the draft has "not yet seen significant security analysis" (§1). Original disclosure, as of July 19, 2026. ^f1
- Anonymous credentials conceal "the specific identity of the bot or the bot operator" (§1). Original design property, same date. ^f2

## Views
- Rescorla and Barnes argue identified bots can be selectively excluded when monitoring governments, discrimination or prices (§1). Their proposed anonymous credential system preserves eligibility and rate controls, while surrendering named-bot auditing and selective denial (§2.1). ^v1

## Summary
The draft proposes separating eligibility from public identity. Credential anchors vet clients; anonymous presentations then prove membership in an accepted set without exposing individual identity to a website. It explicitly discusses the loss of identity-based abuse controls.

**Lane interpretation.** The strategy question becomes who must be able to attribute what, under which procedure. Routine service authorization, retrospective incident investigation and public disclosure need not expose the same information. A proposal should state these audiences before claiming universal traceability.

Testing should ask whether anonymous users can still obtain service, whether rate limits resist repeated enrollment, and whether any selected incident can actually be investigated. The reviewed design does not itself promise authority-triggered identification of an individual operator. It therefore cannot be counted as satisfying an end state that requires every request to resolve to a named principal. Conversely, rejecting anonymous designs would impose a real functional cost on public-interest automation. Those are this lane's comparative implications, not measured effects.

The draft is an architectural counterproposal, not a deployment record. Its publication is evidence that privacy and exclusion concerns are influencing protocol design; it provides no prevalence estimate for either concern.

## Key numbers
- Draft 01, July 19, 2026; expiry January 20, 2027 (header).
- No deployment/evasion performance figures retained.

## Methods and limits
Architectural analysis. Read scope excludes full cryptographic security verification. Anonymous proofs do not hide IP/fingerprint side channels (§2).
