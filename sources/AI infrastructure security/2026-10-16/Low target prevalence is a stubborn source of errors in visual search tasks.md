---
type: "source"
kind: "paper"
title: "Low target prevalence is a stubborn source of errors in visual search tasks."
author: ["Wolfe, Jeremy M.", "Horowitz, Todd S.", "Van Wert, Michael J.", "Kenner, Naomi M.", "Place, Skyler S.", "Kibbi, Nour"]
issued: "2007"
publisher: "Journal of Experimental Psychology: General"
link: "https://doi.org/10.1037/0096-3445.136.4.623"
doi: "10.1037/0096-3445.136.4.623"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Human security review, rare threats and warning decisions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Low target prevalence is a stubborn source of errors in visual search tasks.

**Provenance.** Seven-experiment follow-up found through the 2005 study's citation trail. Read the [published author PDF](https://search.bwh.harvard.edu/new/pubs/LongPrevalenceJEPGen07.pdf), concentrating on Experiments 1–2 and 6–7, pp.623–638. PMC returned a challenge. DOI bibliography verified.

**Who is behind it.** Brigham and Women's Hospital/Harvard visual-search researchers, supported by US government research funding. They test their own proposed mitigations in volunteers, not a deployed screening service.

## Facts

- Experiment 1a compared 1,000 trials at 2% prevalence with 200 at 50%; individual low-prevalence misses averaged 45%: "average error" (pp.625–628). Original 2007 laboratory results. ^f1
- Joint viewing reduced low-prevalence misses from 45% to 31%, while correct absent-response time increased from about 1,300 to 2,800 ms: "substantial cost in speed" (Experiment 1b, p.628). At 50% prevalence, about 2,000 ms became over 7,000 ms. These are response times for specified correct-negative trials, not total paid time per case. Original 2007 result. ^f2
- Enforced slowing in Experiment 2 did not remove the prevalence effect; Experiment 6 inserted six 60-trial bursts into 2,000 trials at 1% prevalence, retaining full feedback throughout: "did not work" (pp.628–629, 632–634). Original mitigation tests, 2007. ^f3
- Experiment 7 used 14 observers, initial 50% training, and 200-trial periods at 2% without feedback alternating with 40-trial 50% periods with feedback. Pooled miss rates were 21% versus 18%, and false alarms 13% versus 15%: "difference was not significant" (pp.634–635). Original 2007 results; lack of significance does not mean zero misses. ^f4

## Views

- Wolfe and colleagues attribute much of the effect to criterion adjustment rather than reduced sensitivity, and recommend testing high-prevalence retraining with feedback. They cannot specify the ideal burst length or durability of benefit (pp.635–638). ^v1

## Summary

The paper tests pairing observers, slowing responses, adding target classes and periodic retraining. Most variants preserve elevated low-prevalence misses. The promising treatment combines high-prevalence feedback periods with low-prevalence periods lacking feedback, and trades increased false alarms for fewer misses compared with a different group. It does not show that any injected test item protects all threat types, or that forced extra review time alone fixes errors.

## Key numbers

- Pairing: 45%→31% misses at 2%; about 1.3→2.8 seconds for correct negative decisions (p.628).
- Retraining: 21% versus 18% misses at 2% versus 50%, n=14 (p.635).

## Methods and limits

Experiment 7's printed trial accounting is internally inconsistent: five 200+40 cycles total 1,200 trials, whereas the text calls the main sequence 1,400 and the whole experiment 1,700, and reports 8.9% overall prevalence. Preserve the stated 2%/50% conditions; do not silently repair aggregate exposure. No numerical per-item timing is given for this successful condition in inspected prose. Comparison to Experiment 1a uses different observers. Archival full text wanted; published PDF copyright, no redistribution licence established here.
