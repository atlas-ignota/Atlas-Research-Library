---
type: source
kind: paper
title: "Expanding External Access To Frontier AI Models For Dangerous Capability Evaluations"
author: ["Charnock, Jacob","Tlaie, Alejandro","O’Brien, Kyle","Casper, Stephen","Homewood, Aidan"]
issued: 2026-01-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.11916"
arxiv: "2601.11916"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Confidential access and security at external AI evaluators"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Expanding External Access To Frontier AI Models For Dangerous Capability Evaluations

**Provenance.** Found in RUSI's access-tier citations; read the arXiv v1 introduction, security discussion, taxonomy and concluding limitations. Bibliography verified with bib. The PDF header says January 21, 2026 while arXiv's submission metadata says January 17; metadata uses the latter. The PDF byline uses O’Brien.

**Who is behind it.** Authors list ERA Cambridge, Pour Demain, MIT CSAIL and GovAI. They argue for expanded evaluator access and interpret the EU Code of Practice; those interpretations are their policy views, not an authoritative legal determination or observation of confidential contracts.

## Facts

- The taxonomy separates "Model access", "Model information" and "Evaluation time frame" (§3, printed p.6). As of January 2026; original synthesis of public evaluation reports, existing standards and expert discussion. ^f1
- The authors explicitly say their proposed levels "may not correspond to the access that companies currently provide" (§5, p.15). Same date; original limitation. The work cannot inventory undisclosed arrangements. ^f2

## Views

- The authors warn that fine-tuning/classifier access can disclose bypasses, log probabilities may expose architectural information, and helpful-only access could be misused by an evaluator (§2.2, p.5). These are risk mechanisms drawn from other work, not measured leakage in this study. ^v1
- They propose "temporary accounts that automatically disable", least privilege, separation of duties, audit trails, confidentiality agreements and controlled physical review (§2.2, pp.5–6). Secure research APIs could expose selected internal functionality while retaining parameters with the developer. ^v2
- They judge AL2 achievable with existing safeguards, but AL3 more experimental; their claim that technical and legal measures can mitigate remaining risk is a judgment, with no numerical assurance (§4.3, pp.14–15). ^v3

## Summary

This paper provides a vocabulary for the access problem faced by external dangerous-capability evaluators. It separates what the evaluator can do to the model from what information they receive and how much time they have. Thus API sampling, raw chain of thought, hosted fine-tuning, internal activations and background documentation should not be treated as interchangeable access grants.

The security discussion identifies several distinct risks. More detailed access can expose valuable architecture, dangerous techniques and safeguard weaknesses, or permit direct misuse of a model with reduced mitigations. Evaluators serving several developers can also transfer tacit knowledge unintentionally. Suggested protections include structured interfaces, secure document handling, activity records, expiring accounts, least privilege, NDAs and controlled on-site review. These are familiar controls and proposals rather than tested reductions in evaluator-mediated theft.

The three descriptive access levels are intended to make policy language more concrete. AL1 corresponds to relatively limited access, AL2 to stronger functionality and information, and AL3 to experimental deep access. The paper links these levels to the EU Code of Practice but acknowledges interpretive disagreement. It also admits that its description of current practice depends on public information. This is useful for distinguishing a request for deeper evaluation tools from a request to transfer unprotected model files. It does not establish that API access eliminates reconstruction risk or that all companies already provide a given level.

## Key numbers

- Three separate access dimensions and three proposed access levels (§§3–4; f1).

## Methods and limits

Public-document review and conceptual synthesis; no private contract sample, security audit, penetration test or incident denominator. Current practice and legal interpretation are explicitly uncertain.
