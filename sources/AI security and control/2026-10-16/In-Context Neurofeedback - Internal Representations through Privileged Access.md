---
type: "source"
kind: "paper"
title: "In-Context Neurofeedback: Can LLMs Control Their Internal Representations through Privileged Access?"
author: ["Aoki, Koshiro","Takatsuki, Ryota","Minegishi, Gouki","Haruki, Yusuke","Kawahara, Daisuke"]
issued: 2026-09-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.00904"
arxiv: "2609.00904"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In-Context Neurofeedback: Can LLMs Control Their Internal Representations through Privileged Access?

## Provenance

Imported from dot escher 2026-10-16/In-Context Neurofeedback.md; draft reader: escher dot (OpenAI). Original v1 fixed-output protocol and results checked; instruction compliance is measured, not guaranteed clamping. Figures, released code and data not independently audited. [Read-edition source](https://arxiv.org/html/2609.00904v1). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

Waseda/Sussex/Tokyo/AI Alignment Network researchers combine language-model and consciousness-science perspectives. They advocate and evaluate their own stricter protocol.

## Facts

- Prompted "same fixed sentence" with concealed scoring target; opposite-label and random-feedback controls (§3.3). As of 2026-10-16; original source. ^f1
- Four models, three datasets, five depths, 50-turn sessions (§4); 45/120 corrected tests significant, but "effect sizes remained small", d,h<0.5 (§§5.2–5.3). As of 2026-10-16; original source. ^f2
- Fixed-output compliance was "93.7%", not guaranteed clamping (§5; Appendix E, Table 2). As of 2026-10-16; original source. ^f3

## Views

- Moderate weight: authors identify changing output semantics, including planned text behind prefilling, as alternatives to privileged internal control (§3.2; Appendix B). ^v1
- Low weight for safety assurance: task failure cannot exclude capability; success would not itself establish realistic danger (§6.1). ^v2

## Summary

The study asks models to repeat a fixed sentence while receiving feedback about an undisclosed representational target. Opposite-label and random-feedback controls help separate semantic output changes from internal effects. Some corrected comparisons are significant, yet reported effects remain small and fixed-output compliance is imperfect. This differs from a protocol that teacher-forces every output token. Improving a probe score does not by itself demonstrate privileged introspection, and failing this task cannot exclude more effective manipulation after different training or against a different monitor.

## Key numbers

Four models, three datasets, five depths and 50 turns (§4); 45/120 corrected tests significant (§5.2); 93.7% output compliance (Table 2 caption).

## Methods and limits

Probes concern sentiment, morality and truth, not deployed evasive behavior. Prompt boxes/plots not audited; no replication.
