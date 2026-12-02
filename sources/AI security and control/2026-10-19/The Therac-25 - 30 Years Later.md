---
type: "source"
kind: "paper"
title: "The Therac-25: 30 Years Later"
author: ["Leveson, Nancy G."]
issued: "2017-11"
publisher: "Computer"
link: "https://doi.org/10.1109/MC.2017.4041349"
doi: "10.1109/mc.2017.4041349"
accessed: "2026-10-19"
license: "CC BY-NC-SA 4.0 (MIT author-manuscript edition)"
tier: 1
areas: ["AI security and control"]
topics: ["Radiotherapy interlocks and corrective action"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Therac-25: 30 Years Later

**Provenance.** Reassessment by an original investigator, Computer 50(11), pp. 8-11. Read the [published PDF](https://docenti.ing.unipi.it/~a009435/issw/extra/therac30yrs_later.pdf) and MIT's [author manuscript](https://dspace.mit.edu/handle/1721.1/115298). DOI verified. MIT's public item/bundle API exposed the downloadable DOCX when the legacy bitstream link returned 429.

**Who is behind it.** Leveson is identified as an MIT aeronautics/astronautics professor and National Academy of Engineering member. She is a leading advocate of system safety and revisits her own influential investigation. This is expert retrospective argument, not a systematic audit of industry adoption or a new accident cohort; no funding disclosure found in this article.

## Facts

- The article deliberately reviews practice rather than re-investigating the incidents: "the specifics of the Therac-25 events are not detailed" (manuscript introduction; corresponding journal discussion p. 8). As of November 2017; original description of scope. ^f1
- Its later-radiotherapy evidence includes a 2010 New York Times investigation: "A Pinpoint Beam Strays Invisibly, Harming Instead of Healing" (reference 3, p. 11). As of 2017; explicit citation, not independent confirmation that each later accident involved removal of hardware interlocks. The cited article was not read here. ^f2

## Views

- Leveson says replacement of hardware backups with software persisted across medical devices, aircraft, nuclear plants and weapons, and argues protection against software faults should exist at system and software levels (pp. 8-9, Overconfidence in Software). This is expert assessment without a sampled prevalence estimate. ^v1
- She separates safety from reliability and compliance with software requirements: safe reuse depends on the physical/system context, while flawed requirements can survive correct implementation (pp. 9, 11). She recommends earlier hazard analysis and requirements development. ^v2
- She warns that probabilistic assessments can omit hard-to-quantify software/requirements failures and recommends designing for severe possibilities rather than relying on unsupported numerical reassurance (pp. 9-10). Her broad claims about accident histories are experience-based judgments, not a documented quantitative review in this short article. ^v3
- She praises FDA's initial response once the accidents were understood but criticizes later follow-through, standards updating and prevention emphasis (p. 11). This is Leveson's 2017 evaluation, not an official finding of a particular regulatory violation. ^v4

## Summary

Leveson revisits the original case's lessons across engineering, organizational learning and regulation. She argues that protecting against software error requires system design, not confidence that code meets its requirements. Hardware can constrain consequences of unsafe software commands, while software reused in another physical context can become dangerous despite extensive prior operation.

Her assessment is skeptical about progress. Defensive design, independent checks, informative interfaces, meaningful investigation and early safety requirements remain necessary. More logging alone does not identify dangerous trends. She also challenges risk numbers that exclude difficult failure mechanisms and standards that make particular analysis techniques mandatory or encourage minimum compliance.

The article is valuable as the original investigator's later judgment, with explicit limits: it does not count how frequently interlocks were removed, compare alternative architectures empirically, or establish the mechanism of every later radiotherapy incident it cites. Historical details should come from the 1993 investigation and original FDA documents.

## Key numbers

- Thirty-year retrospective; the six-patient historical reference repeats the original case, not six newly investigated cases (p. 8).

## Methods and limits

Short expert commentary with four published references. The MIT DOCX differs editorially from the journal PDF and contains draft reference-number errors and a Therac-35 typo. Full text below reproduces that explicitly licensed manuscript, preserving its wording and marking its cached page breaks; journal page citations above refer to the published edition.

The Therac-25 - 30 Years Later - Full text
