---
type: "source"
kind: "webpage"
title: "Overview of Model Garden"
author: ["Google Cloud"]
issued: "2026-10-13"
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/model-garden/explore-models"
license: "CC BY 4.0; code samples Apache 2.0"
accessed: "2026-10-13"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Cloud-provider safeguards and enforcement coverage","Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Overview of Model Garden

**Provenance.** Current documentation reached through the former Vertex AI URL, now redirected to Gemini Enterprise Agent Platform. Read the model-security section.

**Who is behind it.** Google describes its catalog controls; it relies partly on Hugging Face scans. Vendor documentation, with no independent detection measurement.

## Facts

- Models flagged unsafe by Hugging Face scanning are "blocked from deployment in Model Garden" (Model security scanning). As of 2026-10-13; Google's original account of its deployment gate, repeating scanner results rather than auditing them here. [Original scanner documentation](https://huggingface.co/docs/hub/security-malware) was located; no scanner audit was performed. ^f1
- Suspicious models or those potentially executing remote code "can still be deployed" (same section). Same as-of date; original limitation. ^f2

## Views

- Google recommends reviewing suspicious models and offers customer organization policies to restrict model access (Model security scanning; Control access). Confidence unquantified. ^v1
