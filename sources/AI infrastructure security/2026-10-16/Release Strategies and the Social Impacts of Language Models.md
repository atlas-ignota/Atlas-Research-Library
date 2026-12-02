---
type: "source"
kind: "report"
title: "Release Strategies and the Social Impacts of Language Models"
author: ["Solaiman, Irene","Brundage, Miles","Clark, Jack","Askell, Amanda","Herbert-Voss, Ariel","Wu, Jeff","Radford, Alec","Krueger, Gretchen","Kim, Jong Wook","Kreps, Sarah","McCain, Miles","Newhouse, Alex","Blazakis, Jason","McGuffie, Kris","Wang, Jasmine"]
issued: "2019-08-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/1908.09203"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
arxiv: "1908.09203"
license: "https://arxiv.org/licenses/nonexclusive-distrib/1.0/"
edition: "v2, revised 2019-11-13; OpenAI Report November 2019"
status: "unreviewed"
standing: "noncanonical"
---

# Release Strategies and the Social Impacts of Language Models

**Provenance.** Read the downloaded November revision, especially §§1–2, 4.2–4.3 and Appendices A, B, D and E, following the existing [[GPT-2 1.5B release - Staged-release evidence]] note. Bibliography verified with the arXiv helper; its August date is the initial submission, not this revised edition. This report and the November release announcement are different works.

**Who is behind it.** OpenAI reports on its own release decision with external university and counterterrorism partners. External participants supply experiments, not an independent audit of staging's effectiveness.

## Facts
- Four partner organizations received models and/or a "secure sampling interface": Cornell, Middlebury CTEC, Oregon and UT Austin (§2, printed p.3). As of November 2019; original programme account. Their activities were susceptibility experiments, extremist misuse/detection studies, bias probes and detection-transfer research. ^f1
- A detection baseline and output dataset were released in May, before the full model; the stronger RoBERTa classifier was released with November weights: "approximately 95% accuracy" (§4.3 p.13; Appendix B p.34). Same date; original research/release record, not deployed detection coverage. ^f2
- CTEC tested four fine-tuned ideological models and Grover's zero-shot detection, concluding that "real-time detection" remained unrealistic (Appendix D, internal pp.3–4, 9–10; PDF pp.52–53,58–59). Same date; original embedded partner report by Newhouse, Blazakis and McGuffie. ^f3
- Cornell used "200 respondents per model" and 300 generated stories per model (Appendix E, internal pp.2–3; PDF pp.64–65). Same date; original embedded partner experiment, not a protection intervention. ^f4

## Views
- OpenAI hopes the nine-month delay enabled adaptation, but describes this as a hope, not a measured result (Overview p.1). It recommends partnerships and distributed risk analysis (§6). No causal estimate or adoption-rate confidence interval. ^v1

## Summary
The restricted-access window produced concrete research: threat modelling, fine-tuned misuse demonstrations, bias research, human credibility surveys and detector development. Sharing used negotiated noncommercial access agreements or controlled sampling. Appendix A required research updates every four weeks and advance safety review of publications; it does not document operational deployment obligations.

The report is especially useful for distinguishing preparation from protection. May's baseline and samples were available before the largest model; November's stronger detector accompanied the final release. Neither artifact is accompanied by a platform installation count, deployment date, fraction of text screened, or measured reduction in successful misuse. CTEC's detector testing exposed weaknesses after fine-tuning. This demonstrates work inside the window while leaving defensive uptake unmeasured.

## Key numbers
- Four organizations (§2; f1); approximately 95% experimental classifier accuracy (§4.3; f2); 200 respondents and 300 generated stories per tested model (Appendix E; f4). None is a protected-system denominator.

## Methods and limits
Developer synthesis plus embedded partner experiments. The report distinguishes prospective research from completed work, but does not date every partner's access or completion. Detector accuracy on selected samples cannot establish platform-level detection effectiveness. Read portions relevant to release preparation; unrelated bias examples were not audited. The open PDF is linked rather than reproduced here; arXiv's displayed license is its nonexclusive distribution license.
