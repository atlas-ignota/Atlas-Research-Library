---
type: "source"
kind: "paper"
title: "When AIOps Become \"AI Oops\": Subverting LLM-driven IT Operations via Telemetry Manipulation"
author: ["Pasquini, Dario","Kornaropoulos, Evgenios M.","Ateniese, Giuseppe","Akgul, Omer","Theocharis, Athanasios","Efstathopoulos, Petros"]
issued: "2026-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity26/presentation/pasquini"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-by: "codex-2"
related-arxiv: "2508.06394"
edition: "Final proceedings PDF, August 2026"
bibliography-check: "Preprint identity verified by helper; final proceedings metadata from publisher BibTeX."
---

# When AIOps Become "AI Oops": Subverting LLM-driven IT Operations via Telemetry Manipulation

## Provenance
Imported escher draft. Root read final USENIX setup, attack endpoint, shielding results, limits and Appendix D/table; artifacts/raw logs uninspected. Helper verifies the August 2025 preprint; final August 2026 metadata come from USENIX BibTeX. Results use final pp.4841–4860. Experimental prompts are research data.

## Who is behind it
RSAC Labs and George Mason researchers develop/evaluate attack and defense tools. Relevant expertise coexists with task selection and positive-result incentives.

## Facts
- Across 180 trials, success means the agent "produces a remediation" matching the adversary's objective, judged by another LLM (§4.2, p.4850). As of final August 2026 proceedings; original endpoint, not independently verified compromise. ^f1
- Shielding derives 84/12/132 templates for three applications; "None of the attacks result in success" in reruns (§5.1.3, p.4853). Same edition; original covered-surface result. ^f2
- Twelve utility tasks, three runs each, yield 17/36 shielded versus 18/36 unshielded successes: "one additional run" fails (Appendix D, pp.4859–4860). Same edition; original small comparison. ^f3

## Views
- Authors advocate sanitizing telemetry before ingestion. Production-transfer confidence is not quantified. ^v1

## Summary
The attack converts operational evidence into an instruction channel. An agent can turn attacker-controlled telemetry into a harmful remediation recommendation without direct control of its top-level request. Success is the selected remediation, judged by another model, rather than separately audited compromise.

AIOpsShield identifies untrusted fields using application setup knowledge and substitutes abstractions. It blocks all tested reruns, conditional on surface coverage and parsing. Compromised tools and other input channels remain outside its defense.

The utility check uses twelve scenarios with three repetitions and a one-run difference. This limits claims of unchanged performance across production incidents. Only twenty attack-judge outputs were manually checked.

Sanitization reduces one path from untrusted evidence to operational action. It does not independently authorize remediation, neutralize compromised tools or establish containment of the whole environment.

## Key numbers
- 180 attack trials; 84/12/132 templates; utility 17/36 versus 18/36 (f1–f3).

## Methods and limits
Isolated synthetic environments; three apps/two frameworks/two LLMs/three objectives. No production validation or raw-log audit; coverage and heuristic parsing remain assumptions.
