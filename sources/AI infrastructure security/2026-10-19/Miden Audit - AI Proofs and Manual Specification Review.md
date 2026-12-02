---
type: "source"
kind: "post"
title: "Auditing in the age of (good enough) AI"
author: ["Dahlgren, Fredrik"]
issued: "2026-09-18"
publisher: "The Trail of Bits Blog"
link: "https://blog.trailofbits.com/2026/09/18/auditing-in-the-age-of-good-enough-ai/"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Auditing in the age of (good enough) AI

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Miden Audit - AI Proofs and Manual Specification Review.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: HTML article.

**Who is behind it.** Fredrik Dahlgren writes as Trail of Bits auditor about firm's own client engagement. Consultancy promotes AI-assisted audit capabilities and invites business contact.

## Facts

- The author reports 95 correctness proofs covering binary arithmetic components of the core library. Exact excerpt: "resulted in 95 correctness proofs that covered all" (But what if there are no bugs?, paragraph following Figure 5). As of 2026-09-18. Original assessor account of its own AI-assisted Miden engagement. ^f1
- This formal-model work found two bugs existing unit tests missed. Exact excerpt: "identified two subtle bugs that the existing unit" (But what if there are no bugs?, same paragraph; sentence continues did not catch). As of 2026-09-18. Original assessor report, artifacts not independently rerun. ^f2
- Human reviewers checked theorem statements; machine acceptance did not replace checking the specification. Exact excerpt: "manually audit the theorem statements" (But what if there are no bugs?, paragraph before Figure 5). As of 2026-09-18. Original stated review process. ^f3

## Views

- Dahlgren emphasizes manual review of theorem statements in an AI-assisted audit. Accepted proofs did not replace judgment about which assumptions and properties were formalized. ^v1

## Summary

The Trail of Bits account describes AI-assisted tooling and proof work during its Miden client engagement. It reports a selected set of correctness proofs and bugs missed by existing unit tests. The important scope qualification is that human review still examined theorem statements and uncovered a missing assumption in one example. The separate large count of places needing better type validation is not a count of demonstrated exploits. This is the consultancy’s account of its own workflow and customer adoption, with commercial incentives and no controlled productivity comparison. The import read the article and captions without reviewing the audit report, generated tooling, proof artifacts or deployed virtual machine. The source illustrates the need to check translator fidelity and formal specifications alongside proof acceptance; it does not establish whole-VM correctness.

## Key numbers

- The author reports 95 correctness proofs covering binary arithmetic components of the core library. (see [[#^f1]]).

## Methods and limits

Read complete substantive HTML article and captions/footnotes; no linked audit report, images, generated tool/proof code, artifacts or replication.

## Source and versions

- https://blog.trailofbits.com/2026/09/18/auditing-in-the-age-of-good-enough-ai/
