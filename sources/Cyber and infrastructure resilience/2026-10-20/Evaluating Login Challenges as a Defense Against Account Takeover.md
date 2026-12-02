---
type: "source"
kind: "paper"
title: "Evaluating Login Challenges as a Defense Against Account Takeover"
author: ["Doerfler, Periwinkle","Thomas, Kurt","Marincenko, Maija","Ranieri, Juri","Jiang, Yu","Moscicki, Angelika","McCoy, Damon"]
issued: "2019-05-13"
publisher: "The World Wide Web Conference"
link: "https://dx.doi.org/10.1145/3308558.3313481"
doi: "10.1145/3308558.3313481"
original: "https://storage.googleapis.com/gweb-research2023-media/pubtools/5021.pdf"
accessed: "2026-10-20"
license: "CC BY4.0"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Evaluating Login Challenges as aDefense Against Account Takeover

**Provenance.** Imported from dot escher's Evaluating Login Challenges as a Defense Against Account Takeover.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. The helper title contains the spacing typo as aDefense; bibliographic identity is the inspected WWW2019 paper. Import qualifications: Omit draft Table 3 confidence margins and Table 2 sample counts unless independently checked against page images. Central prevention percentages retained from explicit prose.

**Who is behind it.** NYU and Google authors study Google’s deployed authentication; the PDF byline identifies five Google-affiliated authors, so this is partly provider self-evaluation. Funding statement not independently checked.

## Facts

- Security analysis retrospectively joins threat-intelligence credentials with Google login records from February 23–May 31, 2018; it is not a random sample. Exact excerpt: "not a true random sample" (Sections 3.1 and 3.4). As of February 23–May 31, 2018; Original author report or experiment; not independently replicated. ^f1
- The paper reports on-device prompts blocking 99% of phishing-rooted attacks and 90% of targeted attacks; SMS figures are 96% and 76%, respectively. These are served-challenge outcomes, not randomized protection assignments. Exact excerpt: "They blocked 99% of attacks rooted in phishing and 90% of targeted attacks." (Introduction key findings; Section 4.1 metric definition). As of February 23–May 31, 2018; Original author report or experiment; not independently replicated. ^f2
- In-situ challenge assignment is uncontrolled and depends on available account/device protections. Exact excerpt: "we do not control the challenges these attackers receive" (Section 3.4, Limitations). As of 2018 sample; report 2019; Original author report or experiment; not independently replicated. ^f3

## Views

- Doerfler and colleagues: On-device prompts offer strong immediate protection among the studied challenges. Reasoning: They outperform SMS in sampled phishing and targeted challenge outcomes, within nonrandom real-world assignment. Confidence/limits: Not quantified. ^v1

## Summary

The study measures security and usability of risk-triggered login challenges at Google. It joins stolen-credential threat feeds to 2018 login telemetry and reports stronger observed phishing/targeted prevention for device prompts than SMS. The sample is explicitly nonrandom, challenge assignment is not controlled, and account/device availability changes which challenge can be served. Prevention rates refer to the challenge encounters and include unsuccessful or abandoned attempts; they do not identify the causal effect of deploying one organizational control. The user-friction study is distinct from security assignment, and the evidence does not establish present-day attack rates or universal protection.

## Key numbers

- Security analysis retrospectively joins threat-intelligence credentials with Google login records from February 23–May 31, 2018; it is not a random sample. (Sections 3.1 and 3.4).
- The paper reports on-device prompts blocking 99% of phishing-rooted attacks and 90% of targeted attacks; SMS figures are 96% and 76%, respectively. These are served-challenge outcomes, not randomized protection assignments. (Introduction key findings; Section 4.1 metric definition).

## Methods and limits

Byline, introduction key findings, Sections 3.1/3.4 and 4.1 metric prose. No page-image table verification, raw telemetry or replication.
