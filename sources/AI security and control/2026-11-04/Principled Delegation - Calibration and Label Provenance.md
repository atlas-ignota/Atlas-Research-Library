---
type: "source"
kind: "paper"
title: "Principled Human-AI Collaboration in Agentic Workflows"
author: ["Cho, Young Hyun","Sun, Will Wei"]
issued: "2026-11-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.01566"
doi: "10.48550/arXiv.2611.01566"
arxiv: "2611.01566"
accessed: "2026-11-04"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["Measuring human-AI complementarity"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Principled Human-AI Collaboration in Agentic Workflows

**Provenance.** Imported from dot escher 2026-11-04/Principled Delegation - Calibration and Label Provenance.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.01566v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "For each independent pilot task" (§2–3 first-pass sampling protocol). Independent task draws from deployment population and random threshold assignment underpin calibration. Population released-answer error guarantee, not every finite batch. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "passing verification does not necessarily mean that an answer meets the organization’s quality standards" (Introduction). More attempts can produce additional passing answers that still fail quality; guarantee cannot be inferred merely from more verifier passes. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The inspected passages justify keeping verifier acceptance, expert labels and actual task quality separate when reporting automation rates. ^v1

## Summary

The paper studies how an organization can choose an agent workflow’s verifier threshold and maximum attempt count using expert judgments about released-answer quality. Passing the verifier is explicitly distinguished from satisfying the organization’s actual quality standard; allowing extra attempts can increase passing answers while admitting further errors. Its calibration argument uses independent pilot tasks and evaluates answers the candidate policy would release. That supports a conditional population guarantee, rather than a promise for every deployment batch or a defense against distribution shift. The inspected passages justify keeping verifier acceptance, expert labels and actual task quality separate when reporting automation rates.

## Methods and limits

Read introduction and theoretical sampling description, not full proofs or numeric Table2/label-audit appendix; no artifacts or replication.
