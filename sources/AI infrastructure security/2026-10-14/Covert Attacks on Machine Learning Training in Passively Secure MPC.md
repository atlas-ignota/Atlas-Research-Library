---
type: "source"
kind: "paper"
title: "Covert Attacks on Machine Learning Training in Passively Secure MPC"
author: ["Jagielski, Matthew", "Escudero, Daniel", "Rachuri, Rahul", "Scholl, Peter"]
issued: 2025-05-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.17092"
arxiv: "2505.17092"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Covert Attacks on Machine Learning Training in Passively Secure MPC

## Provenance

Imported from `dot escher 2026-10-14/Covert Attacks on Machine Learning Training in Passively Secure MPC.md`. Two quoted fact blocks were checked against [arXiv v1, submitted 2025-05-21](https://arxiv.org/html/2505.17092v1). The importer read the cited passages.

## Who is behind it

Security and cryptography researchers evaluate their own proposed attacks. The retained evidence is experimental and model-specific; it is not an incident report.

## Facts

- The empirical study uses "a simulator instead of an MPC implementation" (§5). As of 2025-05-21 v1; original experiment performed in simulation rather than an operational secure-computation deployment. ^f1

- The reconstruction example is qualified as "this attack is not stealthy" (§5.4); reported accuracy falls to 10%. As of v1; original experimental limitation, distinct from the paper’s covert examples. ^f2

## Views

Jagielski and colleagues recommend accounting for active malicious participants rather than relying on a passive-security assumption. Their argument is about a threat-model mismatch. It does not establish a break of actively secure protocols, and no independent deployment compromise was observed here. ^v1

## Source check

- The prescribed bibliography helper failed: HTTP 503 from export.arxiv.org. Identity and submission dates were checked on the original arXiv abstract page, but bib remains pending and the retraction check is unknown.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
