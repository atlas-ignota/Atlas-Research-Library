---
type: source
kind: webpage
title: "Gemini 4 Argon model card"
author: ["Google DeepMind"]
publisher: "Google DeepMind"
link: "https://deepmind.google/models/model-cards/gemini-4-argon/"
accessed: 2026-10-19
tier: 3
areas: ["AI infrastructure security"]
topics: ["Training compute declarations and estimation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
issued: 2026-10-13
status: unreviewed
standing: noncanonical
---

# Gemini 4 Argon model card - Training hardware disclosure

**Provenance.** Read Model Information, Model Data, and Implementation and Sustainability on the official card; searched the entire retrieved page for compute/FLOP quantities. Header says published 13 October 2026. Separate work: [[Gemini 4 Argon Safety and Security Report]].

**Who is behind it.** Google DeepMind describes its own model. Hardware and training-stage descriptions are developer disclosures; no independent compute measurement is supplied.

## Facts

- The card says "Gemini 4 Argon was trained using Google’s Tensor Processing Units" (Implementation and Sustainability, Hardware). As published October 2026; original declaration of hardware type. ^f1
- It describes pretraining and reinforcement learning but supplies no absolute FLOP total, accelerator count, chip-hours or duration in the retrieved card (Model Data; Hardware). Exact supporting section label: "Hardware". As read 2026-10-19; bounded document-negative established by reading and full-page term search, not proof no private declaration exists. ^f2

## Views

- Google describes TPUs as efficient and scalable for training (Hardware). This is developer framing, without a run-level resource quantity enabling independent verification. ^v1
