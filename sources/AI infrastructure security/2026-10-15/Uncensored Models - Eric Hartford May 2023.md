---
type: source
kind: post
title: "Uncensored Models"
author: ["Hartford, Eric"]
issued: 2023-05-15
publisher: "Eric Hartford / Quixi AI"
link: "https://erichartford.com/uncensored-models"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Uncensored Models

**Provenance.** Read the creator's article through its training/result discussion, plus the linked [WizardLM-7B-Uncensored card](https://huggingface.co/QuixiAI/WizardLM-7B-Uncensored/raw/main/README.md) and [hub history](https://huggingface.co/api/models/QuixiAI/WizardLM-7B-Uncensored/commits/main). HTML structured metadata supplies datePublished 2023-05-15T06:29:52Z and dateModified May 22; the visible article shows the latter update. Earlier dated model uploads independently establish availability. Old ehartford URLs now resolve within QuixiAI.

**Who is behind it.** Hartford creates and advocates for less restricted local models. This is firsthand development testimony, with a strong ideological preference for user control and composable alignment. His broad claims about model safety and political bias are opinions, not validated measurements.

## Facts

- Hartford describes filtering instruction data and retraining from the base model: "keep the rest" and "train the model with the filtered dataset" (strategy paragraph). Original creator account, visible May 22 revision; this is not recovery of a safety-trained frontier checkpoint followed by a timed removal experiment. ^f1
- He used "a 4x A100 80gb node from Azure" and recommends "at least 1TB" storage (training discussion). Original resource report, May 2023; neither consumer-hardware training nor weights alone. ^f2
- The runtime estimate is explicitly tentative: "After this completes (maybe 26 hours) it will not be done" (training discussion), followed by checkpoint-saving repairs. Original account, May 2023; 26 hours is not a measured end-to-end job or leak-to-uncensor interval. ^f3
- The model hub's retained history records "Upload LlamaForCausalLM" on 2023-05-04T20:31:51–52Z, followed by an "initial" commit at 21:00:20Z (hub commit API). Its current card describes removal of alignment/moralizing responses from training data. Original publication metadata and creator characterization; no independent safety result. ^f4

## Views

- Hartford advocates making alignment composable and retaining operator control. He presents removing refusal examples as a way to produce an instruction-following model without the inherited refusals; there is no comprehensive evaluation or stated uncertainty interval. ^v1

## Summary

This is a concrete early public LLaMA-family derivative advertised as uncensored. Retained May 4 uploads put an artifact approximately 62–63 calendar days after LLaMA's March 2–3 circulation, with a May 5 public creator announcement also found. Those dates are an upper bound on public availability of this particular derivative, not the first uncensored LLaMA output or an irreducible engineering delay. [[Early Unfiltered Vicuna - April 2023]] establishes an earlier April 5 artifact and contemporaneous reports of continuing refusals.

The method matters to the endpoint. Rather than removing a protected layer from leaked LLaMA weights, the creator retrained a base model on instruction data from which refusal-style examples had been removed. LLaMA itself was a pretrained foundation model. Some downstream instruction datasets had introduced refusal behavior inherited from their teacher model. Avoiding those examples during downstream training differs from undoing the complete safety training of an existing assistant.

The account names substantial GPU memory, storage, software and training data, and describes operational problems with checkpoint saving. Its tentative runtime is therefore especially unsuitable as a generic estimate of time from weight acquisition to a finished uncensored model. Finally, a model-card label and creator demonstrations of compliance do not establish a measured refusal rate, retained task competence or successful harmful action.

## Key numbers

- May 4, 2023 upload metadata; approximately 62–63 days after March 2–3 circulation.
- Creator's described run: four 80GB A100s, at least 1TB recommended storage, tentative 26 hours before additional checkpoint work (training discussion).

## Methods and limits

Firsthand but interested creator account, retained hub metadata and mutable card. No raw training log, acquisition time, systematic refusal benchmark or proof this was the earliest such derivative. The current article includes later user comments; they were not used as evidence.
