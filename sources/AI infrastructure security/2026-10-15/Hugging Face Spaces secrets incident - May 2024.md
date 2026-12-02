---
type: source
kind: post
title: "Space secrets leak disclosure"
author: ["Hugging Face"]
issued: 2024-05-31
publisher: "Hugging Face"
link: "https://huggingface.co/blog/space-secrets-disclosure"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Space secrets leak disclosure

**Provenance.** Read the complete provider disclosure via fetch-source; found by searching AI-company intrusions.

**Who is behind it.** Affected platform's preliminary statement; no public forensic report or attacker attribution in this source.

## Facts

- Hugging Face detected "unauthorized access to our Spaces platform" and suspected a "subset of Spaces’ secrets" might have been accessed (opening). Original incident disclosure, as of May 31, 2024; secret theft is qualified as suspected. ^f1
- It had "revoked a number of HF tokens" (remediation paragraph) and introduced KMS for Spaces secrets (security improvements). Original provider response, same date. ^f2
- The provider reported the incident to law enforcement and data-protection authorities (closing). Exact phrase: "reported this incident" (penultimate paragraph). Original action report, same date. ^f3

## Views

- Hugging Face recommends refreshing keys and using fine-grained tokens. These are recommendations, without measured efficacy. ^v1
