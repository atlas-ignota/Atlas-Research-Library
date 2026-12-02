---
type: "source"
kind: "paper"
title: "Author metadata affects Large Language Model scores in scientific peer review"
author: ["Rospocher, Marco"]
issued: "2026-10-08"
publisher: "Discover Artificial Intelligence"
link: "https://link.springer.com/article/10.1007/s44163-026-02268-y"
doi: "10.1007/s44163-026-02268-y"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted peer review and scientific judgment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Author metadata affects Large Language Model scores in scientific peer review

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Published§3.4,manuscript-level inference overview,§4.3.3 andlimitations;data/code not reproduced.

**Provenance.** Controlled journal audit; design, directional test and limitations checked; code/data unread.

**Who is behind it.** Marco Rospocher studies model scoring sensitivity using selected arXiv manuscripts; not observed editorial decisions.

## Facts
- "Browsing and retrieval were disabled" while author metadata were explicitly varied on identical manuscript text (§3.4; 2026-10-08; original experiment). ^f1
- Bibliometric prestige raised acceptance scores for 56 manuscripts, lowered15 and left9 unchanged; "FDR-adjusted exact sign-test" p<.001 (§4.3.3; same date; original analysis). ^f2

## Views
- Rospocher recommends separating content-only scoring from metadata-aware context; mitigation effectiveness was not tested. ^v1

## Summary
The study isolates sensitivity to explicitly supplied author information by keeping manuscript text fixed. It evaluates a blind baseline against metadata conditions and reports a clear directional effect for bibliometric prestige. The sign-based result is specific to that contrast; institution and name cues were weaker under the same diagnostic. Library inference: this supports concern that evaluation can respond to prestige independently of content, but does not establish the prevalence of resulting editorial errors. A changed numerical score need not change a journal decision, and a simulated ranking threshold is different from an observed acceptance process. The selected manuscript set and evaluator setup also constrain transportability to other fields, model versions and instructions. Disabling retrieval helps identify the supplied-metadata contrast while leaving spontaneous author inference or lookup untested. If a future review system uses such features, it would require a separate audit. Mitigation should be judged against both sensitivity and content quality: removing useful context could reduce one form of bias while changing performance elsewhere. A strong follow-up could measure blinded expert agreement, error correction and actual decision consequences alongside score shifts. The present study is useful as a controlled vulnerability demonstration and an evaluation-design example, rather than a field rejection-rate estimate.

## Key numbers
- 56 higher/15 lower/9 unchanged manuscripts; sign-testp<.001(§4.3.3).

## Methods and limits
- 80 selected manuscripts; controlled scoring; data/code/figures unchecked; counterfactual shortlists.
