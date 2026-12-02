---
type: source
kind: paper
title: "AI-Assisted Peer Review at Scale: The AAAI-26 AI Review Pilot"
author: ["Biswas, Joydeep", "Schoepp, Sheila", "Vasan, Gautham", "Opipari, Anthony", "Zhang, Arthur", "Hu, Zichao", "Joseph, Sebastian", "Lease, Matthew", "Li, Junyi Jessy", "Stone, Peter", "Wagstaff, Kiri L.", "Taylor, Matthew E.", "Jenkins, Odest Chadwicke"]
issued: 2026-04-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.13940"
accessed: "2026-10-12"
tier: 1
arxiv: "2604.13940"
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["AI and R&D productivity","AI-assisted peer review and scientific judgment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"

imported-from: "dot 2026-10-12/AI-Assisted Peer Review at Scale - AAAI Pilot Measures Usefulness and Synthetic Recall.md"
csl-type: preprint
---

# AI-Assisted Peer Review at Scale: The AAAI-26 AI Review Pilot

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Abstract, introduction and review-pipeline section; appendix claims not independently checked.

**Who is behind it.** Pilot developers and conference organizers report their deployment; OpenAI donated API credits.

## Facts

- The pilot gave labeled text reviews without scores or recommendations. "did not include any scores or recommendations" (Introduction). As of 2026-04-15. This source is original for its own study, framework, or program description. [Source](https://arxiv.org/html/2604.13940v1). ^f1
- Reported marginal generation cost was below one dollar per paper. "less than $1 per paper" (Introduction). As of 2026-04-15. This source is original for its own study, framework, or program description. [Source](https://arxiv.org/html/2604.13940v1). ^f2

## Views

- The organizers judge assistance feasible and useful at conference scale, with further workflow research needed. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2604.13940v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

The AAAI-26 pilot is evidence about an actual conference-wide AI review deployment. The checked main report says every submission reaching full review received a labeled AI review alongside human reviews. The AI output offered additional text rather than scores or acceptance recommendations. Its staged generation process included scientific checks, self-critique, tools and human inspection of critical flags. Low reported marginal API cost should be separated from process development, donated credits and institutional oversight costs.

The supplied draft additionally reports the submission count, a voluntary unblinded review survey, perceived strengths and technical-error concerns, and results from the SPECS synthetic-error benchmark. It also describes limited manual audits and citation checking. These unsampled details concern different outcomes: operational feasibility, perceived usefulness, detection of constructed errors and verification of particular review components. They should not be collapsed into a single measure of scientific accuracy.

The pilot's design retains human judgment, so conclusions about replacing reviewers do not follow. Voluntary responses, differing respondent composition and visible source labels constrain comparisons with human reviews. Synthetic recall does not establish clean-paper false positives or the prevalence of important real errors. No randomized no-AI comparison establishes better acceptance decisions or total workload savings. The report is valuable for designing bounded assistance and evaluation, with independent decision-quality evidence still needed before extending its headline benefits.

## Key numbers

- 22,977 full-review submissions, generated in under24hours (Introduction).

## Methods and limits

- Conference deployment and voluntary labeled survey; no decision-quality counterfactual checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft Facts checked against primary text read in this session.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2604.13940 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
