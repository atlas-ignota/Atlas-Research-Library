---
type: "source"
kind: "paper"
title: "The cross domain desktop compositor"
author: ["Beaumont, Mark","McCarthy, Jim","Murray, Toby"]
issued: "2016-12-05"
publisher: "Proceedings of the 32nd Annual Conference on Computer Security Applications"
link: "https://doi.org/10.1145/2991079.2991087"
doi: "10.1145/2991079.2991087"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The cross domain desktop compositor

**Provenance.** Original author-hosted [PDF](https://trustworthy.systems/publications/papers/Beaumont_MM_16.pdf), core architecture, prototype, formal analysis and limitations read through parallel reader; title page rechecked by note author. bib returns the short proceedings title; PDF subtitle is Using hardware-based video compositing for a multi-level secure user interface. No library full text: Crown Copyright2016, publication rights licensed to ACM; the printed reproduction grant is for Government purposes only, and no wider republication authorization was established.

**Who is behind it.** Beaumont and McCarthy are at Australia's Defence Science & Technology Group; Murray at University of Melbourne/Data61. Authors analyze their own prototype and threat model. No independent accreditation record included.

## Facts

- Original architecture requires "no trusted software" (Abstract). Original 2016 design: hardware-only predecessor, distinct from the later hybrid seL4 software design studied in COVERN. ^f1
- The verified design was modeled "at a relatively high level of abstraction" (§6, PDFp.7/proceedingsp.539). Original 2016 formal-analysis scope; video processing is abstracted (§6.1). ^f2
- The authors state "does not provide perfect security" (§10), and analyze keyboard replay, cursor/window and input-switching channels and user-confusion issues (§§6–7). Original 2016 limitations, not reports of an operational breach. ^f3

## Views

- Authors argue external hardware composition/switching shrinks the trusted base and should lower accreditation burden while integrating multiple domains (Abstract; Introduction). Low accreditation cost is an objective, not a reported certification invoice or completed accreditation. ^v1

## Summary

The CDDC combines display data from physically separate machines and directs keyboard/mouse input to the selected domain. Its trusted boundary is external to domain operating systems. A prototype and high-level information-flow analysis demonstrate a distinct way to obtain a usable multilevel desktop without trusting large desktop software stacks.

That contribution is narrower than an end-to-end certified product. The formal model abstracts video behavior and explicitly permits some switching-related information to flow. Human actions remain relevant: keyboard replay, pointer movement, malicious positioning and mode confusion can cause undesirable disclosures despite correct low-level switching. The paper analyzes such channels rather than claiming their complete removal.

This is the 2016 hardware architecture. The later seL4-based concurrent software implementation and its model-level proof belong to COVERN 2018; combining their properties without tracking versions would overstate what was built and proved. Neither source supplies a public completed CDDC certification with elapsed duration and cost.

## Key numbers

2016 publication. No numerical certification cost, completion time or security success rate verified.

## Methods and limits

Developer prototype plus high-level formal model and threat analysis; selected core sections read. Does not establish full implementation verification or government product approval.
