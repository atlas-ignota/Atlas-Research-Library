---
type: "source"
kind: "paper"
title: "Survivable key compromise in software update systems"
author: ["Samuel, Justin","Mathewson, Nick","Cappos, Justin","Dingledine, Roger"]
issued: "2010-10-04"
publisher: "Proceedings of the 17th ACM conference on Computer and communications security"
container-title: "Proceedings of the 17th ACM Conference on Computer and Communications Security (CCS 2010)"
page: "61-72"
isbn: "978-1-4503-0244-9"
doi: "10.1145/1866307.1866315"
link: "https://doi.org/10.1145/1866307.1866315"
edition: "Twelve-page author-hosted CCS 2010 proceedings-format copy"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://justinsamuel.com/papers/survivable-key-compromise-ccs2010.pdf"
license: "Exact author edition restricts copying beyond personal/classroom use; permission required for wider reposting"
---

# Survivable key compromise in software update systems

**Provenance.** Imported from Escher’s dot draft (TUF - Surviving Signing-Key Compromise.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f3 against the [primary source](https://justinsamuel.com/papers/survivable-key-compromise-ccs2010.pdf); remaining draft material was retained under the two-fact import rule, without independent replication. Full text is unavailable for this edition: its first-page copying notice states "requires prior speciﬁc permission and/or a fee". No full-text reproduction made.

## Who is behind it

Berkeley, Washington and Tor designers; NSF/Google-funded, evaluating their own framework.

## Facts

- Two "prototype integrations" joined TUF to Seattle and PyPI/easy_install; Seattle withheld downloaded updates until verification (§8.1). As of 2026-10-15; original source account/analysis. ^f1
- Metadata verification checks the "required threshold" of trusted signatures, expiration and rollback; roles separate authorization responsibilities (§§7.1.2–7.3). As of 2026-10-15; original source account/analysis. ^f2
- Compromised root authority cannot be reliably revoked/replaced without a "trusted communication channel" (§8.2). As of 2026-10-15; original source account/analysis. ^f3
- The PyPI prototype delegated over 8,000 libraries; compressed release metadata occupied "460KB", versus 446KB initial metadata for then-insecure easy_install (§8.1). As of 2026-10-15; original source account/analysis. ^f4

## Views

Authors advocate role separation and revocable threshold trust (§10). Implemented integrations support feasibility, not assured delivery or current deployment claims. ^v1

## Summary

TUF reduces the consequences of partial signing-key compromise through separate roles, threshold authorization, expiration and revocation. Historical Seattle and Python-library prototypes support integration feasibility, while the paper explicitly requires an independent trusted communication channel after root-authority compromise and does not evaluate compromise detection or operational recovery latency.

## Key numbers

Two prototype integrations; over 8,000 library roles; compressed release metadata 460 KB versus 446 KB insecure baseline (§8.1; f1/f4).

## Methods and limits

Historical design and preliminary integration experience, not an independent security trial. Protection assumes secure code-management processes, independently stored keys and dependable time (§§2,8.2). Key-compromise detection and operational recovery latency are not evaluated (§9).
