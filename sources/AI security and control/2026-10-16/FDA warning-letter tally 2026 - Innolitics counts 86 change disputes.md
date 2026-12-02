---
type: "source"
kind: "post"
title: "A note too far. When a letter to file gets a warning letter instead."
author: ["Shrestha, Yujan"]
issued: "2026-07-17"
publisher: "Innolitics"
link: "https://innolitics.com/articles/Nihon-Kohden-Digital-Health-warning-letter/"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Regulatory change control for safety-critical systems"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A note too far. When a letter to file gets a warning letter instead.

**Provenance.** Original vendor analysis of a warning-letter corpus, found during targeted FDA searches. Read methods, counts, software table, caveats and remediation discussion. Its Nihon Kohden case was already in the library; this note concerns the distinct aggregate analysis. Source counts were not independently recreated.

**Who is behind it.** Yujan Shrestha writing for Innolitics, a medical-device software/regulatory consultancy. The article ends by selling change assessments and submissions. It uses AI classification without publishing validation details in the read text; commercial incentives favor emphasizing the cost of misclassification and the value of advice.

## Facts

- The author reports 5,712 unique warning letters since 2015 and says the team “ran AI classification across the full corpus” (introduction and corpus sections). Of those, 428 concern medical devices and 86 are categorized as modification oversteps. These are original **reported analysis results**, not independently verified FDA statistics, as of July 2026. ^f1
- The author classifies 18 of 86 as involving software:12 code/firmware changes and 6 expanded claims (corpus section). The source warns this is “not a census” of industry's wrong decisions (same section). Original author counts; units are letters, not inspected decisions. ^f2
- The software table includes a Cue Health EUA-change case and some letters in which software appears in quality-system allegations. A later paragraph calls a subset “seven” but lists six firms (software calibration discussion). Original text checked; inclusion categories and this internal mismatch limit confidence in the exact subset counts. ^f3

## Views

- Shrestha infers that the documented-no-new-submission pathway generally works from relatively few published rejections compared with an asserted large volume of internal decisions (boundary section). **This inference lacks an inspected-decision denominator** and does not follow from the enforcement count alone. ^v1
- Shrestha warns of nonpublic 483 resolutions and changes never inspected, and argues control-mechanism changes, new detection functions and intended-use expansion are recurring problem areas. These are vendor interpretations of selected enforcement cases, not measured causal or detection models. ^v2

## Summary

This is a rare located attempt to count change-submission disputes across many FDA warning letters. The reported funnel begins with 5,712 deduplicated letters, narrows to 428 device letters and then 86 letters concerning changes to already-cleared or approved devices. Eighteen are categorized as software-related, split between code/firmware modifications and expanded software claims. The article provides a table of cases, making it useful for finding the primary letters rather than relying on the aggregate alone.

The article acknowledges the crucial ascertainment problem: public warnings omit disputes settled at inspection-observation stage and changes never seen by an inspector. It nevertheless draws a broad favorable inference about the pathway's success. Without the total number and selection of inspected change decisions, that inference is unsupported by the tally. No linked machine-readable corpus, classifier prompts, human validation sample or error rates were located in the article text.

The software subset also spans heterogeneous legal and technical events. An EUA-scope violation is not an ordinary 510(k) letter-to-file decision; software mentioned in quality-system findings is not always the basis of a submission dispute. An internal seven-versus-six mismatch further counsels against treating fine-grained counts as precise. The most useful contribution is therefore a candidate enforcement-case inventory with explicit methodological reservations. Two primary letters were checked separately in this run: iRhythm 2023 and ICU Medical 2025; Nihon Kohden already has a library note.

## Key numbers

Author-reported:5,712 letters; 428 device-related; 86 modification oversteps; 18 software-implicated =12 code/firmware +6 claims (corpus section). No audit-decision denominator or classifier accuracy estimate.

## Methods and limits

AI-coded vendor corpus, no independent reproduction. Do not sum with the FDA Law Blog tally: likely overlapping underlying letters, different undocumented search/coding frames. No pooled rate or temporal trend adopted here.
