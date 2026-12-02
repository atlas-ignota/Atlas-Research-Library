---
type: source
kind: "webpage"
title: "Fix Blake2"
author: ["sonmarcho","Bhargavan, Karthikeyan","HACL* contributors"]
issued: "2021-11-16"
publisher: "HACL* official pull-request discussion"
link: "https://github.com/hacl-star/hacl-star/pull/495"
tier: 2
bib: "page"
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Fix Blake2

## Provenance
Original PR 495 description, maintainer review, testing comments and November 29, 2021 merge event read through fetch-source. Found through a maintainer's retrospective; primary discussion supports the retained claims.

## Who is behind it
Implementation authors, reviewers and an external tester. Maintainer Karthikeyan Bhargavan directly diagnoses the specification failure; no independent proof replay in this session.

## Facts
- The faulty case had nonempty key and empty data (description; Bhargavan's November 16 review): "The problem was in our F* spec for Blake2". The Low* implementation had been proved against that spec. Original maintenance record, November 2021. ^f1
- Bhargavan describes repeated attempted spec repairs and asks for RFC comparison: "Let's carefully check that this spec now correctly reflects the Blake2 RFC" (November 16). Original record, November 2021; RFC7693§3.3 is linked, not independently audited here. ^f2
- The PR was merged November 29 after20 commits (merge event). A November 19 test comment reports the issue was "gone" in regenerated C. Original maintenance/test reports, 2021. ^f3

## Views
- Bhargavan considers human review of the corrected specification essential after reproving implementation correctness; no quantified confidence (November 16 discussion). ^v1

## Summary
A proof relating implementation to specification did not validate the specification against Blake2's intended keyed-empty-message behavior. Repair required changing the model, reproving the implementation and checking generated C.

The thread also exposes a tradeoff: a simpler RFC-like specification would require substantial Low* rewriting. The merged repair therefore represents review and test evidence, not a new theorem that the specification matches the prose standard.

## Key numbers
One documented Blake2 specification defect and repair history; repeated attempted fixes are not independent incidents. Twenty commits in the merged PR.

## Methods and limits
Public developer/tester record. No exploitation claim, global verified-crypto incidence, or independent semantic audit.
