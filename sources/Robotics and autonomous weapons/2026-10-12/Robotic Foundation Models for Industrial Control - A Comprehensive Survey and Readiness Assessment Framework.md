---
type: source
kind: paper
title: "Robotic Foundation Models for Industrial Control: A Comprehensive Survey and Readiness Assessment Framework"
author: ["Kube, David", "Hadwiger, Simon", "Meisen, Tobias"]
issued: 2026-03-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.06749"
arxiv: "2603.06749"
accessed: 2026-10-12
license: "CC BY 4.0 (per the dot's draft; arXiv listing not re-checked)"
tier: 3
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Robot capabilities and production outlook"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Robotic Foundation Models for Industrial Control: A Comprehensive Survey and Readiness Assessment Framework

**Provenance.** An arXiv preprint (v1, 6 March 2026). The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` (verified, not retracted), read the abstract, the evaluation-method section (§8.1) and the validation and results tables with `fetch-source`, and checked all four quoted facts; all held. The per-model entries and the full 149-criterion catalogue were not read. Lowered from tier 2 to 3.

**Who is behind it.** David Kube and Simon Hadwiger (Factory Automation, Siemens AG) and Tobias Meisen (Bergische Universität Wuppertal). Siemens is an industrial-automation vendor, so the authors bring an industry integrator's view. Its commercial interest in which properties count as "industrial readiness" is not discussed. No funding statement was checked.

## Facts

- Scale: "we evaluate 324 manipulation-capable RFMs via 48,276 criterion-level decisions obtained via a conservative LLM-assisted evaluation pipeline" against "a catalogue of 149 concrete criteria" (Abstract). The judgments are GPT-5.1's readings of papers (§8.1), not robot trials. ^f1
- Conservative rule: "if a criterion was not supported clearly and in-scope by the paper, it was to be marked as not fulfilled" (§8.1). Missing documentation therefore counts as missing capability. ^f2
- Validation: across three expert-annotated papers, "the LLM reaches an accuracy of 0.966 and an F1 score of 0.762 for the positive (fulfilled) class" (N = 447; Cohen's κ = 0.744). Table 9's "All" row gives false-positive/false-negative rates of 1.9%/22.6%. ^f3
- Ceiling: the best models score about 0.11–0.12, "i.e. they satisfy roughly one out of ten catalogue criteria on average. Although possibly lower-bound, this pronounced ceiling effect is informative in itself". The top score is 0.12 for Gemini Robotics 1.5 (results section; Table 11). ^f4

## Views

- **Kube, Hadwiger and Meisen: integration matters more than benchmarks.** "progress towards industry-grade RFMs depends less on isolated benchmark successes than on systematic incorporation of safety, realtime feasibility, robust perception, interaction, and cost-effective system integration into auditable deployment stacks" (Abstract). ^v1
- **The authors: industrial maturity is limited and uneven.** "even the highest-rated models satisfy only a fraction of criteria and typically exhibit narrow implication-specific peaks rather than integrated coverage" (Abstract). ^v2
