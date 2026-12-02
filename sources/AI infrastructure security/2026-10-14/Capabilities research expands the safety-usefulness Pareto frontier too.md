---
type: source
kind: post
title: "Capabilities research expands the safety-usefulness Pareto frontier too"
author: ["Mallen, Alex"]
issued: 2026-10-02
publisher: "Redwood Research"
link: "https://www.redwoodresearch.org/blog/capabilities-research-expands-the"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI and R&D productivity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Capabilities research expands the safety-usefulness Pareto frontier too

**Provenance.** Redwood strategy post discovered while searching for a defensible distinction between safety and capability automation. Read the complete main text, both appendices and four footnotes using the supplied fetch helper and original web page. The page identifies Alex Mallen, October 2, 2026, and links the [original Redwood Substack publication](https://blog.redwoodresearch.org/p/capabilities-research-expands-the); the two are versions of the same work. The Substack rendering was not separately read.

**Who is behind it.** Alex Mallen writing at Redwood Research, which identifies itself as a nonprofit dedicated to AI safety and security. The post thanks safety researchers for feedback, especially Collin Burns. It is a personal conceptual argument, not an institutional empirical evaluation or funding assessment. It is skeptical of current frontier capability acceleration but considers conditional exceptions under strong restraint. No funding source is given on the page.

## Facts

- The page byline dates the argument "October 2, 2026" (byline). As of that date; original publication record, not a finding about technical separation. ^f1
- The model's safety axis is the "probability that the model doesn’t take over" (§1, graph notes). As of October 2026; original modeling choice. Appendix B expressly excludes effects on wider domestic and international politics from that axis. ^f2

## Views

- Mallen argues that defining safety research as expanding safe useful options includes much capability research. Inference optimization, for example, can support weaker trusted models and stronger control protocols, but can also support more aggressive training or deployment. One must predict which options developers actually choose, not only which become available (§1). ^v1
- Mallen considers some capability research potentially beneficial after credible commitment to hold capability or risk fixed, such as a leading project spending its lead on safety. He says current racing incentives do not meet those conditions and personally regards frontier-company capability work as probably harmful at present (§2). These are qualitative judgments without numerical confidence. ^v2
- Mallen cautions that research can transfer across purposes: interpretability can support later capability progress; algorithms developed during restraint can create a dangerous overhang if stolen or if racing resumes (Appendices A–B). He guesses the overhang concern is small to moderate under his conditional scenario, while acknowledging disagreement and uncertainty. ^v3

## Summary

The post identifies a problem with a seemingly attractive permission rule: allow research whenever it improves the safety attainable at a given level of usefulness. Nearly any successful capability improvement may pass that rule. Faster inference could enable a larger number of weaker, more trusted models, or more resampling in a control protocol. Better pretraining might reduce reliance on problematic reinforcement learning. The same improvements can also be spent on deploying more powerful systems.

Mallen proposes evaluating how the entire menu of available options changes developers' incentives. Under ordinary competition, improvements that make additional capability attractive can reduce the safety developers choose, even if safer alternatives also become available. With a credible commitment to maintain a ceiling and use the gains for safety, the conclusion can reverse. This is a conditional account of incentives, not a claim that capability and safety work are always indistinguishable.

Research-restriction question, the post warns against equating a project's safety label, defensible use case or improved safety benchmark with a capability boundary. The outputs may remain reusable for accelerating AI, and the researcher skills may serve both objectives. A policy needs to consider downstream adoption and transfer, alongside measurements of useful safety outcomes. However, the post provides no executable classification rule, research-automation benchmark, fine-tuning defense or demonstration that selective automation is impossible. Its claims are best used to frame evaluation and governance questions, with the technical evidence supplied by acquisition-resistance and system-composition studies.

## Key numbers

- No measured effect sizes, intervention budgets or performance thresholds.
- The comparison of 100 weaker parallel instances with one equivalently useful stronger model is an illustrative preference, not a measured safety ratio (§1).

## Methods and limits

Qualitative Pareto-frontier diagrams and examples. No estimated developer utility function, quantitative safety metric or experiment. Appendices acknowledge measurement error, developer irrationality, institutional politics, wider strategic effects and research spillovers. Its narrower immediate-system safety axis should not be substituted for total existential risk.
