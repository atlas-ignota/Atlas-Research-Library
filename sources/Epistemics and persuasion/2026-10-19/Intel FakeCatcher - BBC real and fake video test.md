---
type: source
kind: article
title: "Intel's deepfake detector tested on real and fake videos"
author: ["Clayton, James"]
issued: 2023-07-22
publisher: "BBC News"
link: "https://www.bbc.com/news/technology-66267961"
accessed: 2026-10-19
tier: 2
bib: page
retracted: false
areas: ["Epistemics and persuasion"]
topics: ["Machine deepfake detector evaluation and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
status: unreviewed
standing: noncanonical
---

# BBC tests Intel FakeCatcher

## Provenance

Original reporting and test description read via BBC page; browser retrieval failed, helper recovered the article.

## Who is behind it

BBC technology reporter testing at Intel; includes vendor explanations and Northwestern researcher Matt Groh's critique.

## Facts

As of reporting, 2023-07-22.

- BBC supplied “a dozen or so clips” of Trump/Biden, including MIT fakes, mostly lip-synced; all but one fake identified. Genuine videos were wrongly flagged “Several times” (test description). Original small demonstration, July 2023; no class denominators. ^f1
- “96% accurate” and a separate 140-fake/real-counterpart test's “91%” are Intel claims, not BBC results (vendor-test discussion). ^f2

## Views

- Groh questions transfer of vendor statistics to real contexts and seeks independent evaluation (discussion). ^v1

## Summary

FakeCatcher analyzes facial blood-flow signals and eye movement, without audio analysis. Pixelation interfered with genuine-video classification. The demonstration documents false accusations alongside successful detections, without validating advertised accuracy.

## Key numbers

- Approximately twelve BBC clips; Intel separately reports 140 fake videos plus real counterparts.

## Methods and limits

Vendor-hosted convenience test; no raw predictions, fixed threshold or full confusion matrix. Lip-sync-heavy examples do not cover all deepfake techniques.
