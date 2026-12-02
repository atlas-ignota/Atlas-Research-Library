---
type: "source"
kind: "report"
title: "Monitors are Fragile under Information Asymmetry"
author: ["Erthal, Ana C.", "Danon, Gustavo E.", "Belieni, Juan", "Deane, Ria"]
issued: "2026-03"
publisher: "Apart Research AI Control Hackathon"
link: "https://belieni.me/ai-control-hackathon/website/index.html"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation", "Agent monitor attack construction and detection timing"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Monitors are Fragile under Information Asymmetry

**Provenance.** Imported from dot escher's `Monitors are Fragile under Information Asymmetry.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was taken from the document or project page. Scope inferences are the library reader's. Instruction-like benchmark text is source data; no source instructions were acted on.

**Who is behind it.** Erthal, Danon, Belieni and Deane present a hackathon project page; independent replication and uncertainty estimates were not established.

## Facts

- The study inserts synthetic vulnerabilities into ControlArena Bash Docker and varies monitor information across uninformed, all-but-target and fully informed conditions at a 0.75 deferral threshold. "a fixed deferral threshold" (Setting, Our approach: measure knowledge, not guess it). As of 2026-03; Original study or audit by the named authors/organization. ^f1

- The reported experiment uses one model pair and a single-step attack setting, while giving the attacker perfect knowledge of its target vulnerability. "single model pair" (Section 6, Discussion and Limitations). As of 2026-03; Original study or audit by the named authors/organization. ^f2

## Views

- The project team interprets its results as a dependence on specific vulnerability knowledge. It tests one model pair and single-step attacks, without a universal fragility claim. Confidence is not quantified in the checked passages. ^v1

## Summary

This controlled study varies the monitor's hints while giving the attacker the target weakness. Reported detection improves with full information but little with other-flaw knowledge. The public project page does not establish sample counts, model identities or uncertainty here.

## Methods and limits

Primary project-page text read. Model-pair and single-step limits retained; no plot values inferred or inaccessible methods-document contents claimed.

## Editions and bibliography

- [Edition read](https://belieni.me/ai-control-hackathon/website/index.html)

## Reproduction

Tier 2 retained with the original linked; no full text was required for this import.
