---
type: "source"
kind: "paper"
title: "Remote Labor Index: Measuring AI Automation of Remote Work"
author: ["Mazeika, Mantas","Gatti, Alice","Menghini, Cristina","Sehwag, Udari Madhushani","Singhal, Shivam","Orlovskiy, Yury","Basart, Steven","Sharma, Manasi","Peskoff, Denis","Lau, Elaine","Lim, Jaehyuk","Carroll, Lachlan","Blair, Alice","Sivakumar, Vinaya","Basu, Sumana","Kenstler, Brad","Ma, Yuntao","Michael, Julian","Li, Xiaoke","Ingebretsen, Oliver","Mehta, Aditya","Mottola, Jean","Teichmann, John","Yu, Kevin","Shaik, Zaina","Khoja, Adam","Ren, Richard","Hausenloy, Jason","Phan, Long","Htet, Ye","Aich, Ankit","Rabbani, Tahseen","Shah, Vivswan","Novykov, Andriy","Binder, Felix","Chugunov, Kirill","Ramirez, Luis","Geralnik, Matias","Mesura, Hernán","Lee, Dean","Cardona, Ed-Yeremai Hernandez","Diamond, Annette","Yue, Summer","Wang, Alexandr","Liu, Bing","Hernandez, Ernesto","Hendrycks, Dan"]
issued: "2025-10-30"
publisher: "arXiv"
link: "https://arxiv.org/abs/2510.26787"
arxiv: "2510.26787"
license: "CC BY 4.0"
tier: 1
bib: "verified"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["AI progress measurement and forecasting"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Remote Labor Index: Measuring AI Automation of Remote Work

**Provenance.** Original Scale AI/Center for AI Safety benchmark paper. Found through official Scale and CAIS pages; read v1 main text, Appendix A results and Appendix C.5 pricing methodology. Bibliography verified using the helper. The [project PDF](https://www.remotelabor.ai/paper) and arXiv PDF are versions/routes for this work. Full text: Remote Labor Index - Measuring AI Automation of Remote Work - Full text.

**Who is behind it.** Researchers and contributors at CAIS and Scale AI; some contributed while formerly employed there. Scale sells AI training and evaluation services; CAIS studies AI risk. The benchmark creators evaluate outputs through their trained human-review process; no independent payout audit is claimed.

## Facts

- RLI contains 240 projects across 23 work categories (§3, pp. 4–6). “Human deliverable” means the professional reference artifact; agents receive the brief and input files. As of 2025-10-30; original dataset construction. ^f1
- Dollar scoring sums the professional reference values for accepted agent projects: “Dollars earned” (§3.3, p. 7). The stated maximum is $143,991. Same date; original metric, not transactions received by agent accounts. ^f2
- Appendix A.1 Table 4 (p. 16) reports Manus $1,720; Sonnet 4.5 $1,280; GPT-5 CLI $1,180; Grok 4 $858; GPT-5 CUA $858; ChatGPT agent $520; Gemini 2.5 Pro $210, all of $143,991 possible. “Dollars Earned/Max Possible” is the column header. Same date; original benchmark results. All rows/columns visually verified on the original PDF. ^f3
- Price is self-reported and sometimes estimated: “or a fair price estimated by the professional for recreating the work from scratch” (Appendix C.5, p. 27). Cost is available for 95% of projects, completion time for 84%; missing values are excluded from metrics that require them. Same date; original data-method disclosure. ^f4
- Acceptance uses three independent human judgments and majority vote (§3.4, pp. 8–9); automation-rate agreement is 94.4%. Manus's release automation rate is 2.5% (Table 1, p. 9). “three independent evaluations” describes review, not payment verification. Same date; original study measurement. ^f5

## Views

- Mazeika and co-authors argue that entire remote projects provide a stronger economic test than isolated computer actions. They interpret the release results as low end-to-end automation, while noting exclusions for client interaction, team work and other hard-to-standardize jobs (§5). This is a dated assessment, not a claim about October 2026 systems. ^v1

## Summary

RLI tests whether agents produce artifacts a reasonable freelance customer would accept. Its projects span design, architecture, audio/video, coding and other remote work. Human professionals supplied the briefs, files, reference deliverables and price/time estimates. Trained reviewers compare agent outputs with those reference deliverables, rather than simply score a checklist.

Dollar scores are the summed reference prices on projects that pass review. Manus's $1,720 was the highest release score, against $143,991 of priced work; the best task acceptance rate was 2.5%. The study does not hire the agents through freelance platforms, pay them those amounts or test whether they can receive, exchange or spend proceeds. Unlike SWE-Lancer's historical paid-bounty basis, RLI's price field can also be a professional's estimate of recreating the work. Cost coverage is incomplete.

This paper provides a useful measure of potential work value under supplied tasks and scaffolds. It leaves customer acquisition, account checks, contract formation, payout eligibility and independent wallet authority unmeasured. Its failure analysis includes corrupt files, incomplete artifacts and poor professional quality. A later dated update, [[A Significant Increase in Digital Labor Automation]], should be consulted before reusing the original rates as a frontier-capability claim.

## Key numbers

- 240 projects, 23 categories (§3); $143,991 maximum dollar score (§3.3; Appendix A Table 4).
- Release dollar scores: $210–$1,720, with model-specific values in f3 (Appendix A.1 Table 4).
- Prices present for 95% of projects; time for 84% (Appendix C.5).
- Manus release automation: 2.5%; review agreement: 94.4% (Table 1; §3.4).

## Methods and limits

Main results use different agent scaffolds where required; GPT-5 CLI outperformed its computer-use scaffold. Three-vote review measures output quality, not actual customer purchase. Projects are selected/cleaned for renderability and reproducibility; the private test/public-example split limits independent replication. Prices are not inflation adjusted and are not all verified transaction prices. No payment, exchange or proof-of-human screening experiment occurs.
