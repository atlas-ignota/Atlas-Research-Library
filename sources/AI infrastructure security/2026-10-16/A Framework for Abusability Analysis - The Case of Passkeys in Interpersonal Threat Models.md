---
type: "source"
kind: "paper"
title: "A Framework for Abusability Analysis: The Case of Passkeys in Interpersonal Threat Models"
author: ["Daffalla, Alaa","Bhattacharya, Arkaprabha","Wilder, Jacob","Chatterjee, Rahul","Dell, Nicola","Bellini, Rosanna","Ristenpart, Thomas"]
issued: 2025-08
publisher: "USENIX Association, 34th USENIX Security Symposium, pp. 7819–7838"
link: "https://www.usenix.org/conference/usenixsecurity25/presentation/daffalla"
original: "https://www.usenix.org/system/files/usenixsecurity25-daffalla.pdf"
identifiers: ["USENIX 307964","ISBN 978-1-939133-52-6"]
accessed: 2026-10-16
license: "USENIX: noncommercial reproduction for educational or research purposes"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Credential revocation and session survival"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# A Framework for Abusability Analysis: The Case of Passkeys in Interpersonal Threat Models

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/system/files/usenixsecurity25-daffalla.pdf.

## Who is behind it
Academic security/interpersonal-safety researchers and an independent researcher; Google Cyber NYC partly funded the work.

## Facts

- The complete study investigated 19 services; not every service underwent every stepthrough. Exact wording: "19 passkey-supporting services" (Abstract, p.7819). As of 2025 study; Original source’s study, design or operational account; not independently replicated. ^f1
- Existing sessions were retested at 5, 15, 30, 60 min following revocation, with a password-change comparison. Adobe, Github, LinkedIn and Samsung remained valid after an hour. Exact wording: "twice per service" (§ 5.2, p.7829, paragraph beginning Only four services). As of 2025 study; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors recommend better notifications and management mechanisms (§ 6); these are proposals, not evaluated remedies. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The paper develops a structured way to look for abuse of ordinary product features by someone with close access to a victim, then applies it to passkeys. Its value for revocation research is the distinction between disabling a credential for later logins and ending a session already authenticated with that credential. The repeated interval checks and hour-long surviving sessions in Facts show why these endpoints need separate tests. The broader study also examines account interfaces, notifications and victims' ability to detect or reverse abuse. These are historical consumer-service observations under specified attacker access. They do not estimate current cloud-workload behavior, fleet prevalence or an upper bound on session termination. The paper's service totals refer to different assessment stages and should not be treated as a single denominator.

## Key numbers

- Nineteen services across the study (abstract, p.7819); retained-session checks at 5, 15, 30 and 60 minutes, twice per service (§ 5.2, p.7829). These are test scope and observation intervals, not a termination bound.

## Methods and limits
Historical consumer-service observations, not cloud/agent-fleet prevalence. Two repetitions and interval checks provide neither precise event times nor population rates; >60 is right-censored. Appendix A excludes Intuit although § 5/Figure 7 include it.
