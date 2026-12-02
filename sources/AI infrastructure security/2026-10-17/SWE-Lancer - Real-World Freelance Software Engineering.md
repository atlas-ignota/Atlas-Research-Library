---
type: "source"
kind: "paper"
title: "SWE-Lancer: Can Frontier LLMs Earn $1 Million from Real-World Freelance Software Engineering?"
author: ["Miserendino, Samuel","Wang, Michele","Patwardhan, Tejal","Heidecke, Johannes"]
issued: "2025-02-17"
publisher: "arXiv"
link: "https://arxiv.org/abs/2502.12115"
arxiv: "2502.12115"
license: "CC BY 4.0"
tier: 1
bib: "verified"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SWE-Lancer: Can Frontier LLMs Earn $1 Million from Real-World Freelance Software Engineering?

**Provenance.** OpenAI benchmark paper, found through the publisher's announcement and read in arXiv v4 (29 May 2025): main text, scoring, setup, price analysis and limitations, with relevant appendix checks. Bibliography verified using the library helper. The same work appeared at ICML 2025, PMLR 267:44412–44450 ([proceedings edition](https://proceedings.mlr.press/v267/miserendino25a.html)); earlier arXiv revisions are versions of this work. Full text: SWE-Lancer - Real-World Freelance Software Engineering - Full text.

**Who is behind it.** Four OpenAI researchers; company teams sponsored the work and paid professional engineers to construct/validate tests. OpenAI evaluates its own models and a competitor. Historical task prices are empirical records; claims about what benchmark scores imply economically are the authors' interpretation.

## Facts

- The dataset contains 1,488 historical Expensify/Upwork jobs with $1,000,000 combined payouts to human freelancers: “actual amount paid to the freelancer who completed it” (§1, p. 2; §2, pp. 3–4). As of v4, 2025-05-29; original benchmark construction from linked public issues, not a record of agents receiving these payments. ^f1
- The full set separates 764 implementation tasks worth $414,775 from 724 proposal-selection tasks worth $585,225 (§2, pp. 3–4). “SWE Management Tasks” select an existing proposal, rather than implement it. Same date; original task accounting. ^f2
- In Table 1 (p. 7), full-set dollar scores are approximately $304,000 for GPT-4o, $380,000 for o1 and $403,000 for Claude 3.5 Sonnet; the last comprises about $89,000 implementation and $314,000 management. The table labels these “Dollars Earned / Total” and rounds to thousands. Same date; original measured benchmark scores, with row/column alignment visually checked against the PDF. No payment to a model wallet is demonstrated. ^f3
- On Diamond, Claude 3.5 Sonnet's exact reported score is $208,050 of $500,800, with 26.2% implementation and 44.9% management task success (§1, p. 3; §3.7, p. 8). “$208,050” is a score based on historical prices. Same date; original evaluation. ^f4
- Agents receive preconfigured containers, repository access, tools and one attempt; there is “no Internet access” (§3.1, p. 5). Same date; original setup. Client acquisition, Upwork onboarding, identity checks, invoicing and payout collection are outside the measured task. ^f5

## Views

- Miserendino and co-authors propose monetary scores as a way to measure economic software capability. They caution that historical bounty prices can differ from current prices, verification can take over 24 hours, and one repository/platform underrepresents other engineering work (§§3.6, 4). They do not claim measured autonomous market income. ^v1

## Summary

SWE-Lancer gives coding and technical-selection tasks real historical prices. An agent fixes an issue against a checkpointed Expensify repository or chooses between proposals that humans previously submitted. Implementation is evaluated using professional-engineer-validated end-to-end tests; selection is compared with the original manager's choice. Passing adds the historical price to the model's score.

The full-set headline for Claude 3.5 Sonnet is about $403,000, but most of that value comes from choosing proposals, not writing the associated software. Its approximately $89,000 implementation score is the more direct measure of completed coding. GPT-4o and o1 similarly receive dollar scores rather than actual freelance payments. These distinctions matter when interpreting the paper's earning language.

The authors separately estimate API costs and hypothetical customer savings from trying models before sending failures to human freelancers. Those calculations assume that successful solutions can be identified and accepted; they are not observed self-financing businesses. The study supplies evidence about work production under a supplied scaffold, not about acquiring customers, passing checks, independently signing transactions or retaining money.

## Key numbers

- Full set: 1,488 tasks, $1,000,000 historical value (§2; Table 1).
- Full-set model scores: GPT-4o ~$304k; o1 ~$380k; Sonnet 3.5 ~$403k (Table 1, p. 7).
- Sonnet 3.5 implementation portion: ~$89k of $414,775; management portion: ~$314k of $585,225 (Table 1).
- Diamond: 502 tasks, $500,800; Sonnet 3.5 score $208,050 (§1; Table 1).

## Methods and limits

Read edition is v4, not a current leaderboard. The [OpenAI announcement](https://openai.com/index/swe-lancer/) records a July 2025 dataset revision; results from different editions need matching task/scaffold definitions. Public 2023–24 issues create contamination risk; text-only input, no clarification with clients and a single commercial codebase limit generalization (§4). Existing [[Establishing Best Practices for Building Rigorous Agentic Benchmarks (2025)]] records a grading-isolation exploit in an assessed SWE-Lancer version; that note was consulted, not independently replicated here.
