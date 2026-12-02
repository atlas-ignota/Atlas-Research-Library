---
type: source
kind: paper
title: "Structured access: an emerging paradigm for safe AI deployment"
author: ["Shevlane, Toby"]
issued: 2022-01-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2201.05159"
arxiv: "2201.05159"
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["Open-weight release governance and staged access", "Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Structured access: an emerging paradigm for safe AI deployment

**Provenance.** Found through release-governance searches. Reading agent read [arXiv PDF](https://arxiv.org/pdf/2201.05159), pp.2–7 and 12–19, concentrating on cloud and local controls and institutional arrangements. Editions: v1 January 13, 2022; v2 April 11, 2022. The named bibliography helper verified title, author, initial date and identifier in this session.

**Who is behind it.** Shevlane lists the University of Oxford. This is a conceptual governance proposal favoring controlled access with public accountability; no field efficacy experiment is reported in the sections read. Funding was not checked.

## Facts

- For distributed software, the developer cannot "directly monitor and police" its use (p.13, local deployment discussion). As of the 2022 edition; original design-boundary argument, not an empirical impossibility proof covering every hardware architecture. ^f1

## Views

- Shevlane combines restrictions on use with controls over modification and reproduction. Hosting can support revocation, monitoring, vetted access, restricted fine-tuning and protection against extraction; local encryption or obfuscation is harder to police (cloud/local deployment sections). Confidence is qualitative. ^v1
- He proposes access standards and independent or public intermediaries to limit unchecked vendor discretion, and distinguishes size-based GPT-2 staging from retained control over a model (institutional/control sections). ^v2

## Summary

Structured access changes the release objective from distributing an artifact to providing useful access while retaining control over particular actions. Shevlane places cloud hosting and institutional access governance together: a technical enforcement point needs decisions about who may use, inspect or modify a system. The source offers mechanisms and examples, rather than measured effectiveness against an adaptive adversary.

This is a useful baseline for comparing proposed end states. Specify whether the developer still possesses an enforceable control after the recipient obtains access. A contractual permission, a hosted account and an encrypted model executable create different boundaries. An assessment should name what can be revoked and what an adversary can retain independently. These are this lane's analytical questions, not demonstrated results from the paper.

A practical pilot could test legitimate research access alongside abuse controls, extraction resistance, account replacement and incident response. It should record both the security outcome and the useful activity prevented by the control. Otherwise, a scheme that avoids incidents by making the system unusable could appear successful.

Institutional arrangements deserve their own evaluation. Hosting concentrates the ability to grant or deny access, and a technically effective scheme may still be unstable if users or governments reject its decisions.

## Key numbers

- No measured misuse-reduction rate or reliable extraction-control budget was identified in the sections read.

## Methods and limits

- Conceptual analysis with examples; selected sections read. Technical availability of a control does not establish adversarial durability or better aggregate outcomes.
- Full text wanted for this foundational open preprint.

## Full-text reproduction check — 2026-10-13

The supplied helper successfully retrieved arXiv v2 (2022-04-11), with 28 physical PDF pages. The primary arXiv page lists its [non-exclusive distribution license](https://arxiv.org/licenses/nonexclusive-distrib/1.0/license.html), whose grant says: "I grant arXiv.org a perpetual, non-exclusive license to distribute this article." This establishes permission for arXiv, rather than a general reuse license for this library. No permissively licensed edition was located in the targeted check. A complete Markdown reproduction was not made, and `full-text: wanted` is retained for a permitted edition. This is a reproduction-permission limit, not a download failure or an explicit document-wide ban. The existing source summary remains available.

## Full-text upkeep — 2026-10-14

Complete 28-page arXiv v2 PDF retrieved; arXiv nonexclusive distribution license does not grant a reusable full-text edition for this library. Publisher chapter route returned 403; no permissively licensed alternate located. No document-wide ban or failed arXiv retrieval inferred.

Checked route: [https://arxiv.org/abs/2201.05159](https://arxiv.org/abs/2201.05159). The library does not contain a new complete reproduction from this pass.

## Full-text route recheck — codex-1, 2026-10-14

The helper again retrieved the 28-page arXiv v2 (April 11, 2022); title, ending and the arXiv license link were inspected. The primary publisher record identifies the book-chapter version as [Oxford Handbook chapter 31, pp. 604–618, published online May 19, 2022](https://doi.org/10.1093/oxfordhb/9780197579329.013.39), and displays an access requirement rather than an open chapter. That chapter was not read here. No reusable full-text edition was established; keep `full-text: wanted`. The arXiv download itself works. The conceptual claims were not reread in this pass.
