---
type: "source"
kind: "paper"
title: "A Security Alert Investigation Tool Supporting Tier 1 Analysts in Contextualizing and Understanding Network Security Events"
author: ["Kersten, Leon", "Darré, Santiago", "Mulders, Tom", "Zambon, Emmanuele", "Caselli, Marco", "Snijders, Chris", "Allodi, Luca"]
issued: "2024-12-09"
publisher: "2024 Annual Computer Security Applications Conference (ACSAC)"
link: "https://doi.org/10.1109/ACSAC63791.2024.00076"
doi: "10.1109/acsac63791.2024.00076"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Human security review, rare threats and warning decisions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A Security Alert Investigation Tool Supporting Tier 1 Analysts in Contextualizing and Understanding Network Security Events

**Provenance.** Follow-up to SOUPS 2023, read through [author-hosted publisher PDF](https://zambo99.github.io/publication/acsac2024/acsac2024.pdf), especially §§3.2/5–6, pp.892–900. DOI bibliography verified. University cover supplies March 2025 repository publication date; the conference DOI date above identifies the work.

**Who is behind it.** Eindhoven/Siemens-affiliated researchers, NWO support, evaluating their own AISS contextualization tool with a collaborating SOC. Analyst and student experiments must be kept separate.

## Facts

- Four working analysts made 40 judgments of 20 unique alerts, ten interesting and ten not interesting; every alert received two judgments (§§3.2/5). Positive judgment prevalence is 50%. They made four errors, three on positives: "3 out of the 4 misclassifications" (§5.2, p.896), giving derived positive misses 3/20=15% and false alarms 1/20=5%. Original 2024 conference experiment. ^f1
- Median investigation lasted ten minutes, range 3–44; positive median 16.5 minutes, negative seven minutes: "overall median" (§5.2, p.896). Think-aloud review, not production telemetry. Original 2024 result. ^f2
- A separate 54-student experiment used three alerts, one positive (33.3% prevalence), with no significant tool-related classification improvement (§6, pp.899–900): "Table 3". This is not the working analysts' error/time sample. Original 2024 experiment. ^f3

## Views

- The authors regard contextual guidance as useful for reasoning and understanding. Three of four analyst mistakes were attributed to experimental differences such as historical services no longer being active, complicating attribution to ordinary analyst failure (§5.2). ^v1

## Summary

Unlike studies reporting only volume or satisfaction, this pairs human errors with investigation time. It measures a small, positive-heavy analyst exercise using a support tool. Its 15% positive miss estimate has only twenty positive decisions, and the 16.5-minute positive median includes verbalization and task-specific context gathering. A separate student comparison cannot establish the tool's causal impact on professional catch rates.

## Key numbers

- Professional sample: 50% positive, 3/20 misses; positive median 16.5 minutes, negative seven (p.896).
- Four analysts, twenty unique alerts, forty judgments.

## Methods and limits

No low-prevalence manipulation or independent field-miss census. Verbalization, old alert data and tool familiarity affect timing. **Full text unavailable:** the inspected university edition says "You may not further distribute the material" (cover). Only a bibliographic source note and short quotations are retained.
