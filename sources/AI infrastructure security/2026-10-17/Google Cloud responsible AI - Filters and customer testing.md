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
title: "Responsible AI"
author: ["Google Cloud"]
publisher: "Google Cloud documentation"
link: "https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/responsible-ai?hl=en"
tier: 3
license: "CC BY 4.0 (documentation text); Apache 2.0 (code samples)"
---

# Responsible AI

**Provenance.** Provider safety overview, followed from Vertex AI documentation to the current English Agent Platform URL. Read the main article, including limitations and recommended practices. No first-publication date established.

**Who is behind it.** Google Cloud product guidance, not independent validation or a model-specific fine-tuning audit.

## Facts

- **Serving-side tools:** the page describes "safety attribute scoring" to help customers test filters and set confidence thresholds (opening overview). As of 2026-10-17; original provider description. It does not identify a fine-tuning-job screening threshold or mandatory derivative-model release test. ^f1
- **Classifier limit, as stated:** "our safety classifiers are not applied" if input or output exceeds the model's maximum token limit (Model limitations → Length and structure of inputs and outputs). As of access; original general statement, not an experimentally verified bypass here. No specific model/token boundary is supplied in that paragraph. ^f2

## Views

- Google recommends "Perform safety testing appropriate to your use case" and configuring filters if required (Recommended practices), emphasizing customers' additional responsibilities beyond built-in safeguards. No quantified assurance is provided. ^v1
