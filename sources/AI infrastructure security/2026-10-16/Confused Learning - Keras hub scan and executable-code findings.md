---
type: "source"
kind: "report"
title: "Confused Learning: Supply Chain Attacks through Machine Learning Models"
author: ["Walker, Mary","Wood, Adrian"]
issued: "2024"
publisher: "Black Hat Asia / Dropbox"
link: "https://i.blackhat.com/Asia-24/Presentations/Asia-24-Wood-Confused-Learning.pdf"
bib: "page"
tier: 2
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Confused Learning: Supply Chain Attacks through Machine Learning Models

## Provenance
Black Hat Asia 2024 presentation, found following scan-count citations. Read the actual deck's methods/results slides, physical PDF pp.39–54, with page mapping checked using the PDF viewer. Search snippets mention additional Protect AI totals that are not present in the extracted deck text; those were not used as facts. The deck cites JFrog's 100-model finding, which is recorded separately.

## Who is behind it
Mary Walker (threat intelligence) and Adrian Wood (red team) at Dropbox describe threat hunting and authorized security work. They do not sell the model-scanning product described. Their scan is exploratory, with a narrower final scope than their initial all-model ambition.

## Facts
- The final scan scope narrowed to Keras; the process polls HF public models, checks Lambda layers and extracts embedded code rather than assuming code is malicious (Scope / Assessment Process, physical pp.40–43). Exact anchor: “Check for Lambda layer”. Original practitioner methodology, as presented in 2024; exact crawl dates not specified. ^f1
- Of “the initial 1,296 models assessed”, 54 contained a bespoke code layer (Threat Hunt Results, physical p.50). The initial-round table lists 893 protobuf and 403 H5 models, within 11,412 assessed files (physical p.48); prose independently confirms the 1,296 denominator. Original scan, 2024 presentation, executable-code inclusion rather than malicious intent. ^f2
- The later pass found “24 new code-bearing models out of more than 3,000 assessed” (physical p.50); the preceding slide states 3,264 additional protobuf Keras models checked (physical p.49). Original update, dates described only as since the prior fall; these stages should not be combined into an all-hub prevalence rate. ^f3
- Among code-layer Keras models, “only six were found that contain attempts to execute code” (physical p.54). The examples include calculator/print demonstrations and download/command behaviors (physical p.53). Original manual assessment, 2024; not six independently confirmed hostile campaigns. The exact match between those six and initial/later stage denominators is not specified. ^f4

## Views
- Walker and Wood assess Keras protobuf models as not heavily poisoned in their sample, while warning that other formats and attacks differ (physical p.54). This is a practitioner assessment of their scan, not a general malicious-model prevalence estimate. ^v1

## Summary
The presentation gives an exploratory Keras-specific measurement rather than an all-format hub census. Researchers poll public HF content, inspect Keras metadata and extract Lambda code. The initial stage finds 54 code-layer models among 1,296 Keras artifacts; a subsequent protobuf pass finds 24 additional code-bearing models among over 3,000 assessed. The deck's file and model totals have different meanings and should remain separate.

The manual follow-up identifies six attempts at code execution, including clear demonstrations. This is stronger evidence than the presence of a Lambda layer alone, but it does not establish malicious intent or a campaign count. Its repeated JFrog 100-Pickle-model figure is secondary evidence and should not be added as a new discovery. The deck usefully shows how a large candidate set narrows through format selection, code extraction and behavior review; the incomplete stage linkage and unspecified crawl dates prevent a precise final malware rate. No signature adoption or quantitative scanner recall is measured.

## Key numbers
- Initial Keras stage: 54/1,296 code-bearing; later 24 additional code-bearing among >3,000 assessed (physical p.50; f2–f3).
- Six execution attempts among reviewed code-layer models; exact stage denominator unspecified (physical p.54; f4).

## Methods and limits
Practitioner threat hunt and manual disassembly. Table entries were checked against prose; no figure/image-only numerical claims used. Selection completeness and unique-file/model identities were not independently audited, and no payloads were executed here.
