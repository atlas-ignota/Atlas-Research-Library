---
type: source
kind: report
title: "AGI and Lock-in"
author: ["Finnveden, Lukas", "Riedel, Jess", "Shulman, Carl"]
issued: 2022-10-08
publisher: "Forethought"
link: "https://www.forethought.org/research/agi-and-lock-in"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Catastrophe analyses of rogue AI deployments","AI surveillance cost and authoritarian control","Frontier AI policy priorities and strategy","Law-following AI and legal benchmarks","Automation, economic insecurity and democratic backlash","Compensation, welfare and political responses to automation"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AGI and Lock-in

**Provenance.** A long report first published on 8 October 2022 and revised on 11 March 2025, now hosted by Forethought. The EA Forum carries a copy (`forum.effectivealtruism.org/posts/KqCybin8rtfP3qztq/agi-and-lock-in`), not compared. Found through the vault's power-concentration research list (Cody Sumter's "AI Loss of Control Scenarios" project). A sub-agent read the 2025 text from the web page; the footnotes did not extract and only a few were checked in the HTML. I checked the quotes below against the saved text. Page numbers are not available, so locations are section numbers as reported by the reader.

**Who is behind it.** The page says Finnveden was lead author and did most of the work at FHI's Research Scholars Programme, and was working for Open Philanthropy at publication. Riedel began parts of it as an Open Philanthropy report. Shulman "contributed many of the ideas". Longtermist in stance, and it argues feasibility, not likelihood.

## Facts

- The report's hardware anchor is "Currently, it costs ~$10/h to rent 8 A100 GPUs" (§8.1). It associates these with 1e15–1e16 FLOP/s and hypothesizes brain-equivalent capability. 2022 prices; repeats Amazon, NVIDIA and Carlsmith estimates, whose original calculations were not independently verified in the 2026-10-12 cost pass. This is a reported hardware premise, not measured AGI surveillance. ^f1

## Views

- **The catastrophe: a locked-in institution, possibly totalitarian, lasting "for at least millions, and plausibly trillions, of years"** (abstract). The analysis covers "whether there's a danger of unscrupulous actors doing it" (§6.3). ^v1
- **AGI removes totalitarianism's main weakness, its human enforcers.** "If the regime's reliance on human supporters were eliminated, and critical functions were instead automated by AGI systems aligned with the institution's goal", that route to collapse "would be eliminated" (§3.4). ^v2
- **Conditional future affordability.** A dominant institution could assign an aligned AGI to each person (§8.1), under assumptions of cheaper computation and greatly increased wealth. This is not a measured present-day surveillance cost. ^v3
- **Physical requirements are modest and redundant.** Information can be stored in many places, so "in order for all information to be lost, destruction would have to be synchronized across the world" (§4.3). Energy sources would include "nuclear power or enough stored electrical or chemical energy to last for several years" (§7.1; sub-agent quote). ^v4
- **Time: lock-in can be bought gradually.** "Initially, a dominant actor might just invest enough in stability that it could expect to stay stable for a few decades" and extend from there (§2.2). The authors "do not argue that highly stable institutions would necessarily be feasible immediately after AGI is invented" (§1.1). ^v5
- **Confidence.** "More likely than not that a trillion-year stable society is possible", with feasibility "worth at least 20% subjective probability" (§1.3). ^v6
- **Residual weakness.** "Our main uncertainty here is about cybersecurity" (§8.2). ^v7

## Summary

The report argues that AGI makes extreme institutional lock-in technically feasible. Values can be stored digitally without drift. Aligned AGI can be kept on goal through resets, redundancy, majority votes and testing. A dominant institution with uncontested military and economic power can staff every critical function with aligned AGI and afford one-to-one surveillance of everyone else. The usual ends of regimes then stop working: coups, succession crises, invasion and disasters. The remaining threats are aliens, cybersecurity and unauthorized space travel.

The report is the main feasibility analysis behind "stable totalitarianism" as an end state. It does not trace that end state from a rogue deployment. It assumes the actor already dominates, and it says nothing about how much compute or time the takeover would need. It explicitly declines to analyze lock-in after an AI takeover. Its resource anchor is a human-brain-equivalent hardware scenario on 8 A100s at about $10 an hour in 2022. Its future-affordability argument depends on efficiency and wealth gains; it does not establish inexpensive current surveillance. Stolen weights are not discussed.

## Key numbers

- 8 A100 GPUs at ~$10/h, 1e15–1e16 FLOP/s, roughly one human brain (2022; §8.1; ^f1).
- Stability "for at least millions, and plausibly trillions, of years" (abstract; ^v1).
- At least 20% subjective probability that trillion-year stability is feasible (§1.3; ^v6).

## Methods and limits

- First-principles feasibility argument. No modelling, and no data beyond 2022 hardware prices.
- It assumes a dominant actor and aligned AGI. It does not address how an actor reaches dominance, or rogue and stolen AI.
- The footnotes could not be read from the extracted text.

## Cost qualification — codex-1, 2026-10-12

**Provenance of addition.** Read the live report's §§8–8.2, including its hardware-price paragraph. Underlying Amazon/NVIDIA/brain-equivalence sources were not independently validated. Preserved existing block IDs; qualified v3 and the summary's affordability interpretation.

**Library calculation.** 100 million continuously supervised people at the quoted scenario imply 800 million A100s and $8.76 trillion annually. This is an illustrative extrapolation, not a minimum necessary for control. Section 8.2 treats minimum control as more speculative and suggests less surveillance could suffice. Compare specialist workload costs in [[1 Billion Classifications]], [[Faster Whisper transcription with CTranslate2]] and [[Multi-Camera Tracking KPI - NVIDIA]].
