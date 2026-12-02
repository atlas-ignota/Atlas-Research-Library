---
type: source
kind: paper
title: "AI model disgorgement: Methods and choices"
author: ["Achille, Alessandro","Kearns, Michael","Klingenberg, Carson","Soatto, Stefano"]
issued: 2024-04-19
publisher: "Proceedings of the National Academy of Sciences"
link: "http://dx.doi.org/10.1073/pnas.2307304121"
doi: "10.1073/pnas.2307304121"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
report-number: "121(18), e2307304121"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI model disgorgement: Methods and choices

**Provenance.** Bib-verified journal Perspective, read through the author-hosted final PDF, https://www.cis.upenn.edu/~mkearns/disgorgement.pdf . Parent read taxonomy, reactive-method discussion and §4; delegated reader read §§1–4. Earlier arXiv:2304.03545 is another version, not another work.

**Who is behind it.** All authors list AWS AI; Kearns also lists Pennsylvania and Soatto UCLA. They declare no competing interest. Vendor researchers surveying practical model-retention alternatives may emphasize viable remediation; this is not a regulator's determination that a method satisfies an order.

## Facts

- Authors say fields have "not yet converged to a single approach" to defining model disgorgement (p.2). As of April 19, 2024; original taxonomy, not an agreed legal standard. ^f1
- Output-level protections can leave "information about the training samples" in weights (§4.6, p.8). As of publication; author's technical explanation of a described method, not evidence that every proposed unlearning scheme fails. ^f2
- The availability statement says "There are no data underlying this work" (p.8). As of publication; original methods disclosure, consistent with a Perspective/taxonomy rather than a regulator-compliance field study. ^f3

## Views

- Achille et al. distinguish deterministic/probabilistic guarantees, structural/behavioral methods, and reactive/proactive/preemptive timing (p.2). They recommend matching a method to the intended deletion objective rather than treating the techniques as interchangeable. ^v1
- They warn that group removal can weaken per-example privacy bounds (§4.1), and that a model trained without a sample may still produce similar content (§4.4). Their reasoning separates training influence from a particular observed output. ^v2

## Summary

The Perspective surveys several meanings of removing data's effects. Retraining on a clean corpus, selectively editing an existing model, partitioning training so components can later be discarded, and limiting influence during training produce different guarantees and operational costs. Some approaches require architectural preparation; others can be applied after training but offer approximate or empirical assurance.

The distinctions matter for legal remedies. Removing source files, reducing an input's influence on a retained model, suppressing an output and destroying a model artifact are different endpoints. A method designed for one does not automatically establish another. The paper expressly uses model disgorgement in a broad technical sense rather than asserting that every technique satisfies the specific FTC orders.

Its discussion also limits output testing. A cleanly retrained model can generate content resembling removed data because similar information exists elsewhere, while an output-private construction can retain training information in weights. An output comparison alone therefore cannot be treated as a complete account of training lineage or physical copy retirement.

None of this establishes deletion of hidden backups, previous checkpoints or independent customers' weights. Those are custody and completeness questions outside the paper's taxonomy. The source helps specify what a proposed machine-unlearning test proves before it is accepted as evidence for a legal model-destruction duty.

## Key numbers

- Three comparison axes, p.2; no measured regulatory-deletion success rate.
- No numeric table values used; extracted taxonomy alignment was not independently visually verified.

## Methods and limits

Conceptual synthesis and technical constructions. No regulator-compliance cohort, copy census or independent erasure field test. Mathematical symbols in extracted §4.3 are damaged; no bounds are transcribed from that passage.
