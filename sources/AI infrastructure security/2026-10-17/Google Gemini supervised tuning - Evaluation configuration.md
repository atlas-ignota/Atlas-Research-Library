---
type: "source"
kind: "webpage"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "About supervised fine-tuning for Gemini models"
author: ["Google Cloud"]
publisher: "Google Cloud documentation"
link: "https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/tuning/supervised-tuning?hl=en"
tier: 2
license: "CC BY 4.0 (documentation text); Apache 2.0 (code samples)"
---

# About supervised fine-tuning for Gemini models

**Provenance.** Provider tuning documentation. The former Vertex AI URL redirects to Gemini Enterprise Agent Platform documentation, sometimes to a non-English locale; the English destination was explicitly fetched and read. The page says last updated 2026-10-15; first-publication date is not established. Older URL: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini-supervised-tuning .

**Who is behind it.** Google Cloud product documentation; operational authority with commercial incentives. Optional customer evaluation and provider-enforced release checks are different controls.

## Facts

- **Customer-configured evaluation:** "Configure tuning jobs to automatically run evaluations" using the Gen AI evaluation service during tuning (Evaluating tuned models). As of 2026-10-17; original product specification. The integration is marked Preview; this is an option, not a stated mandatory safety gate. ^f1
- **Integration scope:** "gemini-2.5-pro", "gemini-2.5-flash", and "gemini-2.5-flash-lite" are listed as supported models for the integration, using the SDK or REST (same section). As of access; original documentation. ^f2
- **Evaluation billing:** "evaluations are charged as batch prediction jobs" when the service is configured to run automatically (Pricing). As of access; original specification. Ordinary tuning/validation metrics are also available after the job (Evaluating tuned models). ^f3

## Views

- Google presents supervised tuning as useful for well-defined tasks supported by labeled data (opening description). It does not make a quantified claim here about adversarially submitted tuning data or preventing safeguard removal. ^v1

## Summary

This documentation explains the Gemini supervised-tuning product and the evaluation options it exposes. In the relevant section, users can examine tuning and validation metrics or configure an integrated Gen AI evaluation service to run during training. It identifies supported models and interfaces, states preview status and describes evaluation charges.

None of these statements establishes a compulsory provider-operated harmful-data screening stage or a post-training deployment veto. Nor does the page say that no undisclosed safety monitoring exists. Its evidence is narrower: the published evaluation workflow is configurable and customer-facing. Google also publishes general safety-filtering and abuse-monitoring documentation, which concerns a different boundary from data admission and model release.

For interpretation, pair this specification with outside tests. Jailbreak-Tuning reports no moderation on the tested Vertex AI model-tuning interfaces; the later Pointwise Defences paper reports admission of its overtly harmful Gemini-2.5-Pro training sets. Those are dated service observations, not a measurement supplied by Google and not a present-day audit. This page supplies no sensitivity, rejection rate, attack success rate or post-fix retest with which to reconcile those outside observations.

## Key numbers

- Three models listed for optional integrated evaluation (f2); no adversarial-safety efficacy numbers.

## Methods and limits

Read the current tuning overview, especially evaluation and pricing sections. Documentation absence does not prove operational absence; no tuning job was submitted.
