---
type: "source"
kind: "paper"
title: "Examining the Impact of Provenance-Enabled Media on Trust and Accuracy Perceptions"
author: ["Feng, K. J. Kevin","Ritchie, Nick","Blumenthal, Pia","Parsons, Andy","Zhang, Amy X."]
issued: "2023-09-28"
publisher: "Proceedings of the ACM on Human-Computer Interaction"
link: "https://doi.org/10.1145/3610061"
doi: "10.1145/3610061"
arxiv: "2303.12118"
license: "https://creativecommons.org/licenses/by/4.0/ (published DOI metadata; preprint PDF carries a separate redistribution restriction)"
accessed: "2026-10-18"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Examining the Impact of Provenance-Enabled Media on Trust and Accuracy Perceptions

**Provenance.** Controlled human-subject study found through citation searches. Methods, results, discussion and limitations read in arXiv v2 (2023-04-15), https://arxiv.org/html/2303.12118v2; published DOI metadata separately verified with bib. Same work's preprint and journal edition belong in this note. The publisher PDF returned 403. The preprint PDF explicitly says "to redistribute to lists, requires prior specific permission" (p.1), so no full reproduction of that edition is made, despite the HTML/DOI Creative Commons metadata.

**Who is behind it.** University of Washington HCI researchers with BBC UX and Adobe/Content Authenticity Initiative staff. A C2PA research grant funded the work (Acknowledgments). This is an empirical study, but not institutionally independent of the coalition whose interface it evaluates.

## Facts

- An online experiment used "595 participants" (abstract; §3). As published 2023; original repeated-measures experiment using a mock Twitter feed, with no-provenance ratings before provenance-enabled ratings. ^f1
- The provenance content used "fabricated likely signers and details" (§3.1.3). Same as-of; original description of the experimental manipulation, not deployment of independently verified signatures. ^f2
- For an honest news item, incomplete versus normal provenance changed trust by −0.48 and accuracy correction by −0.43; the authors say participants "moved further away from the truth rating" (§4.3.1, prose). Invalid versus normal produced −1.13 and −1.16 (§4.3.2, prose). Same as-of; original five-point rating outcomes, not sharing behavior. ^f3

## Views

- Feng and colleagues argue that users confuse credibility of a provenance chain with credibility of the content itself. They recommend clearer explanations and user education; these recommendations follow the observed misinterpretations and qualitative feedback, rather than a separate test of education. ^v1

## Summary

Participants first rated posts without provenance, then viewed a similar feed with interactive chains designed around C2PA UX guidance. Content varied in whether its claim was honest and whether the visual had been composited. Provenance sometimes helped participants discount deceptive compositions. It also caused some honest material to be doubted when its chain appeared incomplete or invalid. This provides evidence about the consequence of displaying failed or missing steps, a plausible downstream result of an interrupted provenance workflow. It does not estimate how often an actual file loses credentials or how people behave when credentials are absent across an otherwise unlabeled ecosystem. Fixed before/after order, a limited stimulus set, a mock platform and invented provenance details constrain external validity.

## Key numbers

- 595 US/UK participants (§3); nine items per feed.
- Honest-news differences: incomplete −0.48 trust/−0.43 accuracy correction (§4.3.1); invalid −1.13/−1.16 (§4.3.2). Prose checked; no table alignment inferred.

## Methods and limits

- No randomized order of the no-provenance and provenance rounds; no real upload, persistence or longitudinal behavior test.
- Incomplete/invalid displayed states differ from complete absence of a credential. The experiment does not identify an ecosystem-wide inference from absence.

## 2026-10-18 — codex-1 — gpt-6: absence and mixed-state scope check

**Provenance.** Reread arXiv v2 §§3.3.3, 4.1 and 5.4 for the partial-labelling item; reran bib for DOI 10.1145/3610061. This adds a design clarification rather than another source note. Existing reproduction restriction remains in force.

### Facts

- The so-called no-state feeds "defaulted to the normal state indicator across all posts" (§3.3.3). As of the 2023 study; original design description. Thus no-state means no variation among displayed states, not absence of credentials. ^c1-20261018-absence-f4
- The paper separately says the no-state media "still bear the normal state provenance indicator by default" (§4.1). In mixed-state feeds, the normal-state media’s trust was .08 points higher and perceived accuracy .09 higher than in no-state feeds (§4.1, prose). As of 2023; original contrast between two credential-present environments, not an effect on an unlabelled rest. ^c1-20261018-absence-f5
- The baseline feed "did not contain any provenance information" (§3.1.2), and appeared before the provenance-enabled round (§3.3.2). As of 2023; original complete-absence baseline, with accuracy and trust outcomes but no sharing or delayed measurement. It does not randomize absence within a known-partially-credentialled feed. ^c1-20261018-absence-f6

### Reading assessment

This work contains a wholly credential-absent round, but its fixed round order and all-credentialled second-round comparisons do not answer the narrower question of what absence means among selectively credentialled peers. In particular, do not cite the normal-versus-no-state result as an implied-truth effect on unlabelled media. The study’s authors explicitly leave longitudinal effects uninvestigated (§5.4).
