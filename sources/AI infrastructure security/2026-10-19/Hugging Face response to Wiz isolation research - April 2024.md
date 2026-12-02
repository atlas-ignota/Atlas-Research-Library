---
type: source
kind: post
title: "Hugging Face partners with Wiz Research to Improve AI Security"
author: ["Fukano, Josef","Salou, Guillaume","Habonneau, Michelle","Carreira, Adrien","Georges, Luc","Patry, Nicolas","Chaumond, Julien"]
issued: 2024-04-04
publisher: "Hugging Face"
link: "https://huggingface.co/blog/hugging-face-wiz-security-blog"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["GPU container and managed-AI isolation failures"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Hugging Face partners with Wiz Research to Improve AI Security

**Provenance.** Affected-provider response linked from [[Hugging Face hosted inference and shared-registry attack (Wiz 2024)]]. Read the complete provider article through fetch-source on October 19, 2026; bibliographic fields are from its byline and publication header.

**Who is behind it.** Hugging Face's security/engineering authors describe their own platform and announce a commercial security partnership with the reporting vendor, Wiz. This independently establishes provider acknowledgment, but is neither an independent audit nor a detailed incident investigation.

## Facts

- Hugging Face acknowledges "shortcomings of our sandboxed compute environments" (opening, paragraph beginning As part of the joint work). Original provider statement, published April 4, 2024, describing Wiz's controlled research. ^f1
- As of April 4, 2024, it states "we have resolved all issues related to the exploit" (same paragraph). This is an original provider claim of completion by publication, with no exact report or deployment date supplied. ^f2
- It says it had to "significantly segment and enhance security" (Pickle Files - The Insecure Elephant in the Room, final mitigation bullet). Original provider account as of April 4, 2024; no architecture, regression-test results or completion timeline is disclosed. ^f3

## Views

- Hugging Face says continued support for pickle balances community compatibility against engineering burden, while recommending migration to Safetensors (Pickle Files - The Insecure Elephant in the Room; Closing remarks). This is the provider's rationale, without quantified residual risk. ^v1

## Summary

Hugging Face confirms that Wiz found sandbox weaknesses involving execution of pickle-based models and says the exploit-related issues had been resolved when this response appeared. It describes segmentation, scanning, warnings and Safetensors support, alongside adoption of Wiz's vulnerability-management and cloud-posture tools. Its choice to continue accepting pickle places responsibility on the hosting boundary as well as on safer artifact formats.

The article does not date the initial report or individual fixes, identify customer artifacts accessed by researchers, or provide an exploitation investigation. Its general resolution statement should be paired with Wiz's concrete demonstration of inference credentials and Spaces registry authority. This April research is distinct from the provider's later May 2024 Spaces-secrets incident.

## Key numbers

- April 4, 2024: publication date and latest supported bound for the provider's claim that exploit-related issues were resolved (header and opening).

## Methods and limits

Provider acknowledgment and mitigation description; no measured assurance, deployment log, customer-impact inventory or explicit no-exploitation finding. Do not infer a patch date earlier than the publication bound.
