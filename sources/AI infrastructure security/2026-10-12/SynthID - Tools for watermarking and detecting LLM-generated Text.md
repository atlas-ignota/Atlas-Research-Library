---
type: source
kind: webpage
title: "SynthID: Tools for watermarking and detecting LLM-generated Text"
author: ["Google DeepMind","Google"]
publisher: "Google AI for Developers"
link: "https://ai.google.dev/responsible/docs/safeguards/synthid"
accessed: 2026-10-12
license: "CC BY 4.0; code samples Apache 2.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["LLM output watermarks, spoofing and removal"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SynthID: Tools for watermarking and detecting LLM-generated Text

**Provenance.** Official implementation guidance, read 2026-10-12; page last updated 2025-04-09. Found through the SynthID research trail. The linked Nature paper could not be opened in this browser; this note records the documentation only.

**Who is behind it.** Google explains its own product. Technical implementation guidance is primary; utility and robustness claims are vendor assessments.

## Facts

- SynthID Text is a "logits processor" after top-k/top-p sampling filters; "No additional training is required" (Watermark application). As of the dated page; original implementation description. ^f1
- Models sharing a tokenizer can share a watermark configuration and detector (Watermark detection), so a positive signal need not uniquely identify one model. Quote: "sharing a common watermark". As of the page; original specification. ^f2
- "thoroughly rewritten" or translated outputs may lose detector confidence (Limitations). As of the page; Google assessment, not independently measured here. ^f3

## Views

- Google describes probabilistic detection with an uncertain state and says the technique is not designed to directly stop motivated adversaries (Limitations). ^v1
