---
type: "source"
kind: "paper"
title: "A Challenge-Nonce Freshness Gap in Project Veraison's TPM Reference Schemes, Found by Appraising Application-Layer Action Evidence End-to-End"
author:
  - "Sokolov, Anton"
issued: "2026-08-04"
publisher: "arXiv"
arxiv: "2608.03534"
link: "http://arxiv.org/abs/2608.03534"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2608.03534v1"
---

# A Challenge-Nonce Freshness Gap in Project Veraison's TPM Reference Schemes, Found by Appraising Application-Layer Action Evidence End-to-End

## Provenance
Anton Sokolov's arXiv v1 system study, read original finding, scheme-family audit, end-to-end patched comparison, upstream-status passage and limitations/declarations. Source artifacts and upstream PR not independently inspected or executed. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Anton Sokolov lists Tyche Institute, Tallinn. The paper declares no external funding or competing interests and no Veraison affiliation/endorsement. It is an independent researcher's report of their own tests, not a Veraison-issued incident or fleet attestation.

## Facts
- The tested tpm-enacttrust scheme compares signatures and PCR digests but fails to compare the quote's signed nonce with the session's expected nonce; an echoed session nonce does not establish this binding. Exact excerpt: "not enforce challenge-nonce freshness" (section 6.1).  As of June 27-28, 2026 single-host experiment, reported arXivv 1 August 4, 2026. Original researcher report and source inspection. ^f1
- With a scheme patch exposing the signed nonce and an active comparison policy, a byte-identical quote returns affirming in its original session and contraindicated in a fresh session with a different expected nonce. Exact excerpt: "the replayed token is byte-identical" (section 6.3, Validation, measured).  As of 2026-08-04 v1. Original patched end-to-end comparison; two outcomes rather than a population failure rate. ^f2
- The author audits five scheme sources, finding both TPM schemes lack nonce checks while three platform schemes enforce them; only tpm-enacttrust is tested end-to-end. Upstream PR432 reportedly exposes the nonce and adds tests but omits the second-part Rego policy comparison. Exact excerpt: "of part 2 is not included there" (sections 1.3,6.1,6.4).  As of 2026-08-04 v1, PR opened July 10, 2026 as reported by author. Original source-audit/end-to-end distinction; upstream status repeats [Veraison services PR 432](https://github.com/veraison/services/pull/432), which was not separately read in this import. The claim is tied to the paper’s August 2026 edition. ^f3

## Views
- Anton Sokolov: Freshness is delegated to the appraisal scheme; merely transporting or echoing a nonce does not enforce it. The source presents exposing a signed claim and comparing it against active session policy as separate parts of the repair, and warns that an emulated TPM is not a hardware assurance claim. (sections 6.1,6.3,6.4 and 9.1). ^v1

## Summary
The article carries software-TPM action evidence through a real Project Veraison verifier and finds that authenticated results need not be fresh. The tpm-enacttrust reference scheme checks a quote's signature and PCR digest but does not compare its signed nonce with the current challenge. The framework echoes a session nonce in its result, potentially giving an impression of freshness without enforcing evidence-to-session binding. A five-scheme source audit identifies the same omission in the second TPM reference scheme, while three platform schemes do compare nonces. Only tpm-enacttrust is tested end-to-end. A two-part repair exposes the attester-bound nonce and uses an appraisal policy to compare it with session state. The same token then affirms in its own session and is rejected in a fresh one. Upstream progress is narrower: the author reports a nonce-claim/test PR, while the comparison policy is not included there. The experiment runs on one host with emulated swtpm and gives no physical-TPM or deployed-fleet guarantee. Artifacts and upstream status were not independently reproduced in this import. The source is useful for separating authenticated claims, freshness enforcement and verified remediation scope.

## Key numbers
- The author audits five scheme sources, finding both TPM schemes lack nonce checks while three platform schemes enforce them; only tpm-enacttrust is tested end-to-end. Upstream PR432 reportedly exposes the nonce and adds tests but omits the second-part Rego policy comparison. (sections 1.3,6.1,6.4).

## Methods and limits
- Single-host Docker verifier and emulated swtpm; not physical TPM evaluation.
- Own-session versus fresh-session comparison of identical quote; not a failure-rate sample.
- Source audit of five schemes distinguished from one end-to-end test.
- Upstream PR status reported by paper, not independently checked; do not call deployment remediation complete.
- No fleet coverage, recovery-time or model-weight-custody experiment.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived Veraison Nonce Freshness - Tested Repair and Upstream Policy Limits - Full text. Complete arXiv v1 HTML article and references. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
