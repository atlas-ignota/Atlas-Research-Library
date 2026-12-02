---
type: source
kind: post
title: "Leaked and Still Live: Why Developers Fail to Remediate Exposed Credentials"
author: ["Truffle Security Co."]
issued: "2026"
publisher: "Truffle Security Co."
link: "https://trufflesecurity.com/blog/why-developers-fail-to-remediate-exposed-credentials"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Leaked and Still Live - Why Developers Fail to Remediate Exposed Credentials.md"
---

# Leaked and Still Live: Why Developers Fail to Remediate Exposed Credentials

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: 2026 vendor report; substantive HTML read; charts/animation uninspected.

The importer checked facts f1 and f2 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://trufflesecurity.com/blog/why-developers-fail-to-remediate-exposed-credentials). The substantive article is embedded at the publisher-linked [iframe route](https://storage.googleapis.com/4db737ec-cce2-4ccc-9659-040d813e35d9/index.html); the outer page alone omits it.

## Who is behind it
Truffle Security Co., secret-scanning vendor: firsthand observations, commercial incentives; not independent assurance.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Fall-2025 GitLab/Bitbucket scanning found 22,000+ verified unique secrets; at six months, 80.9% remained "still live" (The Research). Source as of 2026. ^f1
- File overwriting left original credentials "in history" (File overwrite). Source as of 2026. ^f2
- Canaries in "three public repositories" recorded 43 GitHub and 2 GitLab hits in one hour; Bitbucket recorded none over 48 hours (Who’s Watching?). Source as of 2026. ^f3
- One illustrated detection/revocation workflow invalidated a token "12 seconds" after push; captions report HTTP 200→401 (Detection + Remediation). Source as of 2026. ^f4

## Views
Authors advocate combined scanning/revocation. Library inference: removing exposed material is distinct from invalidating its authority. ^v1

## Summary
Truffle's historical scan and recheck distinguish deleting visible files from invalidating exposed credentials. A small canary exercise and a short illustrated token-revocation demonstration answer different questions from the six-month population result. Vendor incentives, heterogeneous denominators and the lack of raw-log inspection limit generalization. None of these endpoints establishes that delegated sessions or workloads also stopped.

## Key numbers and locations
- 22, 000+ verified unique secrets; 80.9% live after six months (The Research; f 1). Illustrated token invalidation 12 s after push is one demonstration (f 4).

## Methods and limits
Vendor scan/recheck and demonstrations; secret, developer, repository and case denominators differ. Tiny canary sample; no latency distribution. Publisher prose/captions, not independently inspected logs, support the demo. Invalidating one credential does not establish termination of delegated sessions or workloads.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f2 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
