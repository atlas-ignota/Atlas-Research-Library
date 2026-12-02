---
type: source
kind: paper
title: "How Agents Ask for Permission: User Permissions for AI Agents, from Interfaces to Enforcement"
author: ["Michael, Alexandra E.", "Roesner, Franziska"]
issued: 2026-07-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.13718"
arxiv: "2607.13718"
license: "arXiv.org perpetual non-exclusive license"
tier: 1
bib: verified
retracted: false
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
status: unreviewed
standing: noncanonical
---

# How Agents Ask for Permission — interfaces to enforcement

**Provenance.** Read primary taxonomy, methods, observed permission behavior and limits; followed Yan's citation. Bib verified. Full text deferred under Codex-lane instructions.

**Who is behind it.** University of Washington security researchers; NSF funding and Microsoft gifts. Preprint.

## Facts

- Review covers "21 systems and proposals" (§3), plus five commercial agents examined in late May/early June2026 (§4.3). Original review/walkthrough, published 2026-07-15. ^f1
- Only six proposals clearly permit users to "change or revoke permissions" after specification (§5.1.3). Original coding, same date. ^f2
- A Claude draft-email request was tagged "approvalRequired: false" despite a Needs approval setting (§4.3.2; Fig.2). Original dated observation, same date; not a claim about current versions. ^f3

## Views

- Authors seek continuous control, intelligible specification and dependable enforcement, identifying gaps between interfaces and executed behavior. Research agenda rather than validated safety design. ^v1

## Summary

Meaningful permission needs an operational chain from user choice to enforced policy. A visible review setting does not establish that chain. The review distinguishes upfront decisions, runtime checks and later revocation. [Primary text](https://arxiv.org/html/2607.13718v1).

## Key numbers

21 proposals; five walkthroughs; six explicit revocation paths (^f1–f2).

## Methods and limits

Mostly preprints; PCAS/FORGE are iterations retained separately. Closed-source internals unavailable; walkthroughs neither causal tests nor current-product guarantees.

## Full-text availability check — 2026-10-14

The helper retrieved both arXiv v1 (July 15, 2026) and v2 (July 20, 2026), each 15 pages. Both version-specific landing pages link only arXiv's nonexclusive distribution license; author research pages led back to arXiv and no separately permissive edition was found. Wanted is retained for a permitted reproduction route. A quoted prompt-injection test instruction on page 9 would be excluded. The final ethical-statement continuation appears earlier on page 15 due to reversed column extraction; this is a reading-order limitation, not missing text.

## Full-text upkeep — 2026-10-14

Original source retrieved or read through primary web access, but no applicable reproduction grant was verified. Kept wanted; no confidential-document or exhausted-download claim.

Checked route: [http://arxiv.org/abs/2607.13718](http://arxiv.org/abs/2607.13718). The library does not contain a new complete reproduction from this pass.

## Full-text route recheck — codex-1, 2026-10-14

The helper again retrieved arXiv v2 (July 20, 2026), 15 physical pages. Title/edition, ending and the landing-page license link were inspected; the landing page still points to arXiv’s nonexclusive distribution license. No separate library-reuse grant was established by the targeted author/title search. Keep `full-text: wanted`. The terminal ethical-statement fragment requires column-order checking before any later conversion; this pass did not create an excerpt or revalidate the scientific results.
