---
type: "source"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "SoK: DARPA's AI Cyber Challenge (AIxCC): Competition Design, Architectures, and Lessons Learned"
author: ["Zhang, Cen","Park, Younggi","Fleischer, Fabian","Fu, Yu-Fu","Kim, Jiho","Kim, Dongkwan","Kim, Youngjoon","Xu, Qingxiao","Chin, Andrew","Sheng, Ze","Zhao, Hanqing","Lee, Brian J.","Wang, Joshua","Pelican, Michael","Musliner, David J.","Huang, Jeff","Silliman, Jon","Mcdaniel, Mikel","Casavant, Jefferson","Goldthwaite, Isaac","Vidovich, Nicholas","Lehman, Matthew","Kim, Taesoo"]
issued: "2026-02-07"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.07666"
arxiv: "2602.07666"
license: "CC BY 4.0 (arXiv v2)"
tier: 1
---

# SoK: DARPA's AI Cyber Challenge (AIxCC): Competition Design, Architectures, and Lessons Learned

**Provenance.** Read arXiv v2 (February 18, 2026), especially §§2-5, 7-8 and appendices I-M, using HTML and the 26-page PDF. The HTML uses Roman section/table numbers; locations below use the PDF. Serial bib lookup matched the title but omitted Brian J. Lee and Joshua Wang; restored both from the v2 byline. Issued is the initial preprint date.

**Who is behind it.** Researchers from Georgia Tech, Texas A&M, SIFT, Microsoft and organizer Kudu Dynamics; includes finalist developers and organizers analysing their own competition. They used official data, code, traces and team discussions, with cross-checking by at least two authors. The paper explicitly disclaims being an official DARPA statement.

## Facts

- The final ran "around 143 hours"; its 53 challenge projects include five unscored projects excluded from detailed analysis. The analysed cohort is 48 projects with 63 seeded vulnerabilities, drawn from 24 repositories (§§2,4, pp.2-3). Original retrospective as of v2. These are projects, repositories and vulnerabilities, not interchangeable counts. ^f1
- The source tasks supplied "build tooling and fuzzing harnesses" (§3.1, pp.2-3). Medical projects dcm4che, dicoogle and healthcare-data-harmonization appear in Table 1; their presence establishes test scope, not maintainer operation or clinical-device evaluation. Original competition construction. ^f2
- Against a parallel-fuzzing annotation, "CRSs solved 8 C and 14 Java vulnerabilities that PF could not" (§7.3, p.10). Original analysis: sixteen cores per vulnerable harness, up to six hours, union of three runs; 8,906 CPU-hours. It is an isolated-technique comparison, not a resource-matched end-to-end baseline. ^f3
- Two patching baselines passed automatic checks but failed manual review in 20/53 cases for Claude Code (37.7%) and 26/57 for MultiRetrieval (45.6%): "semantic issues caught only by manual review" (§7.4, p.11). Original baseline experiment using ground-truth PoVs and Claude 3.7 Sonnet. These percentages do not describe the finalist CRSs. ^f4
- The later analysis reports "25 distinct vulnerabilities" across ten projects, with twelve patched (§7.5, p.12). Original retrospective classification; its relationship to the August agency cohort of eighteen findings/eleven patches is not reconciled here. Patched does not establish upstream acceptance. ^f5

- Table 16 (PDF p.24; HTML Table XI) gives final-round operating resources: Atlanta $73.9k Azure/$29.4k LLM, total $103.3k; Buttercup $18.5k/$21.1k, total $39.6k; RoboDuck $20.3k/$11.5k, total $31.8k ("Resource Utilization"). Original retrospective; row labels and team columns checked in the HTML source. Staff/development and upstream-review costs are not included in these categories. ^f6

## Views

- Authors argue stability, integration and scoring strategy explain much of the outcome; Atlantis kept operating through later phases when competitors stalled. They infer LLM-driven code understanding adds discovery capability, while preserving uncertainty about exact component attribution. ^v1
- The authors identify cloud budgets, runtime complexity, missing standard interfaces and workflow adaptation as obstacles to OSS uptake (§8). These are informed participant assessments, not a maintainer adoption survey. ^v2

## Summary

The study separates competition engineering from algorithmic ability. Its taxonomy describes ensemble-first Atlantis, deterministic task decomposition in Buttercup and bug-candidate-centred RoboDuck. It shows substantial added discovery coverage, especially for Java and structured inputs, but also many failures caused by orchestration rather than inherently difficult bugs.

The authors ran parallel fuzzing and two patch agents under favourable isolated conditions. Patch agents received true crash inputs and sanitizer logs; two reviewers then checked candidate fixes. The baseline patch failures illustrate why passing compilation, regression tests and the supplied PoV is not sufficient to establish semantic correctness. Costs quoted for these baseline experiments are LLM charges, not a full CRS operating cost.

## Key numbers

- Analysed seeded cohort: 63 vulnerabilities; parallel fuzzing found 34, while CRSs found another 22.
- $85,000 Azure and $50,000 LLM budget per finalist; winner used 87%/59% respectively (§7.5).
- Baseline LLM charges: Claude Code $119.53, MultiRetrieval $221.69; manual patch validation required two person-weeks (§7.2).

## Methods and limits

- Partial telemetry impedes causal ablation; token logs are a lower bound (Appendix K).
- Some challenge cases contain CTF-style backdoors; all provided harnesses constrain reachability.
- The 37.7%-45.6% baseline result is often liable to be mistaken for finalist patch quality.
- SoK - DARPA AIxCC competition design and lessons - Full text
