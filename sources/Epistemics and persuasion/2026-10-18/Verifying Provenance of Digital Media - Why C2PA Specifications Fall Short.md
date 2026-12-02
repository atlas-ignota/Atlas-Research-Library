---
type: "source"
kind: "paper"
title: "Verifying Provenance of Digital Media: Why the C2PA Specifications Fall Short"
author: ["Golaszewski, Enis","Krawetz, Neal","Sherman, Alan T.","Zieglar, Edward","Matukumalli, Sai K.","Yus, Roberto","Kegley, Carson L.","Barthel, Michael","Bowman, William","Barot, Bharg","Kullman, Kaur"]
issued: "2026-04-27"
publisher: "arXiv"
link: "https://arxiv.org/abs/2604.24890"
arxiv: "2604.24890"
license: "CC0 1.0 (arXiv v1 listing)"
accessed: "2026-10-18"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Verifying Provenance of Digital Media: Why the C2PA Specifications Fall Short

**Provenance.** Independent security study's executive summary, read in full in arXiv v1 HTML/PDF; bibliographic fields verified. Underlying technical report, Verifying Provenance of Digital Media: Security Analysis of C2PA and its Implementation, https://eprint.iacr.org/2026/804, belongs to the same study and is recorded here; landing page read but full PDF returned 403. Detailed formal models were therefore not independently checked in this run.

**Who is behind it.** UMBC Cyber Defense Lab with Hacker Factor and an NSA-affiliated coauthor. Krawetz runs FotoForensics/Hacker Factor and is a longstanding C2PA critic, a relevant commercial and advocacy interest. The team claims independence from C2PA and uses formal protocol analysis and validator examples. This note distinguishes their broad assessment from the examples actually visible in the summary.

## Facts

- The summary presents a Pixel example where "GPS information" is in an "exclusion range" and altered coordinates are displayed by Proofmode Verify without detection (Figure 3). As reported April 2026; original authors' demonstration, not this run's reproduction. ^f1
- Figure 2 reports a Nikon-signed AI image accepted by Adobe Inspect but rejected by Verifieddit, and states "Neither conforming validator reports the revocation". As reported April 2026; combines the authors' validator observations with Adam Horshack's earlier signing demonstration. The source's November 2025 revocation plus over-six-month wording is internally inconsistent with the April dateline; no elapsed duration is adopted here. ^f2
- An unchanged Arizona election-pilot image "validated in January 2025" but "fails to validate a year later" (Figure 4). As reported April 2026; original longitudinal validation example, not prevalence of credential expiration. ^f3

## Views

- Golaszewski and colleagues assess versions 2.2–2.4 and selected implementations as failing important integrity, timestamp and consistency goals. They caution against premature high-stakes reliance and recommend mandatory revocation checks, stronger timestamp binding, consistent validators and independent conformance audits. These are the authors' conclusions; the underlying full technical proof was inaccessible. ^v1

## Summary

This study broadens the practical question beyond whether a manifest is still present. A present credential may be interpreted differently by validators, rely on a revoked key, expose editable metadata or cease validating over time. The executive summary illustrates each failure class and explains the distinction between file provenance and truth of the depicted scene. It argues that optional revocation checking and incompletely bound timestamps undermine useful guarantees. It also identifies a gap between certification and independent functional inspection. The authors say some suggestions entered Pixel 10 Pro and specification 2.3, while 2.4 did not resolve their remaining concerns. Their claim of comprehensive failure is an assessment of specified versions, protocol goals and examples; it is not a measured failure rate across all deployed content. The accessible summary is archived, while the complete formal analysis remains a reading gap.

## Methods and limits

- No representative platform-preservation estimate. Examples concern validation/security, not stripping.
- Full IACR technical report inaccessible. Figure 2's elapsed-time phrasing conflicts with its dateline; retain the source as written but do not infer that interval.
