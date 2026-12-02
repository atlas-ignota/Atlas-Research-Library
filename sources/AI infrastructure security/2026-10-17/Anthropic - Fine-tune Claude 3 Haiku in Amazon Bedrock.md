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
title: "Fine-tune Claude 3 Haiku in Amazon Bedrock"
author: ["Anthropic"]
issued: "2024-07-10"
publisher: "Claude by Anthropic"
link: "https://claude.com/resources/articles/fine-tune-claude-3-haiku"
tier: 3
---

# Fine-tune Claude 3 Haiku in Amazon Bedrock

**Provenance.** Original provider launch article, found by following the old fine-tune-claude-3-haiku-ga reference. That anthropic.com URL now returns 404; the product article moved to Claude's site. Read the current article, including its November 1, 2024 general-availability update. These are versions of one launch announcement.

**Who is behind it.** Anthropic marketing its model and AWS distribution. Customer testimonials and task-accuracy demonstrations are not independent tests of malicious fine-tuning.

## Facts

- **Initial access:** launch supports "text-based fine-tuning with context lengths up to 32K tokens" in US West (Oregon) (Availability). As of 2024-07-10; original launch specification. ^f1
- **Later access milestone:** "generally available. (November 1, 2024)" (opening update). As of that update; original provider announcement, separate from preview launch. ^f2

## Views

- Anthropic claims its technique "preserves the Claude 3 model family’s low risk of harmful outputs" (Benefits → Safe and secure). It gives no adversarial training-data admission or post-training failure-rate evaluation in this article. The forum-comment moderation task measures a customer's classification task, not moderation of fine-tuning jobs. ^v1
