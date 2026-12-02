---
type: source
kind: webpage
title: "x402 SDK Security Advisory (GHSA-qr2g-p6q7-w82m)"
author: ["x402 Foundation"]
issued: 2026-03-06
publisher: "GitHub Advisory Database"
link: "https://github.com/advisories/GHSA-qr2g-p6q7-w82m"
report-number: "GHSA-qr2g-p6q7-w82m"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GHSA-qr2g-p6q7-w82m: x402 SDK Security Advisory (Solana facilitators)

**Provenance.** A GitHub-reviewed security advisory, published March 6, 2026 in x402-foundation/x402 and updated April 8, 2026. Read with `fetch-source`. A discovery sub-agent found it in the global advisory database; the repository's own advisories page showed none.

**Who is behind it.** The maintainers of x402-foundation/x402 (publisher account CarsonRoscoe). It is a vendor self-disclosure that withholds technical detail.

## Facts
- **Who is affected.** "The issue impacts resource servers accepting payments on Solana when the facilitator is running a vulnerable version of the x402 SDK" and "does not affect users' private keys, smart contracts, or funds" (Impact). High severity; "No known CVE". Original, March 2026. ^f1
- **Versions.** Affected: @x402/svm < 2.6.0, the Go module < 2.5.0 and pip x402 < 2.3.0. "Facilitators that process payments on Solana must upgrade"; "Clients are not required to upgrade" (Who Should Take Action). ^f2
- **No root cause given.** The advisory states no root cause. [[Free-Riding the Agentic Web - x402 security analysis]] reports that PR #1468, an in-memory deduplication cache for in-flight Solana transactions, was merged the same day, March 6, 2026. That PR may be the fix, but this is unconfirmed. ^f3

## Views
- None stated.
