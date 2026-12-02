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
title: "Supervised fine-tuning"
author: ["OpenAI"]
publisher: "OpenAI API documentation"
link: "https://developers.openai.com/api/docs/guides/supervised-fine-tuning"
tier: 2
---

# Supervised fine-tuning

**Provenance.** Current provider documentation, fetched and read on 2026-10-17. No first-publication date established. Full source was readable; no full reproduction is retained because no redistribution license was established for this published library.

**Who is behind it.** OpenAI describes its own product. Direct operational knowledge, commercial incentives; this is neither an outside test nor a quantified provider robustness evaluation.

## Facts

- **Post-training gate:** assesses "across 13 distinct safety categories" after job completion (Safety checks → How we assess for safety). As of access; original provider statement. ^f1
- **Enforcement:** "OpenAI blocks the fine-tuned model from deployment" when a category fails its threshold (same section). Numerical thresholds and evaluation-set sizes are not given. As of access; original statement. ^f2
- **Feedback:** "events of type moderation_checks" expose category results/enforcement (How to pass safety checks). As of access; original documentation. ^f3
- **Access:** "The platform is no longer accessible to new users" (opening notice, line wrapping joined). As of access; original wind-down statement. ^f4

## Views

- OpenAI recommends customer use-case evaluations alongside its checks (Safety checks). No quantified confidence in conditional-behavior detection is provided. ^v1

## Summary

Training completion and permission to serve are separate boundaries. This page establishes an automatic category-based deployment veto and customer feedback, while leaving its robustness unmeasured. It cannot resolve whether an admitted encoding, trigger or preference-training attack would pass that veto today. Historical data moderation and continuing oversight are separate sources: [[OpenAI GPT-3.5 fine-tuning launch - Training-data moderation]] and [[OpenAI GPT-4o fine-tuning launch - Continuous safety evaluations]].

## Key numbers

- Thirteen categories (f1): advice; harassment/threatening; hate; hate/threatening; highly-sensitive; illicit; propaganda; self-harm/instructions; self-harm/intent; sensitive; sexual/minors; sexual; violence. These are the source’s labels, not disclosed test prompts or numerical thresholds.

## Methods and limits

Documentation snapshot; no submitted training job, private classifier inspection or present-day adversarial retest. Summary kept short; a permitted full-text route remains wanted.
