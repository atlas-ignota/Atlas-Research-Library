---
type: source
kind: paper
title: "The Implied Truth Effect: Attaching Warnings to a Subset of Fake News Headlines Increases Perceived Accuracy of Headlines Without Warnings"
author: ["Pennycook, Gordon", "Bear, Adam", "Collins, Evan T.", "Rand, David G."]
issued: 2020-11
publisher: "Management Science"
link: "https://doi.org/10.1287/mnsc.2019.3478"
doi: "10.1287/mnsc.2019.3478"
accessed: 2026-10-18
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Misinformation inoculation and warning effects"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Implied Truth Effect

**Provenance.** The item’s named starting paper. Read the 14-page Articles in Advance article on [coauthor Adam Bear’s site](https://adambear.me/files/PennycookEtAl2020.pdf), including methods and results, plus the appended supplement’s Study 2 instructions (supplement pp. 18–19). Bib verified the journal work. Internal article pages 1–14 differ from the final issue’s 4944–4957. The downloaded PDF has 33 pages including its 19-page supplement and states CC BY 4.0; publisher PDF retrieval returned 403. Full text: The Implied Truth Effect - Partial warnings belief and sharing - Full text.

**Who is behind it.** Psychology, behavioral science and management researchers at Regina, Harvard, Yale and MIT. Funding: the Miami Foundation’s Ethics and Governance of Artificial Intelligence Initiative and Canada’s SSHRC (p. 1). Original experiments and a formal model; an early statement of the mechanism, not an independent replication.

## Facts

- Study 1 pooled five identical US MTurk sessions, with "total n = 5,271" (§3.1.1, p. 3), conducted in July–August 2017. Original data; each person rated 24 true/false headlines, with half the false headlines warned in the treatment (§3.1.3). As of the 2020 paper. ^f1
- Belief in unlabelled false headlines increased from 0.220 to 0.229 and in true headlines from 0.530 to 0.542 on the rescaled 0–1 accuracy measure: "rated as more accurate" (§3.2, p. 5). Original immediate ratings, not delayed retention; the interaction with veracity was not significant, p=.50. As of the 2020 paper. ^f2
- Study 2 retained 1,568 eligible potential political sharers (§4.1.1, p. 7). Participants were explicitly told "75% of the headlines had been fact-checked by Snopes.com" and that unchecked headlines and checked true headlines would both remain unlabelled in the warnings-only arm (§4.1.3, p. 8). The original instructions corroborate: "If a headline has not been checked, or has been checked and is not listed as untrue on Snopes, it will have no label" (supplement p. 19; PDF p. 33). As of February 2019; original known-partial-coverage manipulation. ^f3
- In that arm, false-headline sharing intentions were "untagged: 36.2%; control: 29.8%"; labelled false headlines were considered for sharing by 16.1% (§4.2, p. 9). True unlabelled sharing was 44.5% versus 40.9%. Original immediate hypothetical decisions; the overall implied-truth effect had p=.001. As of the 2020 paper. ^f4
- Adding TRUE labels to checked true headlines reversed the unlabelled false-headline comparison: "untagged: 26.9%; control: 29.8%" (§4.2, p. 10). Labelled false sharing was 13.7% and labelled true sharing 46.0% (§4.2, p. 9). Original same-session outcomes, not an intervention on cryptographic provenance. As of the 2020 paper. ^f5
- Post-task, "38.3%" in the warnings-only arm said untagged headlines had been checked and verified, versus "16.0%" in the warnings-plus-verifications arm (§4.2, p. 11). Original self-reported mechanism evidence; another 6.3% in the first arm explicitly recognized that either checked-true or unchecked was possible. As of the 2020 paper. ^f6

## Views

- Pennycook and colleagues explain the effect as inference under ambiguity: absence can mean unchecked or checked-and-true. Their Bayesian model predicts increased belief without requiring irrationality; positive verification labels remove that ambiguity (§2). These are model results under its assumptions and supported mechanism interpretations, not a test of all provenance schemes. ^v1
- They warn that a smaller adverse effect on many unlabelled items could offset benefits on fewer warned ones, while explicitly allowing smaller spillovers when people believe most headlines are unchecked (§5, pp. 11–12). Their coverage threshold illustration is extrapolation from the experiment, not a randomized coverage-dose result. ^v2

## Summary

The paper distinguishes the direct benefit of warnings from what their presence implies about other posts. Study 1 compares no warnings with a feed in which six of twelve false headlines are marked disputed; twelve true headlines remain unlabelled. Belief shifts are small, but both true and false unlabelled headlines receive higher ratings. The similar shift across veracities is a change in perceived truth, not by itself improved separation of true from false material.

Study 2 changes several features at once: participants must be willing to share political news, the warning becomes a conspicuous FALSE stamp, coverage rises to three quarters, and the outcome becomes a binary willingness-to-share response. A third arm labels checked true content TRUE, leaving unchecked content unlabelled. Unlabelled false sharing increases in the warnings-only arm and decreases in the warnings-plus-verifications arm. The post-task interpretation questions are consistent with the proposed ambiguity mechanism.

This is unusually direct evidence on known partial labelling, complete absence of an item-level warning, and sharing. It does not test content credentials, stripping a signed manifest, or persistence after exposure ends. The two studies cannot identify why sharing effects were larger than belief effects because warning design, participants and task changed together.

## Key numbers

- Study 1: 5,271 people; false unlabelled belief 0.229 versus 0.220 (§§3.1–3.2; f1–f2).
- Study 2: 1,568 people; stated checking coverage 75%; false sharing 29.8% control, 16.1% warned, 36.2% unlabelled, or 26.9% unlabelled with positive verification added (§4; f3–f5).

## Methods and limits

- Immediate self-report throughout; no observed posting or delayed follow-up. Study 1 asked accuracy before sharing; authors therefore prioritize its belief outcome and use Study 2 for sharing.
- Counterbalanced headlines and participant/headline clustering; Study 1’s analysis departed from the original participant-average preregistration, with qualitatively equivalent preregistered results reported in the supplement (§3.1.4). Supplementary Study 2 instructions were checked; supplementary statistical tables and analysis code were not independently audited here.
- Ordinary publisher/source cues remain in the Facebook-format posts. Absence of a fact-check tag is not absence of all credentials or source information.
