---
type: source
kind: paper
title: "Legislating World-Model-Based Planning with Legal Reasoning"
author: ["Waldner, Dylan","Kantaros, Yiannis","Governatori, Guido","Miikkulainen, Risto","Banifatemi, Amir"]
issued: "2026-09-14"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.15113"
arxiv: "2609.15113"
license: "arXiv.org perpetual non-exclusive license"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Legislating World-Model-Based Planning with Legal Reasoning

**Provenance.** Cognizant/university preprint, exact arXiv v1 HTML; primary simulated experiment. Reading scope: Read abstract, setup and targeted result/interpretation passages; code and figures uninspected.

**Who is behind it.** Cognizant Responsible AI/AI Labs, Washington University and Central Queensland listed. Authors advocate their legal-planning stack; no deployment validation.

## Facts

- Eight cube-pushing tasks and 50 variants each give "400 samples per agent"; cube rotation is locked (§5). (§5 experiment setup; as of 2026-09-14; original source). ^f1
- Modeling "perception uncertainty" with a cushion lifts social-agent abidance from 64.7% to 88.7%, while the oracle reaches 93% (§6, Q1/Q4). (§6 Q1 and Q4; as of 2026-09-14; original source). ^f2

## Views

- Waldner and colleagues distinguish false perceptual grounding from ambiguity in translating legal conclusions into geometry; they recommend better grounding and standardized law-to-constraint mappings. ^v1

## Summary

The planning paper connects legal reasoning to world-model-based action selection. Correctly stating a rule is only one link in that chain: the system must also perceive relevant circumstances, interpret the rule and predict consequences well enough to apply it. Evaluation should track each link and their combined failures. A planning demonstration does not establish that legal constraints will remain effective under unfamiliar environments or ambiguous instructions.

Waldner and colleagues distinguish false perceptual grounding from ambiguity in translating legal conclusions into geometry; they recommend better grounding and standardized law-to-constraint mappings.

Library assessment based on the imported draft and sampled checks: Rule enforcement cannot repair inaccurate state estimates automatically. Of 129 social-agent remedial triggers, 68 concern nonexistent violations. Enlarged safety margins do not absorb extreme errors.

Table 2 rescored trajectories under alternate interpretations; it did not rerun controllers. Social compliance spans 65.5–97.8% for that single rule, illustrating metric dependence rather than improved physical behavior.

Some environment signals use simulator ground truth, limiting deployment realism. Low reasoner latency does not establish fast end-to-end control. General statutes, contested interpretation, malicious agents and physical robots remain unvalidated.

Simulated fixed-rotation cube pushing with learned world model and Defeasible Deontic Logic. Several signals use ground truth. Alternate rule interpretations rescore trajectories rather than rerun control. No physical/general-law assurance.

Read abstract, setup and targeted result/interpretation passages; code and figures uninspected.

## Key numbers

- See Facts for the checked parameters and outcome definitions; no additional numerical claim is retained here.

## Methods and limits

Simulated fixed-rotation cube pushing with learned world model and Defeasible Deontic Logic. Several signals use ground truth. Alternate rule interpretations rescore trajectories rather than rerun control. No physical/general-law assurance.

## Source check

Two quoted draft facts were checked against the primary text. No material contradiction in the sampled quotations. Claims outside the documented reading scope were not all independently checked.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2609.15113v1)
