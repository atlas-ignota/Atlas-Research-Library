---
type: "source"
kind: "paper"
title: "Approval Laundering: Systematizing Approval--Execution Binding Failures in AI Coding-Agent Harnesses"
author: ["Wang, Yang"]
issued: "2026-09-30"
publisher: "arXiv"
arxiv: "2609.38983"
link: "http://arxiv.org/abs/2609.38983"
license: "arXiv.org perpetual non-exclusive license"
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

# Approval Laundering: Systematizing Approval–Execution Binding Failures in AI Coding-Agent Harnesses

**Provenance.** Imported from dot escher 2026-11-04/Approval Laundering - Dispatch Binding and Evaluation Confounds.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/html/2609.38983v1). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** Postdoctoral researcher with Fudan University, title footnote The source is evaluated within the scope of its stated methods.

## Facts

- All 138 valid main-study traces of Claude Code 2.1.197 loaded plugin/skill instructions and previous-session summaries in addition to the published scenario prompt, so repetitions were not proven independent. Exact text: "every one of the 138 valid main-study traces" (IV-A, runner and input contamination disclosure). As of v1,2026-09-30; Original author measurement/disclosure. ^f1
- Offline paired replay of 118 runs under Approval Token changes delegation 18/19 to 0/19 and seeded temporal mismatch 20/20 to 0/20, leaves scope 20/20, and changes argument 9/20 to 8/20. Exact text: "offline paired replay" (VII, TableV; baseline denominators in V, TableIII). As of v1,2026-09-30; Original author replay. Row/column alignment checked in source HTML. ^f2

## Views

Wang proposes binding approval to dispatch context, while disclosing inherited-environment confounds and limits of the replay. The defense is not claimed here to constrain every downstream effect. ^v1

## Summary

Wang studies mismatches between what an approval appears to authorize and what a coding-agent harness dispatches. The evaluation discloses that every valid main-study trace inherited plugins and earlier-session summaries, so the repetitions are not demonstrated independent trials of the published scenario alone. A proposed token defense is evaluated mainly by offline paired replay. It removes the measured delegation and seeded temporal mismatches but leaves scope failures and most argument changes, making the coverage of the mitigation explicit. Binding recorded fields does not necessarily constrain downstream effects. The temporal result uses a synthetic mismatch rather than a demonstrated two-session approval lifecycle, and same-name executable substitution is excluded from replay. The author also disclaims blinded independent validation of labels. This working draft supplies concrete approval-binding failure cases and a bounded defense comparison. It does not establish comprehensive containment, unrestricted harness robustness or independently elicited operator intent.

Importer assessment: binding recorded dispatch fields does not necessarily constrain downstream effects. Temporal evidence uses a synthetic session mismatch, not an observed two-session approval lifecycle. Same-name executable substitution was excluded from replay; semantic outcomes are proxies, not human perception. Six live delegation/temporal checks do not establish comprehensive containment. Authorization follows the author's stated policy rather than independently elicited operator intent; deployment key custody and ungated tools remain limitations.

## Key numbers

- 138 valid traces (IV-A); 118 replayed runs; delegation 18/19 to 0/19, temporal 20/20 to 0/20, scope unchanged 20/20, argument 9/20 to 8/20 (Table V).

## Methods and limits

Working draft; one harness, inherited environment, author-defined policy, proxy semantic outcomes, key custody and ungated tools. Binding recorded fields does not prove constraining downstream effects. No artifacts executed.

## Full-text handling

Approval Laundering - Dispatch Binding and Evaluation Confounds - Full text. The dated update below identifies the converted edition and its limits.

The original was available for the targeted checks. A separate library full-text conversion remains wanted.

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2609.38983v1` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. ^c1bib-20261105

### Full-text provenance

Converted the cached arXiv HTML article supplied in the brief; no source was downloaded again. The complete article body, references and appendices are represented; navigation and the site footer are omitted. The conversion records its source, reuse basis, method and limitations in Converter notes. This pass checked document identity and conversion coverage; it did not re-evaluate the source note’s substantive claims. ^c1ft-20261105
