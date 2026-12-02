---
type: "source"
kind: "paper"
title: "Think Before You Act: Decision Gate for LLM Agents"
author: ["Shoham, Iftach","David, Yuval","Akrabi, Offer","Bilgory, Erez","Levy, Ido","Marreed, Sami","Zeltyn, Sergey","Shlomov, Segev"]
issued: "2026-10-28"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.38620"
doi: "10.48550/arXiv.2610.38620"
arxiv: "2610.38620"
accessed: "2026-11-04"
license: "CC BY-SA 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Think Before You Act: Decision Gate for LLM Agents

**Provenance.** Imported from dot escher 2026-11-04/Think Before You Act - Decision Gate for LLM Agents.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.38620v1).

**Who is behind it.** IBM SIL researchers evaluating their own harness.

## Facts

- The source states "the next proposal is committed without another check" (§3.1–3.2, revision budget). Gate cannot indefinitely block agent; once revision budget exhausted subsequent proposal committed unchecked. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "an exception counts as no violation" (Appendix A.1, step3 generated code checker). Applies executable component only, not proof separate judge/rule checks absent. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The inspected passages do not establish adversarial containment or isolate the causal contribution of the decision judge. ^v1

## Summary

JevAct checks selected action proposals and supplies feedback for a bounded number of revisions. Once that budget is exhausted, the next proposal is committed without another check, so it is a corrective-feedback mechanism rather than an unconditional release gate. Its executable checking component also treats exceptions as no violation, alongside a separate judgment component. These implementation semantics matter when interpreting task-success improvements as evidence of control. The conclusion reports simulator-dependent gains and incorrect development actions that violate none of the compiled policy questions, illustrating remaining coverage gaps. The inspected passages do not establish adversarial containment or isolate the causal contribution of the decision judge.

## Methods and limits

Read revision-budget definition, code-check appendix and conclusion; no artifacts/replication or numerical table visual check. Appendix includes model-directed example prompts, treated only as research data; no model instructions reproduced.
