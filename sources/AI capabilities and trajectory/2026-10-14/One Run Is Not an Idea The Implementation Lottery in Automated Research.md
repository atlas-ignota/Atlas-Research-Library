---
type: "source"
kind: "paper"
title: "The Implementation Lottery: Auditing Idea Reliability in Automated Research"
author: ["Ning, Jingjie", "Zhong, Shanshan", "Li, Xiaochuan", "Zeng, Ji", "Xiong, Chenyan"]
issued: 2026-07-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.26587"
doi: "10.48550/arXiv.2607.26587"
arxiv: "2607.26587"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research agent integrity and verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# One Run Is Not an Idea: The Implementation Lottery in Automated Research

## Provenance

Imported from `dot 2026-10-14/Implementation Lottery - Artifact Success Is Not Stable Idea-Level Evidence.md`. Two quoted fact blocks were checked against [arXiv 2607.26587 v1, 29 July 2026; exact methods and results.](https://arxiv.org/html/2607.26587v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- Thirteen tabular tasks, four idea cards, three independent implementations and two agent setups yield "312 assignments" (§4). Saved artifacts receive three reruns, while search and ensembles are prohibited. Original audit experiment, v1, 29 July 2026. ^f1

- Leave-one-implementation-out winner reversals occur in "10/39 decisions" for one setup and 17/39 for the other, corresponding to 25.6% and 43.6% (§5). Implementation variance exceeds rerun variance by more than fivefold and tenfold. Original results, 29 July 2026; clustered intervals are wide and do not establish a difference between processes. ^f2

## Views

Attributed to Ning, Jingjie; Zhong, Shanshan; Li, Xiaochuan; Zeng, Ji; Xiong, Chenyan. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors distinguish best-of-N artifact utility from mechanism-level evidence and recommend auditing finalists before transfer or research-memory updates. Library inference: persuasive reason to retain implementation provenance and avoid premature idea rejection. Rates are conditional on candidate granularity, penalties, task pool and implementation process; downstream benefits from the proposed audit remain untested. ^v1

## Summary

The paper separates variation from implementing an idea from variation in rerunning one saved implementation. Agents receive fixed idea cards for tabular tasks, produce several independent implementations and then rerun the artifacts. This design tests whether a favorable result is stable enough to support an idea-level decision, rather than merely identifying the best artifact produced within a search budget.

Across the two agent setups, implementation variation is substantially larger than rerun variation. Winner selections often reverse when one implementation’s result is compared with the average of the other two. The reported reversal rates are therefore evidence of unstable decisions under finite implementation budgets, with uncertainty clustered by task because each task supplies dependent comparisons.

The comparison average is not ground truth about the best scientific idea. A reversal does not directly measure the probability of choosing the wrong idea, and a stable result can still be wrong. Similarly, the two setups’ different point estimates and broad intervals do not establish that one process is reliably superior.

The authors include failed or drifting implementations as part of operational reliability rather than removing them from the main comparison. The audit is useful when results enter research memory, prune branches or justify transfer. It supports independent reimplementation as a distinct check from changing random seeds in one program. It does not establish a universal implementation count or validate the scientific merit of the idea cards themselves.

## Key numbers

- 13 tasks; four cards; three implementations; two setups; 312 assignments; three artifact reruns.
- Reversals 10/39=25.6% and 17/39=43.6%; implementation variance more than 5× and 10× rerun variance.

## Methods and limits

- Finite implementations and internal reference; dependent task comparisons, broad intervals.
- Stability is distinct from ground-truth ranking or scientific validity.

## Source check

- The authors evaluate an audit of research-idea implementations, not a new externally validated scientific discovery.
- Bibliography API returned 503; identifier remains pending despite v1 access.
- Bibliographic author list and first-submission date verified from the arXiv abstract-page header and submission history on 14 October 2026; issued is 2026-07-29. The identifier-helper failure is preserved; bib remains pending.
- The 4 October 2026 v2 is titled The Implementation Lottery: Auditing Idea Reliability in Automated Research and materially expands the experiments. This audit retains the exact v1 title and v1 results; it does not verify the revised v2 results.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims. The current registry title is "The Implementation Lottery: Auditing Idea Reliability in Automated Research"; the existing filename and older-version reading record are retained.
