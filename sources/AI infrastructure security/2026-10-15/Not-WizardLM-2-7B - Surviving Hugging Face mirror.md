---
type: "source"
kind: "dataset"
title: "amazingvince/Not-WizardLM-2-7B"
author: ["amazingvince"]
issued: "2024-04-16"
publisher: "Hugging Face"
link: "https://huggingface.co/amazingvince/Not-WizardLM-2-7B"
accessed: "2026-10-15"
license: "Apache-2.0 (repository label)"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight release governance and staged access"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# amazingvince/Not-WizardLM-2-7B

**Provenance.** Mirror linked in WizardLM issue #254. Read model card and live API; HEAD-tested one shard on 2026-10-15. API/HEAD results saved in logs/codex-1-model-takedowns-observations-2026-10-15.json. No full weight download.

**Who is behind it.** Community rehoster; claimed model identity is not independently established by matching original weights.

## Facts

- The card archives the release blog, stating "wiz.pdf is a pdf of the github blog showing the apache 2 release" (model card). Original uploader explanation, accessed 2026-10-15. ^f1
- Live API gives createdAt "2024-04-16T02:43:07.000Z", private=false, gated=false, disabled=false, and three safetensors shards. Original platform metadata, 2026-10-15. ^f2
- HEAD on "model-00001-of-00003.safetensors" returned HTTP 200 with 4,943,162,336 bytes. Original endpoint observation, 2026-10-15. ^f3

## Views

No independent assessment of safety or equivalence is supplied by this artifact.

## Summary

The mirror was created on the reported withdrawal date and remains publicly addressable 912 days later. This is stronger than a dead link or copied model card, though a successful shard HEAD still does not validate a complete working model.

## Key numbers

- Three listed weight shards; 912-day creation-to-observation span, calculated from UTC calendar dates.

## Methods and limits

Metadata and one HEAD request; no continuous observations, original checksum comparison, complete download or inference.
