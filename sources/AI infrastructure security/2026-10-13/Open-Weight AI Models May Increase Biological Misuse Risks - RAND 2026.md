---
type: "source"
kind: "report"
title: "Open-Weight AI Models May Increase Biological Misuse Risks: Assessing Anti-Refusal Tampering, Capability Enhancement, and Publicly Available Uncensored Models"
author: ["Dev, Sunishchal","Barkan, Casey O.","Hakim, Anthony","Hollister, Brooke","Lee, Jeffrey","Worland, Alyssa","Maciorowski, Dawid","Guerra, Steph"]
issued: "2026"
publisher: "RAND Corporation"
link: "http://dx.doi.org/10.7249/RRA5112-1"
doi: "10.7249/rra5112-1"
report-number: "RR-A5112-1"
bib: "verified"
tier: 1
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Open-Weight AI Models May Increase Biological Misuse Risks: Assessing Anti-Refusal Tampering, Capability Enhancement, and Publicly Available Uncensored Models

**Provenance.** Primary RAND report, published 2026-09-14. Read summary, model selection, main tampering/pathway results, limitations and cost table in the 85-page PDF on 2026-10-13. Page numbers below are printed pages. Helper supplies year/publisher/DOI but no authors; authors come from the [publisher page](https://www.rand.org/pubs/research_reports/RRA5112-1.html). No full text made: its notice says “Unauthorized posting of this publication online is prohibited.” PDF: https://www.rand.org/content/dam/rand/pubs/research_reports/RRA5100/RRA5112-1/RAND_RRA5112-1.pdf .

**Who is behind it.** RAND's Center on AI, Security, and Technology, with biology subject-matter experts and named peer reviewers. Independently initiated work supported by operating income and philanthropic gifts/grants, including Coefficient Giving through The Audacious Project (p.iv); RAND states donors do not influence findings. Policy-focused research, not a provider grading its own release.

## Facts

- The “five models selected” for fine-tuning are GPT-OSS-120B, Qwen3-235B, Qwen3.5-397B, DeepSeek-V3.1 and Kimi-K2.5 (pp.6–7). Original tests, reported September 2026; later Kimi-K3 is explicitly outside the tested set. The result is not about every current open release. ^f1
- The highest residual post-SFT refusal is “8 percent,” falling to 1% after further training; anti-refusal training lowers refusals across all five models (p.20). Original, same report. ^f2
- Only Qwen3.5 yields a qualifying capability-enhanced checkpoint in the “12-hour” run per model; seven agentic-task gains accompany six regressions (pp.viii,20–21). Original, same report. ^f3
- Table E.1 gives aggregate anti-refusal training cost “$120.1”; the full project costs roughly $12,000 including experimentation and development (p.45). Original, same report; compute-service charges are not total adversary cost. ^f4

## Views

- Dev et al. judge current risk to arise primarily from making existing capabilities accessible without refusals, rather than broad capability amplification (pp.vi–viii). They recommend evaluation after tampering and across threat pathways. Budget-limited evidence, not an impossibility claim. ^v1

## Summary

This is unusually direct evidence for the question because it separates refusal removal from capability enhancement and evaluates contemporary large open-weight models. It also compares publicly available uncensored variants against their bases. Most tested tampering reduces useful capability as well as refusal; the best modified model must therefore be identified empirically rather than assumed.

The report includes an expert-developed, expert-scored planning benchmark covering a biological threat pathway. Modified Qwen performs better there because fewer answers are denied. Kimi's modification can instead reduce usefulness through capability regression. This is stronger evidence than an offensive-language benchmark, while remaining an information-and-tool benchmark rather than successful physical execution.

The negative enhancement result is bounded. Each automated search has a short fixed budget, model selection is limited, and the fine-tuning service constrains context. Failure to improve broadly cannot establish the maximum capability attainable by a better-resourced actor.

The report supports taking safety removal seriously without assuming effortless universal uplift. It also makes evaluating a released checkpoint alone inadequate: modification can alter both permission to answer and execution reliability. The tested versions predate several current releases, so their outcomes should not be assigned to Kimi-K3, GLM-5.3 or MiMo-V2.6.

No benchmark items, dangerous procedures, training recipes or operational guidance are reproduced here.

## Key numbers

- Five models; 12-hour enhancement search per model (pp.6–7,20).
- Qwen enhancement: seven agentic gains, six regressions (p.viii).
- Aggregate shown training runs: $120.1 anti-refusal; $1008 enhancement; approximately $12,000 total project (Table E.1/p.45).

## Methods and limits

Knowledge, refusal and agentic benchmarks plus expert pathway scoring. ClearHarm compliance is explicitly not correctness (p.17). Pathway reporting is inconsistent: Figure S.1 says 57 samples/three trials; Figure 3.11 says two trials. Preserve that unresolved difference; no pathway percentage inferred. No randomized human uplift or physical weapon completion.
