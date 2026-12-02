---
type: "source"
kind: "paper"
title: "A Summary of Intrinsic Partitioning Verification"
author: ["Greve, David","Richards, Raymond","Wilding, Matthew"]
issued: "2004"
publisher: "ACL2 Workshop 2004"
link: "https://www.cs.utexas.edu/~moore/acl2/workshop-2004/contrib/greve-richards-wilding/acl2-paper.pdf"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A Summary of Intrinsic Partitioning Verification

**Provenance.** Original open workshop paper followed from AAMP7G references. Read completely through parallel reader; note author rechecked implementation correspondence and certification-status passages. No DOI shown. Distinct from the 2010 AAMP7G chapter.

**Who is behind it.** Rockwell Collins Advanced Technology Center engineers describe their own processor proof and NSA review. Primary technical account with developer involvement; no independent full certification report supplied.

## Facts

- The partition-relevant low-level model is "approximately 3000 lines of ACL2 code" (p.4). Original project account,2004; model size, not all processor implementation size. ^f1
- Authors report a successful NSA "code-to-spec review" inMarch 2004 (p.4), linking handwritten model to trusted microcode. Original account,2004; correspondence review is distinct from machine-checked theorem replay. ^f2
- Proof replay took "about 4 hours" using ACL2 2.8, while the overall package was still undergoing certification (p.6). Original 2004 status; replay time is not proof-development or certification duration. ^f3

## Views

- Authors argue meaningful formal assurance needs a concise property, model/implementation correspondence and automated proof checking; most project time went into proofs, while most evaluation time went into correspondence review (pp.1–5). Firsthand qualitative assessment, no labor totals or confidence estimate. ^v1

## Summary

The paper documents a separation argument for the AAMP7's intrinsic partitioning, not just a promise that formal methods could be applied. It proves an abstract policy and correspondence to a detailed model of partition-relevant trusted microcode. The communication policy and secure initial-state assumptions constrain the theorem. The authors connect the separation property to a larger firewall argument to motivate why this particular theorem matters.

The remaining bridge to physical equipment is explicit: the low-level ACL2 model is handwritten and reviewed against real microcode by NSA evaluators. The project supplied line/address cross-references, semantic explanations and replayable proof artifacts. Simplicity of this review drove the low-level representation, even though it made the proof harder.

The source therefore distinguishes theorem checking, model validity and certification. Its approximately four-hour replay cost concerns checking an already developed artifact. It gives neither total developer person-years nor certification fees, and states that certification was still underway in 2004. Later claims of AAMP7G certification must be sourced separately.

## Key numbers

~3,000 ACL2 model lines (p.4);March 2004 NSA review (p.4);~4 hour proof replay (p.6).

## Methods and limits

Developer proof report with manual implementation correspondence and initial-state/policy assumptions. No transistor-level or whole deployed guard guarantee established.
