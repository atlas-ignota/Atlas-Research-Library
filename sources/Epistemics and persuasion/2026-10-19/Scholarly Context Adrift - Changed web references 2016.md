---
type: "source"
kind: "paper"
title: "Scholarly Context Adrift: Three out of Four URI References Lead to Changed Content"
author: ["Jones, Shawn M.","Van de Sompel, Herbert","Shankar, Harihar","Klein, Martin","Tobin, Richard","Grover, Claire"]
issued: "2016-12-02"
publisher: "PLOS ONE"
link: "https://doi.org/10.1371/journal.pone.0167475"
doi: "10.1371/journal.pone.0167475"
license: "https://creativecommons.org/publicdomain/zero/1.0/"
tier: 1
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web reference rot and archival coverage"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Scholarly Context Adrift: Three out of Four URI References Lead to Changed Content

**Provenance.** Primary publisher PDF, followed from the 2014 Hiberlink work. Read design, text similarity, sample selection, findings and limitations. The DOI helper surfaced a correction; read its one-page publisher PDF and verified DOI 10.1371/journal.pone.0171057. It corrects the Edinburgh affiliation, not the findings.

**Who is behind it.** Los Alamos National Laboratory and University of Edinburgh researchers specializing in web preservation and language technology. The article reports no specific funding and no competing interests. Several authors worked on the earlier study and the proposed preservation infrastructure.

## Facts

- Reuses 1,059,742 web-at-large URI references from STM articles published 1997–2012 and searches 19 archives: "19 web archives" (abstract p. 1; discussion p. 25). Original new analysis of a reused corpus, not independent replication of the 2014 sampling. ^f1
- Representative pre/post-publication snapshot pairs were found for 313,591 references: "313,591 (48.37%)" of the 648,253 successfully comparable pairs (p. 12). This is about 30% of the full reference set (discussion p. 26). Original archive-coverage result; 48.37% has a filtered denominator. ^f2
- Among the 241,091 references with representative snapshots and usable live text, 184,065 showed content drift: "76.35%" (pp. 19–20). Live text was checked in August 2015 (p. 22); the cited papers were 3–18 years old. Original conditional text comparison; not the percentage of web pages deleted. ^f3
- Representative pairs require the maximum score on all four selected similarity measures: "maximum score of 100" (p. 12). The content-drift comparison therefore uses a stringent unchanged-text endpoint, rather than a human judgment that every change invalidates a claim. Original method. ^f4

## Views

- Jones and colleagues call for deliberate capture plus robust links carrying archival information; archive search alone remains a best-effort recovery strategy when representative snapshots are lacking (pp. 27–28). ^v1

## Summary

This follow-up directly tests a gap in the 2014 study: whether still-reachable referenced pages actually retain their original textual content. It first searches nineteen archives for snapshots before and after each referencing paper's publication. Snapshot pairs that reach maximum similarity on four measures serve as evidence that the page content was stable around that time. Such pairs exist for about 30% of the original 1,059,742 references (pp. 12, 26; f1–f2).

Only references with both representative snapshots and usable live text enter the headline drift comparison. Of those 241,091 references, 184,065, or 76.35%, differ from their original context at the August 2015 consultation (pp. 19–22; f3). The number is therefore conditional on survival, successful processing and archive coverage. It is neither a 76% deletion rate nor an unbiased estimate for every web reference. The paper also discusses a broader reference-rot extrapolation, but explicitly acknowledges that extending this drift fraction to unrepresented references is unverifiable (p. 25).

Automated textual similarity enables scale and reproducibility but does not identify whether every observed change undermines the citing author's intent. The authors discuss this distinction and offer more lenient similarity ranges. They recommend embedding capture and robust citation into publishing workflows, rather than waiting for a future reader to recover a missing page. Because the underlying corpus is shared with Klein et al., the two publications supply different measurements of one evidence base.

## Key numbers

- 313,591 representative references out of 1,059,742 total; 241,091 with usable live text; 184,065/241,091 = 76.35% drift (pp. 12, 19–20, 26).

## Methods and limits

- The four measures are Simhash, Jaccard, Sørensen–Dice and cosine; requiring agreement favors verifiable unchanged-text pairs.
- No inference of factual falsification, malicious editing or total loss follows from a text difference. Citation date is approximated by publication date.

## Versions and correction

[Publisher correction, January 25, 2017](https://doi.org/10.1371/journal.pone.0171057): Edinburgh affiliation correction only. Retraction check returned false for both works. The corrected affiliation is already shown in the current article PDF read here.
