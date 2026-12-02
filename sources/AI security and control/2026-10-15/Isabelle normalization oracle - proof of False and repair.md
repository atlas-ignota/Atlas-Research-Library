---
type: source
kind: webpage
title: "[isabelle] Proved False using normalization by evaluation"
author: ["Kappelmann, Kevin","Eberl, Manuel","Nipkow, Tobias","Haftmann, Florian","Isabelle users mailing list"]
issued: 2025-02-20
publisher: "Isabelle users mailing list"
link: "https://isabelle.systems/zulip-archive/stream/247541-Mirror.3A-Isabelle-Users-Mailing-List/topic/.5Bisabelle.5D.20Proved.20False.20using.20normalization.20by.20evaluation.html"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# [isabelle] Proved False using normalization by evaluation

## Provenance
Primary mailing-list thread read, especially the February 20 reproduction/diagnosis and April 15 repair report. Found through Paulson’s retrospective.

## Who is behind it
Reporter and Isabelle developers discuss their own implementation; expert first-party evidence, not an independent incidence survey.

## Facts
- Kappelmann posted a normalization proof yielding False: "I just proved False using the normalization method" (February 20). TYPE(unit) was generalized across type instances. Original reproduction, 2025-02-20. ^f1
- Eberl identifies the trust boundary: "It is an oracle" (February 20), bypassing kernel derivation. This is not evidence that Isabelle’s proof kernel accepted an invalid primitive inference. Original diagnosis, 2025-02-20. ^f2
- Haftmann reports repair: "Constants carry explicit type arguments" (April 15), plus restored context-level type inference during reconstruction; links changeset 5601f5cce4c6. Original developer report, 2025-04-15. ^f3

## Views
- Eberl attributes prolonged non-detection partly to infrequent NBE use; no measured frequency given. ^v1

## Summary
A user’s computational proof exposed conflated polymorphic instances in a trusted oracle.

## Key numbers
- February 20 report; April 15 final repair announcement.

## Methods and limits
Theory text and developer explanations read, not executed. Does not quantify downstream affected developments.
