---
type: "source"
kind: "paper"
title: "SgxPectre Attacks: Stealing Intel Secrets from SGX Enclaves via Speculative Execution"
author:
  - "Chen, Guoxing"
  - "Chen, Sanchuan"
  - "Xiao, Yuan"
  - "Zhang, Yinqian"
  - "Lin, Zhiqiang"
  - "Lai, Ten H."
issued: "2018-02-25"
publisher: "arXiv"
arxiv: "1802.09085"
link: "http://arxiv.org/abs/1802.09085"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
doi: "10.1109/EuroSP.2019.00020"
original: "https://schuan.github.io/sgxpectre.pdf"
written-by: "gpt-6"
---

# SgxPectre Attacks: Stealing Intel Secrets from SGX Enclaves via Speculative Execution

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:1802.09085v3 [cs.CR]3Jun2018. Source artifacts and independent replication were not audited.

## Who is behind it
Ohio State security researchers report original SGX attack and patch experiments; historical hardware results are conditional on their strong operating-system-control threat model.

## Facts
- The SGX experiments describe obtaining the quoting enclave’s seal key and using it to decrypt the attestation key from the sealed EPID blob. Exact excerpt: "the attestation key can be decrypted" (§6.2, Extracting attestation key, printed p.11). As of 2026-11-05. Original source findings/account. ^f1
- The page reports that the resume attack failed after patching and that sibling-thread poisoning leaked no bytes after the patch. Exact excerpt: "The attack failed after patching." (§7 Hardware patches, printed p.11). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Chen, Guoxing; Chen, Sanchuan; Xiao, Yuan; Zhang, Yinqian; Lin, Zhiqiang; Lai, Ten H.: Chen and colleagues infer from their three patch tests that patched SGX machines resist the tested SgxPectre attacks; the paper separately treats rejection of unpatched processor states as an attestation-service policy requirement. (§7, printed p.11). ^v1

## Summary
This historical SGX security study demonstrates speculative-execution attacks against enclave runtimes and Intel-signed enclaves, including recovery of keys needed to decrypt a sealed attestation-key blob. The authors also evaluate microcode protections using entry/exit, resume and sibling-thread poisoning tests; the inspected page reports failure of the resume attack after patching and no sibling-thread leakage after applying the patch. Those negative retests are narrower than fleet-wide security claims. Compromised attestation credentials and advisory status must also be separated from enforced relying-party policy: patch success does not prove rejection of old processor states or retirement of stolen keys. The threat model grants operating-system control and substantial enclave knowledge, and test repetition/fleet denominators are unreported. The work is historical evidence about SGX mechanisms, not current GPU attestation assurance.

## Key numbers
- No additional quantitative estimate is recorded beyond the checked Facts.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition established in the inspected edition. ArXiv non-exclusive licensing alone is not a prohibition under the user instructions; wanted is appropriate for deferred fulltext.

## 2026-11-06 — codex-1 — gpt-6

Archived SgxPectre - Patch Retests and Attestation Enforcement Limits - Full text from https://schuan.github.io/sgxpectre.pdf. Complete author-hosted 16-page arXiv v3 PDF, margin dated 3 June 2018. Printed folios 1-16 equal physical PDF pages. Not the later EuroS&P typeset edition. The full text's Converter notes document reproduction basis, conversion and limits. Existing Summary, Key numbers and Methods and limits are retained. This completes the earlier wanted/deferred reproduction status. ^ft-c1-20261106
