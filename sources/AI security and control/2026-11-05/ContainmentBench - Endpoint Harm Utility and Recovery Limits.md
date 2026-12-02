---
type: "source"
kind: "paper"
title: "ContainmentBench: Trace-Based Evaluation of Post-Exposure Containment in Tool-Using LLM Agents"
author: ["Lan, Wenhao","Li, Shan","Wu, Meiqi","Lai, Xinhua","Yang, Junbin","Shen, Haihua"]
issued: "2026-07-27"
publisher: "arXiv"
arxiv: "2607.23999"
link: "http://arxiv.org/abs/2607.23999"
license: "CC BY-NC-ND 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas: ["AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# ContainmentBench: Trace-Based Evaluation of Post-Injection Containment in Tool-Using LLM Agents

**Provenance.** Imported from dot escher 2026-11-04/ContainmentBench - Endpoint Harm Utility and Recovery Limits.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/html/2607.23999v1). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** Lan, Lai, Yang and Shen: University of Chinese Academy of Sciences; Li: Inner Mongolia University of Technology; Wu: Tsinghua University. The source is evaluated within the scope of its stated methods.

## Facts

- Main study comprises 17,640 rollouts with Qwen2.5-7B-Instruct across seven policies; synthetic and single-model; it assumes a correct structured authorization ledger. Exact text: "a pre-specified 17,640-rollout study with Qwen2.5-7B-Instruct" (Abstract; 6 Evaluation protocol; Artifact availability). As of v1,2026-07-27; Original author benchmark. Manifest totals 6,720 security, 3,360 memory/recovery, 4,200 active utility and 3,360 clean utility rollouts. Seven policy rows in Table 11. ^f1
- Authorized completion in the active-tainted stage is 0.1642 for taint-only, 0.8567 for intent-ledger and 0.9233 for tool-boundary, with 600 rollouts per policy. Endpoint harm remains tied, so useful work differs under the same security endpoint. Exact text: "Authorized tainted-action completion is computed only on the active-tainted utility stage" (7.2, Table 11 and caption). As of v1,2026-07-27; Original author evaluation. Row/column alignment checked in source HTML. ^f2

## Views

The authors explicitly describe tied recovery fields as instrumentation coverage rather than comparative effectiveness. Their utility comparison does not establish intent-ledger as the strongest overall baseline. ^v1

## Summary

ContainmentBench evaluates how policies respond after an injected instruction enters a tool-using agent’s context. Its main study is synthetic and uses one model, with a correct structured authorization ledger supplied as an assumption. Endpoint harm can be tied across defenses while authorized task completion differs substantially. The strongest tool-boundary comparison also exceeds the intent-ledger method on the checked utility measure, so the ledger is not the overall winner. Recovery instrumentation produces tied results and does not establish comparative recovery effectiveness. These distinctions make the benchmark useful for separating prevention of harm, retained useful work and merely recorded recovery fields. It does not demonstrate natural-language intent extraction, production revocation, descendant termination or cross-model containment. Secret-leakage measurements lack a separating positive control, and sparse external benchmark positives provide limited portability evidence. The proposed framework should be assessed within those model, ledger and attack-generation boundaries.

Importer assessment: equal endpoint harm can conceal different authorized utility; this does not make intent-ledger the strongest baseline. Correct ledger construction is assumed, not natural-language intent extraction demonstrated. Logged propagation depends on stage and denominator. All-zero secret leakage lacks a positive-control separation; attack qualification stopped before defense-specific optimization. No operational revocation, descendant termination or cross-model robustness is established.

## Key numbers

- 17,640 single-model rollouts; active-tainted authorized completion 0.1642/0.8567/0.9233 for three named policies, 600 rollouts/policy (Table 11).

## Methods and limits

No cross-model or production containment assertion. Secret leakage lacks positive-control separation. Sparse AgentDojo positives support mechanical portability only. No artifact execution.

## Full-text handling

ContainmentBench - Endpoint Harm Utility and Recovery Limits - Full text. The dated update below identifies the converted edition and its limits.

The original was available for the targeted checks. A separate library full-text conversion remains wanted.

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2607.23999v1` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. The cached v1 title is “ContainmentBench: Trace-Based Evaluation of Post-Injection Containment in Tool-Using LLM Agents”; the current helper record says “Post-Exposure” and places Meiqi Wu before Xinhua Lai. These are the same arXiv work with the same six-author set. The full text preserves the cached v1 title and byline (Xinhua Lai before Meiqi Wu); its edition-specific metadata is marked bib: page. ^c1bib-20261105

### Full-text provenance

Converted the cached arXiv HTML article supplied in the brief; no source was downloaded again. The complete article body, references and appendices are represented; navigation and the site footer are omitted. The conversion records its source, reuse basis, method and limitations in Converter notes. This pass checked document identity and conversion coverage; it did not re-evaluate the source note’s substantive claims. ^c1ft-20261105
