---
type: source
kind: article
title: "Spotting the deepfakes in this year of elections: how AI detection tools work and where they fail"
author: ["Anlen, Shirin", "Vázquez Llorente, Raquel"]
issued: 2024-04-15
publisher: "Reuters Institute for the Study of Journalism"
link: "https://reutersinstitute.politics.ox.ac.uk/news/spotting-deepfakes-year-elections-how-ai-detection-tools-work-and-where-they-fail"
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

# WITNESS detector tests for Reuters Institute

## Provenance

Original practitioner tests, article body and captions read; found through commercial-detector searches.

## Who is behind it

WITNESS staff, advocating accessible verification. Independent of detector vendors; overlaps with later TRIED evidence.

## Facts

As of February 2024 testing, reported 2024-04-15.

- February 2024 tests included Optic, Hive, V7, Invid, Deepware, Illuminarty, DeepID and an open image detector (introduction). Original convenience tests. ^f1
- Reducing resolution/editing an Obama deepfake produced “No Deepfake Detected”; cropping/scaling the circulated Pentagon-explosion image reversed its fake assessment (“How can you trick a detection tool?”). ^f2
- A re-recorded Biden robocall was “highly likely to be real”; its downloaded counterpart scored “74%” likely fake (same section/caption). These are tool outputs, not measured error rates. ^f3

## Views

- The authors reject a “one-stop solution”; combine detectors with contextual verification (“How understandable are the results?”). ^v1

## Summary

The examples show ordinary copying, editing and re-recording changing results. Inpainting and outpainting also passed as authentic. They establish specific failures, without a common labeled sample or tool-level ranking.

## Key numbers

- Tests conducted February 2024; published April 15.

## Methods and limits

No overall accuracy denominator. Many examples omit detector identity in prose. Scores lack demonstrated probability calibration; current products may differ.
