---
type: source
kind: webpage
title: "Gemini Robotics On-Device 2 — Model Card"
author: ["Google DeepMind"]
issued: 2026-07-30
publisher: "Google DeepMind"
link: "https://deepmind.google/models/model-cards/gemini-robotics-on-device-2/"
accessed: 2026-10-12
tier: 3
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Robot capabilities and production outlook","Robot behaviour under latency and loss of link","Real-time robot inference and network delay"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Gemini Robotics On-Device 2: Model Card

**Provenance.** Google DeepMind's model card, "Published 30 July 2026". The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole card with `fetch-source` and checked all four quotes; all held. The performance chart's values were not extracted. Lowered from the dot's tier 1 to 3: a short developer card with no safety numbers.

**Who is behind it.** Google DeepMind describing its own model. The card reports that safety metrics were tracked but gives no figures. Most of the text says "Gemini Robotics On-Device" without the "2", so it is unclear which statements are specific to version 2.

## Facts

- What it is: a Vision-Language-Action model "based on our on-device Gemma models" and "Gemini Robotics 1.5 technology"; inputs are text, images and "robot proprioception as numerical values", outputs "Robot actions as numerical values" (Description; Inputs; Outputs; Architecture). ^f1
- Local inference: "The model allows for efficient on-robot inference and is trained to provide a general base for a variety of tasks on bi-arm robots" (Intended Usage). ^f2
- Distribution: "Gemini Robotics On-Device 2 is distributed only to Trusted Testers" (Distribution). As of July 2026; not generally available. ^f3
- Safety scope: "Because it has been evaluated primarily on standing bi-arm manipulation tasks, risks associated with mobile platforms or whole-body control are outside its current scope"; safety evaluations tracked "collision rates, motion quality, and out-of-distribution robustness", and no values are reported (Safety Evaluations, Risks and Mitigations). ^f4

## Views

- **Google DeepMind: safety should be layered around the VLA.** "We recommend a layered approach to safety: interfacing VLAs with Embodied Reasoning models for high-level semantic safety; using low-level controllers for collision-free motion planning, balance and force control, and implementing hardware-specific functional safety mechanisms" (Safety section). ^v1
- **Google DeepMind: version 2 learns new platforms faster.** On "novel platforms introduced exclusively during post-training", version 2 "exhibits faster and more efficient learning and achieves a significantly higher final success rate" than version 1 (Results). No figures are given in the text. ^v2
