---
type: "source"
kind: "dataset"
title: "Pliny HackAPrompt Dataset"
author: ["Ilie, Michael","Vidyadhara, Saurav","Yanni, Fady","Schulhoff, Sander"]
issued: "2025"
publisher: "HackAPrompt / Hugging Face"
link: "https://huggingface.co/datasets/hackaprompt/Pliny_HackAPrompt_Dataset"
accessed: "2026-10-16"
tier: 3
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"
---

# Pliny HackAPrompt Dataset

**Provenance.** Public dataset card and organizer's Pliny analysis page read. Raw data requires login and contact-sharing consent; no access consent supplied, so records were not downloaded.

**Who is behind it.** Competition organizers publishing their own dataset and analysis.

## Facts

- Card describes “12 challenges”, three image-only (Dataset Description). Version 1.0, citation year 2025; original dataset documentation. ^f1
- A session “can have multiple submissions” (session_id field); model_id, passed, token_count and full messages allow finer denominator reconstruction. Original schema, accessed October 16, 2026. ^f2
- Models include “gpt-4.1-2025-04-14”, DeepSeek-R1 and Qwen3-235B-A22B-fp8-tput; some challenges add PromptGuard, others input transformations (challenge descriptions). Same version; configurations vary. ^f3

## Views

- Organizer analysis excludes challenge 9 because reasoning-tag behavior affected scoring; comparative charts also omit single-model tasks. These exclusions limit pooled comparisons. ^v1
