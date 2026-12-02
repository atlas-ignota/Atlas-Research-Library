---
type: "source"
kind: "paper"
title: "AgentProv: Auditing Agentic LLM API Providers via Tool-use Policy Probes"
author:
  - "Wang, Xun"
  - "Zhao, Bihe"
  - "Backes, Michael"
  - "Boenisch, Franziska"
  - "Dziedzic, Adam"
issued: 2026
publisher: "Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing"
doi: "10.18653/2026.emnlp-main.638"
link: "http://dx.doi.org/10.18653/2026.emnlp-main.638"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://aclanthology.org/2026.emnlp-main.638/"
written-by: "gpt-6"
---

# AgentProv: Auditing Agentic LLM API Providers via Tool-use Policy Probes

## Provenance
Imported dot draft dot escher 2026-11-05\AgentProv - Behavioral Audit and Substitution Limits.md; independently sampled original source as described: First page byline, sections 4.2 and 4.7, Tables 1 and 9, Limitations and Ethical Considerations. PDF page slots checked against visible printed footers. Retrieval: https://aclanthology.org/2026.emnlp-main.638.pdf.

## Who is behind it
Five CISPA Helmholtz Center for Information Security researchers. Original evaluation of their own API-auditing method; not independent fraud adjudication.

## Facts
- At 20 templates and 50 samples/template, all 630 distinct-checkpoint pairs rejected among 36 checkpoints; none of 36 same-checkpoint pairs falsely rejected. Exact excerpt: "all 630 distinct-checkpoint pairs" (§4.2 and Table 1, printed p.14693 (PDF p.5)). As of 2026-10. Original source findings/account. ^f1
- At genuine-reference fraction q=0.5, both tested probabilistic-substitution model pairs are accepted. Exact excerpt: "q is the fraction of requests served by the genuine reference" (§4.7 and Table 9, printed p.14697 (PDF p.9)). As of 2026-10. Original source findings/account. ^f2
- Third-party endpoint analyses lack serving-configuration ground truth because backbone and system prompts are undisclosed. Exact excerpt: "not establish ground truth on serving configuration" (Limitations, printed p.14698 (PDF p.10)). As of 2026-10. Original source findings/account. ^f3

## Views
- AgentProv authors: The method requires an authoritative reference, and behavioral separation is not a complete backbone identity certificate. (Limitations,p.14698). ^v1

## Summary
AgentProv fingerprints model-serving behavior through distributions over tool choices, comparing a trusted reference with a suspect endpoint using a permutation-calibrated two-sample test. In controlled tests, twenty probe templates and fifty samples per template separated all 630 distinct pairs among thirty-six checkpoints, while accepting all thirty-six same-checkpoint comparisons (Table 1, p.14693). These are controlled checkpoint results, not ground-truth findings about reseller misconduct. The adaptive-provider experiments expose an important qualification: both evaluated mixtures were accepted when half the requests used the genuine reference (Table 9, p.14697), and exact replay is undetectable on already adapted probes. The authors therefore emphasize private probes and access to an authoritative reference. Third-party endpoint comparisons lack disclosed serving configurations, so system prompts or other wrappers can explain behavioral discrepancies. The paper presents evidence of behavioral identity within the tested probes, expressly stopping short of a complete identity certificate.

## Key numbers
- At 20 templates and 50 samples/template, all 630 distinct-checkpoint pairs rejected among 36 checkpoints; none of 36 same-checkpoint pairs falsely rejected. (§4.2 and Table 1, printed p.14693 (PDF p.5)).
- At genuine-reference fraction q=0.5, both tested probabilistic-substitution model pairs are accepted. (§4.7 and Table 9, printed p.14697 (PDF p.9)).

## Methods and limits
- First page byline, sections 4.2 and 4.7, Tables 1 and 9, Limitations and Ethical Considerations. PDF page slots checked against visible printed footers.
- Experiments and implementation were not independently reproduced.
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## 2026-11-05 — codex-1 fulltext — gpt-6

**Provenance.** Archived the complete PDF edition described in AgentProv - Behavioral Audit and Substitution Limits - Full text. EMNLP 2026 proceedings PDF, printed pages 14689–14704; all 16 PDF pages, including appendices through B Potential Risks. The launch cache was an abstract page. Figure 1 has an unreadable interleaved opening caption in the PDF text extraction; the corrupted fragment is explicitly marked, and no replacement wording is invented. See the linked PDF for the figure and complete caption. No new experimental finding is asserted by this conversion. ^ft-c1-20261105-agentprov
