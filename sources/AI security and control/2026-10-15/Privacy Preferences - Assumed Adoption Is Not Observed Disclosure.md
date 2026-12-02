---
type: source
kind: paper
title: "Privacy Leakage Overshadowed by Views of AI: A Study on Human Oversight of Privacy in Language Model Agent"
author: ["Zhang, Zhiping","Guo, Bingcan","Li, Tianshi"]
issued: "2024-11-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2411.01344"
doi: "10.48550/arXiv.2411.01344"
arxiv: "2411.01344"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control","Epistemics and persuasion"]
topics: ["Human oversight of AI decisions and automation bias"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2411.01344v3"
imported-from: "inbox/dot escher 2026-10-15/Privacy Preferences - Assumed Adoption Is Not Observed Disclosure.md"
csl-type: "preprint"
---

# Privacy Leakage Overshadowed by Views of AI: A Study on Human Oversight of Privacy in Language Model Agent

## Provenance

Candidate from dot escher 2026-10-15/Privacy Preferences - Assumed Adoption Is Not Observed Disclosure.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v3 byline, §§3.1–3.4, 4.2, 5.2.2; registry edition history. Reviewed edition: 2411.01344 v3 (2025-10-06). Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2411.01344v3). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

Northeastern University and University of Washington privacy/HCI researchers evaluating their own study.

## Facts

- The authors retained 300 of 467 survey responses, assigning 50 to each of six scenarios; all respondents, including 167 exclusions, received $2.60. "50 responses" (§3.2; text lines 478–479). As of 2025-10-06. Original study or issuing organization’s own account. This is a task-based preference survey, not observed external sending. ^f1

- Chosen scenarios deliberately include every pre-labeled sensitive item in the agent output. "all the pre-labeled sensitive items" (§3.1.1; text line 370). As of 2025-10-06. Original study or issuing organization’s own account. Leak-prone cases were selected; deployment prevalence cannot be estimated from this sample. ^f2

- The primary analysis groups equal preference with AI adoption; subjective leakage fractions depend on participants’ later harm ratings and become zero when none are rated harmful. "both are good" (§§3.3.3, 4.2; text lines 554–555,710–714). As of 2025-10-06. Original study or issuing organization’s own account. The paper reports 15.7% draft leakage, 38.4% strict-agent choice and 55.0% including equal preference. These are mean person-level subjective fractions, not externally sent-record counts. ^f3

## Views

- Zhang, Guo and Li argue informed privacy preferences are better alignment targets than unprompted behavior or on-the-fly choices (§5.2.2). Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Participants sometimes selected richer agent replies despite rating included information harmful. Counting equal preference as adoption makes the leakage estimate much larger than strict agent preference. Because scenarios were chosen to include leakage and no messages were actually sent, the study informs oversight preferences, not deployment leakage prevalence or realized losses.

## Key numbers

- The authors retained 300 of 467 survey responses, assigning 50 to each of six scenarios; all respondents, including 167 exclusions, received $2.60. (§3.2; text lines 478–479).

## Methods and limits

Six selected communication scenarios; draft-first survey, response selection, later harm ratings and exploratory clustering. One scenario per participant, scaffolding from drafting, selected cases and subjective harm judgments; the source acknowledges the first two in §3.4. Raw-data/cluster reconciliation not performed.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed bibliography helper succeeded for `2411.01344`; its title matches this work. Bibliographic fields and the helper’s retraction result were applied. `retracted: false` records the helper result, not an independent exhaustive retraction audit. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib
