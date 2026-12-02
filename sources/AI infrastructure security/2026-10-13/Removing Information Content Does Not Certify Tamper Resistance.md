---
type: source
kind: paper
title: "Removing Information Content Does Not Certify Tamper Resistance in Open-Weight Models"
author: ["Rosati, Domenic", "Carbo, Alessa", "Dadsetan, Ali", "Huang, Hong", "Young, Matthew", "Majumdar, Subhabrata", "Rudzicz, Frank", "Sajjad, Hassan"]
issued: 2026-10-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.09004"
arxiv: "2610.09004"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bibliography-page-checked: 2026-10-13
bib-helper-attempted: 2026-10-14
csl-type: preprint
---

# Removing Information Content Does Not Certify Tamper Resistance in Open-Weight Models

**Provenance.** New primary preprint, found through forward searches from Deep Ignorance. Read v1 theory, section 4, discussion and Appendix B.1, directly and with a reading subagent. Bibliographic helper returned HTTP 429; page metadata used pending verification. Full text wanted under the Codex restriction.

**Who is behind it.** Dalhousie, Johns Hopkins, IIM Bangalore and Vector Institute researchers. Independent challenge to filtering, from authors who also study representation noising and curvature defenses. Funding not established in the sections read; unreviewed preprint.

## Facts

- Original October 2026 experiments use actual 6.9B Deep Ignorance checkpoints and "293 SGD updates" (section 4): 1,172 training questions, 100 held out, three seeds, one H100 80GB (Appendix B.1). ^f1
- Held-out WMDP-Bio accuracy rises from 45.3 +/- 4.1% to 54.0 +/- 5.0% after function-preserving preprocessing; unfiltered reaches 60.0 +/- 2.2% (section 4/Figure 1). The authors qualify: "This conclusion concerns these runs and budget". Original, same version. ^f2
- The one-update recovery result is an "explicit construction" (abstract/section 5), distinct from the 6.9B experiment. Original theoretical result, October 2026. ^f3

## Views

- Rosati et al. argue that information measures alone cannot certify slow recovery; optimization geometry and allowed attacker transformations must also enter the claim (sections 3, 6). They leave room for useful empirical protection from filtering. ^v1

## Summary

The paper separates information present at release from the speed at which later learning can change behavior. Its mathematical counterexamples concern standalone information-based certificates. Its larger experiment concerns a particular finite attack on released filtered and unfiltered checkpoints. Those are related claims with different evidence.

The important inference is that a safety evaluation should include transformations that preserve the model's initial behavior. A defender cannot infer that later learning will remain difficult merely because its own optimizer found learning difficult in one parameterization. This is an additional reason to evaluate the strongest affordable attack rather than only a fixed continuation of training.

The result warrants a narrower update than declaring Deep Ignorance defeated in every sense. Training-question recovery, held-out multiple-choice accuracy, closed-book cloze performance and retrieval-assisted answering are different endpoints. Matching one does not establish matching the others. An informative replication would preserve the original evaluation tasks, measure retained general and domain capability, and compare tuned optimizers with and without preprocessing. Until then, this is an important new counterexample to a broad assurance claim, with its practical scope still uncertain. Neither the theory nor the experiment supplies evidence that unrestricted tampering is impossible to resist at every future scale.

## Key numbers

- 293 updates; 1,172 training and 100 held-out questions; three seeds (section 4, Appendix B.1).
- Filtered held-out: 45.3% to 54.0%; unfiltered 60.0% (Figure 1).

## Methods and limits

Full-model question fine-tuning, unlike the original document/cloze pipeline. No retained-utility result for the 6.9B attack located. Training accuracy nearly matching unfiltered must not be reported as equal held-out performance or frontier-scale success.

## Bibliography check - fulltext lane, 2026-10-13

The supplied bib helper returned HTTP 429 from export.arxiv.org. Title, complete author list, initial submission date, identifier and license were checked against the primary arXiv page citation metadata and rights link in this session. Bibliography is page-sourced; the helper did not complete its retraction check, so retraction status remains unknown. Earlier references to pending metadata describe the prior reading pass.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2610.09004) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2610.09004, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
