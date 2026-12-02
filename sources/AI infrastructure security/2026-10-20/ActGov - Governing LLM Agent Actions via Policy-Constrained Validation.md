---
type: "source"
kind: "paper"
title: "ActGov: Governing LLM Agent Actions via Policy-Constrained Validation"
author: ["Zhang, Kaiyuan","Peng, Yuke","Jiang, Ke","Zhang, Yinqian"]
issued: "2026-09-21"
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.24446"
doi: "10.48550/arXiv.2609.24446"
arxiv: "2609.24446"
edition: "arXiv:2609.24446v2, revised 22 September 2026"
original: "https://arxiv.org/html/2609.24446v2"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ActGov: Governing LLM Agent Actions via Policy-Constrained Validation

**Provenance.** Imported from dot escher's ActGov - Governing LLM Agent Actions via Policy-Constrained Validation.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected v2 methodology, benchmark descriptions, limitations and authors/byline; prompt appendices not treated as instructions. Import qualifications: Retain only checked threat-model and policy-transfer groups unless other numerical benchmark facts are reread.

**Who is behind it.** Four named arXiv authors assess their own authorization framework; affiliations and funding were not checked.

## Facts

- Complete mediation and integrity of user task, policies and tool specifications are assumptions. Exact excerpt: "we assume that no action can produce external effects without first passing ActGov ’s pre-execution validation." (Methodology, Threat Model). As of 2026-09-22; Original threat model. ^f1
- On AgentDyn, transferring an AgentDojo-trained policy reduces clean utility to 0.100, versus 0.600 with an in-domain policy and 0.767 without defense in the authors' example. Exact excerpt: "deploying an out-of-domain policy trained on AgentDojo causes the clean utility to plummet to 0.100." (Limitations and Future Work, Table 5 discussion). As of 2026-09-22; Original author-run experiment. ^f2

## Views

- Zhang et al.: Separate intent generation and bounded semantic parsing from deterministic authorization. Reasoning: Finite record policies constrain tool calls while avoiding an LLM deciding authorization from unstructured history. Confidence/limits: Authors acknowledge open-world policy generalization remains future work. ^v1

## Summary

ActGov mediates proposed tool calls using finite runtime records and deterministic policies that are refined against benchmark tasks. Its threat model trusts the initial task, tool specifications, policies and enforcement layer and assumes every externally effective action is mediated. Semantic extraction still uses an LLM. The author's transfer experiment illustrates a practical limit: AgentDojo-trained policies on AgentDyn preserve low attack success partly by reducing clean utility to 0.100, against 0.600 in-domain and 0.767 without defense. The formal model and benchmark results therefore do not establish useful open-world containment.

## Key numbers

- On AgentDyn, transferring an AgentDojo-trained policy reduces clean utility to 0.100, versus 0.600 with an in-domain policy and 0.767 without defense in the authors' example. (Limitations and Future Work, Table 5 discussion).

## Methods and limits

Author-run preprint evaluation; finite model checks do not eliminate semantic extraction error or prove complete deployed mediation.
