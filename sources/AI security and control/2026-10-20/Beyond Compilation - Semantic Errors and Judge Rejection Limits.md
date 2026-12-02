---
type: "source"
kind: "paper"
title: "Beyond Compilation: Evaluating Faithful Natural-Language-to-Lean Statement Formalization"
author: ["Zhang, Ke","Candela, Patricio Gallardo","Murthy, Sudhir","Xie, Yi","Wang, Zhi","Raissi, Maziar"]
issued: "2026-06-30"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.31002"
arxiv: "2606.31002"
accessed: "2026-10-20"
tier: 2
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"
---

# Beyond Compilation: Evaluating Faithful Natural-Language-to-Lean Statement Formalization

**Provenance.** Imported from dot escher's Beyond Compilation - Semantic Errors and Judge Rejection Limits.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** UC Riverside, University of Arizona, UC San Diego. Four human reviewers; reviewers 3/4 are paper authors, reviewers 1/2 volunteers outside author list. The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- All 67 rejected outputs of their agent that compile were human-reviewed. Thus 54 were confirmed translation errors, 13 were judge rejections of faithful outputs. The whole 227-statement run compiled 198 and criterion accepted 131. Exact excerpt: "human majority confirms 54 as unfaithful (80.6%) and judges 13 faithful (19.4%)." (Appendix E, Batch-A paragraph after Table18). As reported in the edition dated 2026-10-15; Original experiment/report by these authors, not independent replication. ^f1
- Separate Aristotle system audit has 54/59 automatic/human-majority agreement, not semantic ground-truth infallibility. Later Lean check finds a shared mistaken acceptance; §7 explicitly says accepted outputs of the later models were not audited. Exact excerpt: "agree on 54/59 effective cases (91.5%" (Appendix E, Batch B paragraph following Table19). As reported in the edition dated 2026-10-15; Original experiment/report by these authors, not independent replication. ^f2

## Views

- Authors call the criterion a semantic proxy, not proof of equivalence. They recommend reporting formal validity separately from faithfulness and combining verifier-driven repair with semantic auditing. Source authors/organization: Zhang, Ke; Candela, Patricio Gallardo; Murthy, Sudhir; Xie, Yi; Wang, Zhi; Raissi, Maziar. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

The paper compares compiler acceptance with two-LLM semantic judging for 227 public textbook statements. Their agent's 198 compilations become 131 accepted translations. Human audit shows most rejected compiling outputs are real mismatches, but some rejections are judge error. Independent audit agreement is 91.5%; Lean counterchecks expose even human-majority mistakes. The task produces statement declarations with proof placeholders, not completed proofs. Later-model rejected outputs get automated review; those models' accepted outputs remain unreviewed.

All 67 rejected outputs of their agent that compile were human-reviewed. Thus 54 were confirmed translation errors, 13 were judge rejections of faithful outputs. The whole 227-statement run compiled 198 and criterion accepted 131. Separate Aristotle system audit has 54/59 automatic/human-majority agreement, not semantic ground-truth infallibility. Later Lean check finds a shared mistaken acceptance; §7 explicitly says accepted outputs of the later models were not audited.

## Methods and limits

Read cached original headings, metadata and relevant methods/results/limitations passages in this session. No experiment/artifact replication. Only expressly described table structure/layout checked; no rendered table visual was available. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://arxiv.org/abs/2606.31002v4)
- [Other linked edition or publication record](https://arxiv.org/html/2606.31002v4)
- [Other linked edition or publication record](http://arxiv.org/abs/2606.31002)

The read edition is dated 2026-10-15; the bibliography helper reports first-publication/submission date 2026-06-30.

## Reproduction

License: CC BY 4.0
