---
type: source
kind: paper
title: "Evaluating and Guarding Citation Faithfulness in Agentic Scientific Synthesis"
author: ["Goo, Taewan", "Kim, Junsik", "Han, Kyulhee", "Jo, GwonYul", "Kim, Jong-Soo", "Kim, Tae-Hyung"]
issued: 2026-07-10
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.20527"
doi: "10.48550/arXiv.2607.20527"
arxiv: "2607.20527"
accessed: 2026-10-21
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluating and Guarding Citation Faithfulness in Agentic Scientific Synthesis

## Provenance

Original preprint supplied in inbox/dot escher 2026-10-21/. Read [v1 HTML](https://arxiv.org/html/2607.20527v1), particularly §§3–7 and Appendices S1, S2, S5 and S6; checked the original S3 and S7 table cells. Bib verified the matching title, authors, date and arXiv ID; the abstract record supplies the DOI. The HTML contains a TIST journal label, but this note records the arXiv edition and does not verify journal publication. No other edition was identified in the abstract record.

## Who is behind it

Five authors have BioNexus affiliations and Junsik Kim has a Seoul National University affiliation in the HTML byline. The team evaluates its own citation guard and favors local, auditable verification. Acknowledgements thank benchmark/model maintainers; no separate funding declaration was identified in the sections read. This is an original methods/evaluation account, without independent replication in this session. The kit's stated MIT licence is not the paper's reuse licence.

## Facts

- **Reported July 10, 2026; original verifier comparison.** On "300 cited sentences" (§5.4), the three pairwise negative-specific agreement estimates are 0.273 for AttrScore–DeBERTa, 0.303 for AttrScore–GPT-4o and 0.301 for DeBERTa–GPT-4o (Table S3). Corresponding bootstrap 95% intervals are [0.129, 0.416], [0.083, 0.500] and [0.167, 0.427]. Original header and row cells checked. These are agreement statistics on the same citation sample, not three independent estimates of citation truth. ^f1
- **Reported July 10, 2026; original method statement.** Proposition 4.1's finite-sample catch guarantee assumes "exchangeability between calibration and deployment" (§4.3). It concerns the probability of flagging a fresh genuinely unsupported citation, marginal over the calibration draw (§5.5), rather than a guarantee for every realized deployment batch or for conclusion correctness. This records the stated proposition and conditioning, not an independent formal verification of the implementation. ^f2
- **Reported July 10, 2026; original coverage-transfer test.** Table S7 calibrates on 1,375 QASA distractor negatives. At target catch 0.90 and threshold 0.42, catch is 0.90 on distractors but 0.37, Wilson 95% interval [0.26, 0.48], on 71 SciFact unsupported pairs. The authors call these "harder human-labeled negatives" (§5.5); S6 clarifies that refuted evidence is a deliberately hard proxy. Original four-column row and caption checked. These benchmark negatives are not a measured sample of live research-agent errors. ^f3
- **Reported July 10, 2026; original experimental design.** Four local generators are tested with fixed retrieved context under bare, OpenScholar and PaperQA2 prompting (§5.1). Deployment-citation samples are "drawn in file order" and frozen in the kit (S5), rather than randomly sampled from production. This design measures generation with supplied context and excludes the pipelines' own retrieval errors. ^f4
- **Reported July 10, 2026; original documentation inconsistency.** Section 5.1 calls 208 SciFact pairs test data and describes 802 as a "split used only for prompt selection". Appendix S1 instead says prompt selection used the 208-pair development set and re-validation used 802 held-out pairs; Table S2 and §5.2 follow that latter description. The contradiction is present in v1 and unresolved by the text read. ^f5

## Views

- Goo and coauthors recommend reporting the verifier and protocol with every unsupported-citation rate, validating against human labels, and recalibrating on target-domain negatives (§§5.5–7, S6). Their reasoning is that judges disagree about flags and easy calibration negatives fail to represent harder errors. The catch guarantee is explicitly conditional; their recommendation does not establish measured deployment effectiveness of a recalibrated guard. ^v1
- Importer inference: passage-support scoring alone does not establish URL accessibility, the truth of the cited publication or adequacy of the whole evidence base. The paper expressly distinguishes passage support from conclusion correctness (§5.8) and leaves contradiction/selective-citation treatment to further work (§8). ^v2

## Summary

This methods study treats an automated citation verifier as a measurement instrument requiring its own audit. It scores identical generated citations with multiple verifiers and finds weak agreement about which ones should be flagged: negative-specific agreement is approximately 0.27–0.30 on 300 cited sentences (§5.4, Table S3). The guard uses a support score, optionally proposes a replacement passage, re-verifies that proposal and flags unresolved citations for review.

Its central statistical claim is conditional: split-conformal calibration can bound missed unsupported citations when calibration and deployment negatives are exchangeable (§4.3). The practical limitation is demonstrated with a transfer test. A threshold calibrated on 1,375 easier QASA distractors for 90% catch achieves only 37% on 71 harder SciFact negatives, with a 26–48% Wilson interval (Table S7).

The study isolates citation generation with fixed retrieval and selects citation samples in file order (§5.1, S5). It therefore supplies a calibration warning and a candidate guard protocol, rather than an end-to-end evaluation of deployed agents. An internal reversal of the 208/802 development and held-out roles further limits the clarity of the validation record. Neither artifacts nor operational outcomes were independently checked.

## Key numbers

- 300 citations; pairwise negative-specific agreement 0.273, 0.303 and 0.301, with wide bootstrap intervals (Table S3; f1).
- 1,375 calibration distractors; 71 harder negatives; target 90% catch transfers to 37%, 95% interval 26–48% (Table S7; f3).
- Four generators, fixed retrieval; development/held-out counts 208 and 802 have inconsistent roles across sections (§5.1 versus S1; f4–f5).

## Methods and limits

- Agreement uses full cited passages: AttrScore and DeBERTa use 600-character windows at stride 300; GPT-4o uses its long context (S2). S5 separately caps claims at 600 characters.
- Representative target negatives and marginal coverage matter; more easy calibration examples do not establish transfer. S6's proposed recalibration recipe begins with already flagged citations, which may miss unflagged error types; that selection issue was not resolved or tested here.
- Read the cited methods, results, qualifications and relevant appendices, not all references or graphical figures. Did not inspect the released repository, run its scripts, verify frozen outputs or establish peer-review status. Tier 2 reflects a bounded methodological study with unresolved documentation, rather than confirmed operational performance; no full-text archive selected.
