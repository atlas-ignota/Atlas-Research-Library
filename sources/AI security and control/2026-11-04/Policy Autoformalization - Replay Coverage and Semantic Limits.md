---
type: "source"
kind: "paper"
title: "Autoformalization of Agent Instructions into Policy-as-Code"
author: ["Mondl, Adam","Maisel, Matthew","Brock, John H."]
issued: "2026-06-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.26649"
doi: "10.48550/arXiv.2606.26649"
arxiv: "2606.26649"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Autoformalization of Agent Instructions into Policy-as-Code

**Provenance.** Imported from dot escher 2026-11-04/Policy Autoformalization - Replay Coverage and Semantic Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2606.26649v1).

**Who is behind it.** Sondera authors evaluate their own pipeline.

## Facts

- The source states "an LLM-as-judge doing semantic alignment" (§2/Figure1 caption). Hard Cedar checks syntax/schema/conflicts/vacuity; soft judge assesses alignment/qualitative rubric, not deterministic semantic equivalence. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "enforcement coverage rather than agent utility" (§3 MedAgentBench evaluation). MedAgentBench has no own safety policy; uses88 synthetic natural-language rules from prior study,23 hand-coded comparator rules. Coverage differs from task usefulness. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: These are distinct questions: whether a policy compiles, whether it expresses the intended rule and whether its enforced actions preserve useful authorized work. ^v1

## Summary

The pipeline converts natural-language agent policies into Cedar using both deterministic and model-based critics. The parser and static checks reject syntactic or structural problems, while a separate LLM judge evaluates semantic alignment against a rubric. Consequently, passing the hard checks is not proof that the resulting policy captures human intent. Evaluation replays a MedAgentBench safety-policy setup with a synthetic rule corpus and measures enforcement coverage rather than task utility. The comparator implements fewer rules, further complicating comparisons. These are distinct questions: whether a policy compiles, whether it expresses the intended rule and whether its enforced actions preserve useful authorized work.

## Methods and limits

Read pipeline caption, critic definition and evaluation-scope text; no replay artifacts, code, result-table visual check or replication. Draft table-count inconsistency not rechecked.
