---
type: source
kind: report
title: "TRIED: Truly Innovative and Effective AI Detection Benchmark, developed by WITNESS"
author: ["Anlen, Shirin", "Wojciak, Zuzanna"]
issued: 2025-04-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.21489"
arxiv: "2504.21489"
accessed: 2026-10-19
license: "CC BY-NC-SA 4.0 (arXiv HTML v2)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Machine deepfake detector evaluation and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# TRIED: WITNESS real-world AI detection framework

## Provenance

WITNESS practitioner report, found through its July 2025 launch page; read [arXiv v2, 1 May 2025](https://arxiv.org/html/2504.21489v2), especially §§2–5 and recommendations, with PDF and checklist. The author styles her name “shirin anlen.” TRIED - WITNESS real-world AI detection framework - Full text. The later launch page's 36% case statistic was not found in this edition and is not imported as a measured error rate.

## Who is behind it

WITNESS media technologist shirin anlen and program consultant Zuzanna Wojciak. WITNESS operates the Deepfakes Rapid Response Force (DRRF), so these are direct operational observations alongside advocacy for accessible, transparent and equitable tools. The report evaluates the needs of journalists and human-rights defenders; it is not an independent commercial-product leaderboard. No numeric confidence is assigned to its recommendations.

## Facts

Case accounts are as reported in v2, 2025-05-01.

- DRRF began “in March 2023” and connects fact-checkers, journalists and civil society with media-forensics experts (§3, Background). Original institutional account, as of May 2025; the cited cases span earlier events. ^f1
- A suspected video of the Philippine president using cocaine could not be reliably checked: “The video’s poor quality rendered AI detection tools ineffective” (§5.1). This is the team's operational account, citing the underlying Facebook material, not verified proof of either authenticity or fabrication. ^f2
- In audio cases, “overlapping voices hindered the detection process” in a purported Indian politician–influencer call; loud music obscured artifacts in an alleged recording of Georgia's president (§5.1). Original practitioner account; case labels do not establish a representative false-negative rate. ^f3
- In Mexico, journalists tested an original image and a manipulated counterpart: tools produced conflicting outputs, “with one even identifying the original photo as manipulated” (§5.3). WITNESS reports that its expert-supported process resolved the manipulated image. The linked [original post](https://x.com/zeltzinjuareze/status/1762878195265638428/) was not independently read. ^f4
- Human interpretation changed an automated result: “it allowed the team to spot a false positive result produced by their deepfake detection tool” in a recording of Ghana's president (§5.6). This documents a detected failure within the workflow, not the overall frequency of false positives. ^f5
- The report distinguishes negative and positive evidence: “it is inherently more difficult to prove lack of manipulation than to identify manipulation” (§5.1), discussing an authentic Ghanaian vice-presidential-candidate video denied by the speaker. This is an operational assessment, without an independently reproduced ground-truth test in the report. ^f6

## Views

- Anlen and Wojciak recommend six linked dimensions: real-world performance; transparency/explainability; targeted accessibility; fairness; durability; and integration with wider verification (§5 and Annex A). Their reasoning is that correct model outputs alone do not ensure a usable, intelligible and locally relevant verification process. ^v1
- They recommend communicating abstention, quality limits and conflicting outputs, and supplementing detectors with human expertise and other verification methods (§§5.1–5.3, 5.6). They also advocate retirement protocols for unmaintained tools (§5.5). These are design recommendations informed by cases, not tested causal improvements. ^v2

## Summary

TRIED uses the experience of a brokered forensic service to challenge narrow definitions of detector effectiveness. Its cases include both manipulated media that tools fail to resolve and authentic media that tools or political actors wrongly cast into doubt. Compression, re-recording, overlapping speech, music, skin-tone representation and local language coverage affect whether technical analysis yields useful evidence. The report emphasizes that low-quality input may justify no conclusion at all.

The framework asks who can access tools, understand their outputs, supply relevant context, and obtain expert support. It also asks whether tools remain current and fit into existing newsroom verification. These considerations are important when a detector is expected to act as a fallback for content lacking provenance. A detector score is only one stage in that process.

Its evidence is descriptive and selected through DRRF referrals. Many case citations are social-media posts or archived media rather than published forensic reports. It does not supply a common labeled test set, systematic tool-by-tool confusion matrices, or a blinded comparison of analyst and detector performance. Cases shared with the Reuters Institute article and the Tamil Nadu reporting are related evidence, not independent replications.

## Key numbers

- DRRF launch: March 2023 (§3).
- Six evaluation dimensions (§5/Annex A).
- No general accuracy percentage or population error rate is established by the edition read.

## Methods and limits

Operational case descriptions and global practitioner consultations feed a normative checklist. Distinguish failed analysis, analyst disagreement, detector misclassification and subsequently resolved cases. The more than 40 cases/36% wording on the later [July 10 launch announcement](https://www.witness.org/ai-detection-global-benchmark-witness-2/) lacks a case denominator and coding protocol in the arXiv text read; it cannot be treated as an overall classification error rate.
