---
type: "source"
kind: "paper"
title: "Formal Verification of Partition Management for the AAMP7G Microprocessor"
author: ["Wilding, Matthew M.","Greve, David A.","Richards, Raymond J.","Hardin, David S."]
issued: "2010"
publisher: "Design and Verification of Microprocessor Systems for High-Assurance Applications"
link: "https://link.springer.com/chapter/10.1007/978-1-4419-1539-9_6"
doi: "10.1007/978-1-4419-1539-9_6"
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

# Formal Verification of Partition Management for the AAMP7G Microprocessor

**Provenance.** Publisher abstract, bibliographic metadata and references read by parallel reader; chapter itself not read. bib verified matching chapter. Subscription content; searched author/workshop routes but did not locate a legitimate open full chapter. The open 2004 paper is a separate earlier work, not a substitute full text.

**Who is behind it.** Rockwell Collins formal-methods researchers report their own AAMP7G work, in a Springer technical volume edited by Hardin. Developer account; abstract is insufficient to audit the proof or certification details.

## Facts

- Abstract describes proving that trusted microcode implements the separation specification "in accordance with EAL 7 requirements" (Abstract). Original authors'2010 description, not an independently inspected certification result or a claim that the entire guard was EAL7-certified. ^f1

## Views

- Authors present formalization of both a security specification and a processor implementation, together with validation against actual design/equipment, as the assurance route (Abstract). Their technical assessment; chapter-level arguments not independently read. ^v1

## Summary

The publisher abstract identifies this as the later, specifically AAMP7G account of partition-management verification. It combines a formal separation-policy description with an ACL2 implementation model and proof of conformance, then discusses how those formalizations were checked against real engineering artifacts and the device. The distinction between a proof over a model and evidence connecting that model to a delivered processor is central.

Only the abstract and metadata support this note. They do not establish a public certificate number, complete evaluated configuration, test results, project duration, price or all assumptions of the theorem. The abstract's EAL7 wording refers to requirements for the verification; it should not be silently converted into the same claim as a CC Portal certification report. The earlier 2004 paper supplies open technical detail about the predecessor work and an NSA correspondence review, with its own date and certification status.

## Key numbers

2010 chapter, pp.175–191; EAL7 requirements are named in the abstract. No verified time/cost figure.

## Methods and limits

Abstract-only reading. Full chapter remains an access gap; open routes tried without locating it.
