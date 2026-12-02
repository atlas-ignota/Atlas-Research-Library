---
type: "source"
kind: "report"
title: "Defense-in-Depth Against AI Agent Sabotage"
author: ["Burden, John","Petrova, Nora","Akgul, Helin Ece"]
issued: "2026-03-22"
publisher: "AI Control Hackathon participant report, hosted by Apart Research"
link: "https://apartresearch.com/sprints/projects/defenseindepth-against-ai-agent-sabotage-lt9z"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["Sabotage of AI research and oversight"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Defense-in-Depth Against AI Agent Sabotage

**Provenance.** Imported from dot escher 2026-11-04/Defense in Depth - Residual Detection and Test-Suite Dependence.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://pys8vc40ox3z7qxp.public.blob.vercel-storage.com/files/39d5adf7fe018af3-830d8e24-23e1-4ab5-a7fd-a25d7a65b75e-submission.pdf).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "same 50 APPS problems throughout" (§4, Cross-Model Validation). Five-model study uses same50 problems per condition; not independent tasks across conditions. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "relies on having a comprehensive test suite with good edge-case coverage" (§6, Limitations, printed p.4). Authors predict lower detection recall without comprehensive tests. AppendixD monitor metrics explicitly exclude BROKEN, leaving15 subtle and10 correct from50 neutral outputs. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: These tests support a constrained coding comparison, not universal control of a hostile deployed agent. ^v1

## Summary

The participant report combines context changes intended to reduce code sabotage with output monitors. Its prevention comparisons reuse the same fifty APPS problems, making comparisons controlled but narrowing task coverage. The strongest detection component runs extended APPS tests rather than the smaller scoring suite, and a reasoning checker supplies complementary catches. The authors explicitly warn that detection recall would be lower where comprehensive tests are unavailable. Appendix D removes broken outputs before estimating monitor metrics, so its retained-solution denominator differs from the fifty original outputs. These tests support a constrained coding comparison, not universal control of a hostile deployed agent.

## Methods and limits

Read abstract, design/results prose and limitations plus AppendixD description; no visual tables, artifacts or replication. Keep draft Table2 numerics labeled dot-only unless separately checked.
