---
type: "source"
kind: "paper"
title: "Beyond Privacy Trade-offs with Structured Transparency"
author: ["Trask, Andrew","Bluemke, Emma","Collins, Teddy","Garfinkel, Ben","Drexler, Eric","Ghezzou Cuervas-Mons, Claudia","Gabriel, Iason","Dafoe, Allan","Isaac, William"]
issued: 2020-12-15
publisher: "arXiv"
link: "https://arxiv.org/abs/2012.08347v2"
doi: "10.48550/arXiv.2012.08347"
arxiv: "2012.08347"
edition: "arXiv v2, 2024-03-12; first submission 2020-12-15"
other-versions: ["https://arxiv.org/abs/2012.08347v2","https://arxiv.org/pdf/2012.08347v2"]
accessed: 2026-10-27
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Beyond Privacy Trade-offs with Structured Transparency

## Provenance
Imported the Escher draft; the exact v2 PDF and arXiv record identify the same work under two titles. The PDF title is Structured Transparency: a framework for addressing use/mis-use trade-offs when sharing information; arXiv/bib calls it Beyond Privacy Trade-offs with Structured Transparency. Retained the verified record title and corrected its merged/dropped author names from the PDF byline.

## Who is behind it
Oxford, OpenMined and DeepMind researchers propose a framework for privacy-enhancing information sharing. They are proponents of these methods; this is a conceptual synthesis, not an independent deployment evaluation. Funding was not established in the sampled passages.

## Facts

- The framework lists "input privacy, output privacy, input verification, output verification, and flow governance" (v2 section 3, printed p. 3; PDF p. 3). Original framework, read edition 2024-03-12. ^f1

- An input-party attestation "in no way guarantees a statement to actually be true" (section 3, printed p. 4; PDF p. 4). Original conceptual statement, 2024-03-12. Here attestation means a party signing a claim about its belief, rather than specifically hardware remote attestation. ^f2

## Views

- Trask and coauthors advocate designing permitted information flows using technical mechanisms together with social and legal constraints. Their framework distinguishes verifying a claim's origin from establishing its truth (section 3); confidence is not quantified. ^v1

## Summary
Structured transparency asks how to allow useful information sharing while controlling unwanted uses. Its five criteria separate protection of supplied information and outputs from verification of inputs and outputs and governance of the subsequent flow. This separation matters because a system can satisfy one criterion without satisfying the others. The attestation discussion illustrates the distinction: a signature can identify who made a claim and whether it changed, without making the claim true. That passage should not be imported as a finding about the security of a particular hardware attestation scheme. The framework is relevant to confidential audits, shared-control arrangements and privacy-preserving computation, but the inspected material is conceptual. It does not measure the effectiveness of a deployed model-custody regime or show that a party can regain control of information already copied. The record and PDF use different titles and the arXiv metadata merges author names; both versions are kept together rather than counted as separate sources.

## Methods and reading limits
Two quoted passages were checked against rendered PDF pages, with exact v2 identity and licence checked. This import sampled section 3 and its context, not the entire paper or its cited cases. PDF extraction needs correction for bidi controls and intra-word spacing.
