---
type: "source"
kind: "paper"
title: "Can AI Revise Research Papers with Human Review Feedback? An Empirical Study and Benchmark"
author: ["Luo, Zihan", "Huang, Hong", "Lian, Jianxun", "Chang, Yu", "Xie, Xing", "Jin, Hai"]
issued: 2026
publisher: "Findings of the Association for Computational Linguistics: ACL 2026"
link: "http://dx.doi.org/10.18653/v1/2026.findings-acl.887"
doi: "10.18653/v1/2026.findings-acl.887"
accessed: "2026-10-13"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
oa-url: "https://aclanthology.org/2026.findings-acl.887.pdf"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Can AI Revise Research Papers with Human Review Feedback? An Empirical Study and Benchmark

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://aclanthology.org/2026.findings-acl.887.pdf). Dot's broader reading claim is not importer reading: importer checked only the two listed facts and surrounding original-source context. Other draft facts, summaries, authorship/funding details and cited literature were not re-audited.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Peer-reviewed ACL Findings paper from HUST and Microsoft Research Asia. Methods, results, limitations and evaluation appendices read. Benchmark creators evaluate their own design; independent replication remains desirable.

## Facts

- Dataset includes 12 representative papers from ICLR 2025. §3, p.17878. Exact excerpt checked: "12 representative papers" (§3, printed p17878 (PDF p3)). [Read passage](https://aclanthology.org/2026.findings-acl.887.pdf). As of 2026-07; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Highest reported human-comparison win rate is 8.33%: one of twelve papers. p.17877. Exact excerpt checked: "8.33%" (Introduction printed p17877 and Table3 printed p17881). [Read passage](https://aclanthology.org/2026.findings-acl.887.pdf). As of 2026-07; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Luo and colleagues argue current agents struggle with substantive revision. Moderate weight for this benchmark, low weight as a ceiling on scientific automation generally. ^v1

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Models revise initial submissions using reviews, code and OpenHands. GPT-5 wins once against camera-ready human papers; other tested models never win. These are historical versions, not contemporaneous humans given matched budgets.

Dataset includes 12 representative papers from ICLR 2025. §3, p.17878. 
Highest reported human-comparison win rate is 8.33%: one of twelve papers. p.17877. 
Runs do not impose explicit constraints on execution time or action steps. Appendix D.1, p.17887.

Luo and colleagues argue current agents struggle with substantive revision. Moderate weight for this benchmark, low weight as a ceiling on scientific automation generally.

Gemini-3-Pro judges comparisons and rule violations. Human checks: two graduate researchers evaluate twenty pairs; twelve final-versus-original comparisons also support the judge. This is limited validation, not none. Twelve selected papers, one scaffold, dated models and formatting failures constrain generalization.

Peer-reviewed ACL Findings paper from HUST and Microsoft Research Asia. Methods, results, limitations and evaluation appendices read. Benchmark creators evaluate their own design; independent replication remains desirable.

## Key numbers

- Dataset includes 12 representative papers from ICLR 2025. §3, p.17878. (Checked f1; §3, printed p17878 (PDF p3).)
- Highest reported human-comparison win rate is 8.33%: one of twelve papers. p.17877. (Checked f2; Introduction printed p17877 and Table3 printed p17881.)

## Methods and limits

Gemini-3-Pro judges comparisons and rule violations. Human checks: two graduate researchers evaluate twenty pairs; twelve final-versus-original comparisons also support the judge. This is limited validation, not none. Twelve selected papers, one scaffold, dated models and formatting failures constrain generalization.

Importer scope: Dot's broader reading claim is not importer reading: importer checked only the two listed facts and surrounding original-source context. Other draft facts, summaries, authorship/funding details and cited literature were not re-audited.

## Retained draft observations

- **Dot draft; not sampled in this import.** Runs do not impose explicit constraints on execution time or action steps. Appendix D.1, p.17887. ^f3

## Source check

Exact quoted phrase appears in §3 on p17878; abstract p17876 says 12 without representative.

As of 2026-10-13; source claims are attributed to the source, with no independent replication.

bib: pending; Codex cannot run bib. Retraction status was not independently checked.
