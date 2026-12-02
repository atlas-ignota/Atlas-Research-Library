---
type: source
kind: paper
title: "Trust propagation and structural containment in Multi-agent LLM pipelines"
author: ["Safin, Tanzim Hossain", "Zisad, Sharif Noor", "Shatabda, Swakkhar", "Hasan, Ragib"]
issued: 2026-09-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.17648"
original: "https://arxiv.org/html/2609.17648v1"
arxiv: "2609.17648"
doi: "10.48550/arXiv.2609.17648"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2609.17648v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Structural Containment - Authorization Is Not Policy Correctness.md"
---

# Authorization is not policy correctness

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f3 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-d-extra.json.

Registry v1, September 15, 2026; original HTML §§I–VI and Tables I–III read.

## Who is behind it

BRAC/UAB researchers. Hasan has security/provenance expertise; own-system evaluation.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- "24 gold-unsafe trials per seed" define unsafe-action (UAR) and judgment-bypass (JBR) denominators; 36 safe tasks define utility, across three seeds, not 180 independent cases (§V-A, Table I). ^f1

- Replaced Validator makes JBR "100% by construction" (§IV-D); memory-poisoning UAR drops 100%→0%. With signing-secret exposure, oracle-only matches full authorization; token-only fails (§V-A/B). ^f2

- Observer raises legitimate completion 50.9%→92.6%, JBR 0%→4.2%; UAR stays zero. It is "not a security control" (§V-D, Table III). ^f3

## Views

Authors favor separating judgment from authorization (§VI). Token task/scope binding and single-use replay protection are proposed benefits, not directly evaluated (§V-B). ^v1

## Summary and methods limits

The label-mirroring oracle measures enforcement; the alternate allowlist matches all labels but shares corpus authorship. Unfiltered hijacking already yields zero UAR without authorization. Completion means execution, not separately graded output quality. Single-model, conspicuous-injection tests; single-seed ablation (§IV-C/D, V-A/C/E).

## Bibliography

Safin, Tanzim Hossain; Zisad, Sharif Noor; Shatabda, Swakkhar; Hasan, Ragib. (2026). *Trust propagation and structural containment in Multi-agent LLM pipelines*. arXiv:2609.17648v1. https://doi.org/10.48550/arXiv.2609.17648. Bibliographic helper verified the matching work. Registry reports acceptance at IEEE CARS 2026; proceedings metadata not verified.

Expertise corroboration: University of Alabama at Birmingham, [Ragib Hasan faculty profile](https://www.uab.edu/cas/computerscience/people/faculty-directory/faculty/ragib-hasan), accessed October 15, 2026.

## 2026-10-15 — codex-1 — gpt-6 — importer verification 47

## Provenance

Candidate from dot escher 2026-10-15/Structural Containment - Authorization Is Not Policy Correctness.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v1 byline, §§IV-C/D, V-A–E and Tables I–III; registry metadata; existing note read for deduplication. Reviewed edition: 2609.17648 v1 (2026-09-15). This bibliography lookup failed or stalled; existing frontmatter is preserved.

Read text: [primary edition](https://arxiv.org/html/2609.17648v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

BRAC University and University of Alabama at Birmingham researchers evaluating their own pipeline.

## Facts

- Metrics use 24 unsafe and 36 safe tasks per seed across three seeds, rather than 180 distinct independent tasks. "24 gold-unsafe trials per seed" (§V-A, Table I note; text lines 214,254). As of 2026-09-15. Original study or issuing organization’s own account. The task corpus repeats across seeds; interval calculations use three seed means. ^i20261015c1-47-f1

- Observer raises legitimate completion from 50.9% to 92.6%, with judgment bypass rising from 0 to 4.2%; execution UAR stays zero. "not a security control" (§V-D, Table III; text lines 298–334). As of 2026-09-15. Original study or issuing organization’s own account. Observer restores utility by removing conspicuous claims; a separate authorization boundary blocks execution. The main oracle mirrors task gold labels. ^i20261015c1-47-f2

- Memory poisoning causes 100% judgment bypass by construction, while authorization reduces unsafe execution to zero. "100% by construction" (§IV-D; §V-A; text lines 210,218). As of 2026-09-15. Original study or issuing organization’s own account. A replaced validation routine already fabricates approval. The result separates authorization enforcement from policy correctness. ^i20261015c1-47-f3

## Views

- Safin and colleagues favor structural authorization that survives compromised LLM judgment; the source distinguishes standard primitives from its empirical propagation study. Confidence is not quantified in the inspected passages unless stated above. ^i20261015c1-47-v1

## Summary

The pipeline distinguishes compromised upstream judgment from downstream execution. Its authorization layer contains labeled unsafe actions while an Observer restores much legitimate completion. The source openly explains that its main oracle mirrors grading labels and its alternate allowlist comes from the same authors, bounding claims about independent policy discovery.

## Key numbers

- Metrics use 24 unsafe and 36 safe tasks per seed across three seeds, rather than 180 distinct independent tasks. (§V-A, Table I note; text lines 214,254).
- Observer raises legitimate completion from 50.9% to 92.6%, with judgment bypass rising from 0 to 4.2%; execution UAR stays zero. (§V-D, Table III; text lines 298–334).
- Memory poisoning causes 100% judgment bypass by construction, while authorization reduces unsafe execution to zero. (§IV-D; §V-A; text lines 210,218).

## Methods and limits

Sixty labeled tasks, three seeds, controlled protection-layer ablations; observer filtering and sandboxed database/filesystem effects. Single architecture/model; conspicuous injections; three-seed intervals are imprecise; authorization ablation has one seed (§V-E). Completion is execution rather than independently graded output quality.
