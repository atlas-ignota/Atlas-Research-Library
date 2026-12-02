---
type: "source"
kind: "post"
title: "+1500 HuggingFace API Tokens were exposed, leaving millions of Meta-Llama, Bloom, and Pythia users vulnerable"
author: ["Lanyado, Bar"]
issued: 2023-12-04
publisher: "Lasso Security"
link: "https://www.lasso.security/blog/1500-huggingface-api-tokens-were-exposed-leaving-millions-of-meta-llama-bloom-and-pythia-users-for-supply-chain-attacks"
accessed: 2026-10-27
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# +1500 HuggingFace API Tokens were exposed, leaving millions of Meta-Llama, Bloom, and Pythia users vulnerable

## Provenance
Imported the Escher draft; complete original Lasso article read and its population, access and remediation wording sampled against the draft. No accounts, exposed tokens or repositories were accessed.

## Who is behind it
Lasso Security is a security vendor describing its own research. Its commercial incentives favor alarming exposure framing; reported validity and access were not independently tested in this import.

## Facts

- The November 2023 searches and API checks reportedly found "1681 valid tokens" and access to 723 organizations' accounts (What: Research Results, Key Findings; Why; How). Lasso also reports write permission for 655 users' tokens, with 77 linked to organizations; the mapping of that last count to units is ambiguous. Original vendor report, 2023-12-04. ^f1

- The article reports write access to "14 datasets", plus access to over 10,000 private models and over 2,500 associated datasets (Training Data Poisoning; Model and Datasets Theft). Original vendor report, 2023-12-04; claimed access does not establish observed malicious theft. ^f2

- Lasso says many notified recipients revoked tokens and removed code the "same day of the report" (Additional Finding). Original vendor statement, 2023-12-04; it does not supply that notification date or an independent post-revocation test. ^f3

## Views

- Lasso recommends improved token handling and access controls, arguing that exposed privileges can enable supply-chain interference (concluding recommendations). This is its risk assessment, not an observed malicious-compromise count. ^v1

## Summary
Lasso searched GitHub and HuggingFace material and reports checking whether discovered tokens were valid. Its counts concern several different populations: valid tokens, accessible organizational accounts, tokens with write privileges and resources reachable through them. They should not be added together or interpreted as a single victim denominator. The source describes potential access to private models and datasets and write access that could support model or training-data interference. Those are researcher-reported permissions, rather than an independently documented malicious theft or poisoning campaign. The remediation discussion says deprecated organization-token reading stopped working and many recipients acted on the day they received the report. It does not establish a publication-to-revocation interval or complete cleanup of derived access. The case is useful for model-hosting and machine-identity security, particularly the difference between a published exposure count and proof that old credentials are no longer usable.

## Methods and reading limits
Prose and footer checked; images and underlying accounts uninspected. Reproduction notice: plain "All rights reserved" and no reuse licence; footer says "All rights reserved." No full-text copy made.
