---
type: source
kind: paper
title: Harder to Ignore? Revisiting Pop-Up Fatigue and Approaches to Prevent It
author:
  - Bravo-Lillo, Cristian
  - Cranor, Lorrie
  - Komanduri, Saranga
  - Schechter, Stuart
  - Sleeper, Manya
issued: 2014-07
publisher: USENIX Association; SOUPS 2014
link: https://www.usenix.org/conference/soups2014/proceedings/presentation/bravo-lillo
original: https://www.usenix.org/system/files/soups14-paper-bravo-lillo.pdf
accessed: 2026-10-16
license: Author/owner copyright; personal or classroom copying permitted
tier: 2
areas:
  - AI security and control
  - AI infrastructure security
topics: ["Human security review, rare threats and warning decisions"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Harder to Ignore? Revisiting Pop-Up Fatigue and Approaches to Prevent It

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Matched both claimed denominators and the table. Artificial task establishes within-session habituation, not long-term security outcomes. AC+Delay and Reveal perform well in absolute terms but do not significantly improve exposure-change effects over control. The first-page copying notice permits personal/classroom copies; no broader redistribution license was established.

Read source: [original](https://www.usenix.org/system/files/soups14-paper-bravo-lillo.pdf).

## Who is behind it

CMU/Microsoft authors extend their 2013 experiment; NSF/ARCS-supported, not independent replication.

## Facts

- The experiment recruited "3,071 participants", of whom 2,567 finished; six interfaces crossed with four exposure schedules formed 24 between-subjects conditions (§§3–4, pp.107–108). Original Mechanical Turk experiment conducted May–June 2013, published 2014. ^f1
- Compliance means responding correctly on the "first test trial" after the changed instruction. One-versus-twenty-exposure counts were 50/106 versus 24/114 for Control, and 61/106 versus 59/107 for Swipe; low/high compliance-odds changes differed (likelihood-ratio p=0.0062; §4, Table 1). Original 2013 experiment; row/column alignment visually checked. ^f2

## Views

- Bravo-Lillo and colleagues distinguish high compliance after repetition from resistance to repetition, reasoning from the interface-by-exposure comparison; short-task results do not establish long-term security behavior. ^v1

## Summary

The experiment varies both dialog design and prior exposure, allowing a comparison of how compliance changes with repetition. Its primary outcome is the first response after an instruction changes, rather than a downstream security incident. The checked control and Swipe counts show why comparing exposure schedules matters: an interface can have a favorable absolute result without demonstrating the same change pattern. This extends the authors' earlier work rather than invalidating it. Attrition, task duration and the entanglement of repetition with time restrict application to persistent security warnings or AI-agent oversight.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

Artificial ten-minute paid-worker task; exposure count and time remain entangled. Attrition and interface burden constrain transfer. No actual compromise, long-term behavior or AI-agent remediation measured.
