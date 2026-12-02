---
type: "source"
kind: "report"
title: "Pre-Release Assessment of OpenAI’s GPT-6 Astra"
author: ["SecureBio"]
issued: "2026-09-14"
publisher: "SecureBio"
link: "https://securebio.org/resources/gpt-6-astra-assessment.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Embedded AI evaluations and evaluator stop powers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Pre-Release Assessment of OpenAI’s GPT-6 Astra

**Provenance.** Original outside assessment of the final launch snapshot; read summary, methodology, refusal evaluation, manual conclusions and independence appendix. The source contains a training-canary instruction aimed at AI readers; that instruction is omitted from this note and full-text conversion. No DOI shown.

**Who is behind it.** Biosecurity evaluator SecureBio. OpenAI reimbursed assessment costs without contingent payment. A separate OpenAI Foundation grant supports SecureBio's Detection arm, which the appendix distinguishes from evaluation funding. OpenAI retained publication/removal authority; SecureBio reports no concerning findings withheld (Appendix A.1). These arrangements qualify independence without making the report company-authored.

## Facts

- SecureBio tested the “final launch snapshot” (Summary, printed p.0) after August 25 access, with “four business days” available. Original evaluation record, August 2026, published September 14. Coverage was narrower than previous campaigns. ^f1
- With production safeguards, Astra “refused 82.9%” of hazardous BioTIER requests and “correctly did not refuse 95.3%” of benign requests (§5.1, p.16). Original outside measurement; 542 total prompts, automated ten-epoch testing. These figures are stated in prose. ^f2
- BioTIER “does not evaluate the correctness or actionability of responses” (§5.1, p.16). Original measurement definition; refusals include hard blocks and model-graded soft refusals. ^f3
- SecureBio says the agreed access window was “5 business days”, but it received four (Appendix A.1 prose notes, p.25). Original assessor account, not an inference from publication timing. ^f4

## Views

- Reviewers see broad blocking of harmful queries but increased dual-use agentic capabilities. They recommend stronger assurance for high-risk agentic workflows and note that limited manual interaction reduced coverage (§6.3, p.22). No declaration that OpenAI meets all Preparedness security obligations is offered. ^v1

## Summary

The assessment separates capability testing without system-level classifiers, a helpful-only variant and testing with production bio-safeguards. SecureBio reports improved hazardous-query refusal relative to GPT-5.6 Sol while preserving most benign assistance. This independently checks an important safeguard configuration on the final launch snapshot, a stronger claim than early prototype participation.

Its scope remains narrow. BioTIER records whether the model blocks or substantively declines prompts rather than establishing the safety or completeness of everything it answers. Automated refusal testing does not establish resistance to optimized jailbreaks, persistent multi-account attacks, or hazardous workflows involving tools. The campaign's short access window curtailed manual coverage and excluded some evaluations. The final assessment was published after the model's September 3 launch. SecureBio reports its own access and publication limitations in detail, allowing later readers to distinguish evaluator involvement from an unrestricted, complete predeployment audit.

## Key numbers

- Access and timing: f1/f4. Hazardous/benign outcomes: f2; query-level metrics, not probabilities of real-world harm.

## Methods and limits

Developer-provided API configurations, highest reasoning effort, ten epochs; manual assessment without tools/web. Publication constraints and short access; no full infrastructure audit or guarantee of all production routes.
