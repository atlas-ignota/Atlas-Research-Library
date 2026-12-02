---
type: "source"
kind: "report"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Human insider detection and timely containment","Insider threats and access controls at AI organisations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Justification of a Pattern for Detecting Intellectual Property Theft by Departing Insiders"
author: ["Moore, Andrew P","McIntire, David","Mundie, David","Zubrow, David"]
issued: 2013
publisher: "Carnegie Mellon University"
doi: "10.1184/R1/6575015.V1"
link: "https://kilthub.cmu.edu/articles/Justification_of_a_Pattern_for_Detecting_Intellectual_Property_Theft_by_Departing_Insiders/6575015/1"
report-number: "CMU/SEI-2013-TN-013"
---

# Justification of a Pattern for Detecting Intellectual Property Theft by Departing Insiders

## Provenance
Followed the CERT detection-pattern claim backward to its paper. Report PDF links failed; read the authors' PLoP conference edition at https://plopcon.org/proceedings/plop/2012/papers/06-moore.pdf . DOI helper matches the report title/byline; fields describe its 2013 report version, while findings below refer to the 2012 conference edition (title begins The Justification). No library full text: the first-page notice says republication/server posting/redistribution "requires prior specific permission." Later boilerplate is more permissive; the explicit restriction governs this copy.

## Who is behind it
CERT researchers developing their own mitigation-pattern library, supported by DOD. This is retrospective case modelling, not an installed detector trial.

## Facts
- Only 26 of 93 IP-theft cases qualified (§5, conference p.7). Selection required that "The insider had to have departed before the theft was discovered." Original analysis, 2012/2013; excludes espionage and many cases without timing. ^f1
- A geometric fit with parameter 0.02049 and 1,000 resamples predicts "almost exactly 70 percent" of last theft events in a 60-day pre-departure window (§6, pp.8–9). The goodness-of-fit p-value was 0.017, rejecting exact agreement with the theoretical distribution. Original retrospective model, 2012/2013; not observed prospective interception. ^f2

## Views
- Authors advocate intensified departure-related review, assuming harm mainly occurs after departure, continuous logging and advance departure notice (§4, p.6). Their stated uncertainty includes small sample and imperfect fit. ^v1

## Summary
The widely repeatable 70% claim is an estimated temporal coverage of last theft events among selected known thieves. It is not a detector's measured recall. Selecting only cases discovered after departure and assuming harm occurs afterward particularly limits transfer to an insider who can immediately export usable weights.

## Key numbers
- 26/93 codeable cases; 1,000 simulated resamples; 70%/60 days; fit p=0.017 (§§5–6; f1–f2).

## Methods and limits
Dates largely came from single records; no legitimate-worker comparison, false-alarm measurement or live interception test. An observable event inside a review window still needs correct interpretation and action.
