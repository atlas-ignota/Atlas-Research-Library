---
type: source
kind: paper
title: "Secure audit logs to support computer forensics"
author: ["Schneier, Bruce", "Kelsey, John"]
issued: 1999-05
publisher: "ACM Transactions on Information and System Security"
link: "http://dx.doi.org/10.1145/317087.317089"
doi: "10.1145/317087.317089"
accessed: 2026-10-15
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Secure audit logs to support computer forensics

**Provenance.** DOI helper verified the journal work. Delegated reader read the open [author manuscript](https://www.schneier.com/wp-content/uploads/2016/02/paper-auditlogs.pdf), especially introduction/limits, assumptions, construction, validation, selective access, shutdowns, peer linkage, forensic use and conclusions. Citations use its 12 PDF pages, not the journal's pp.159–176. [Author landing page](https://www.schneier.com/academic/archives/1999/05/secure_audit_logs_to.html) is another route to the same work; its volume/issue description was not relied on.

**Who is behind it.** Counterpane Systems cryptographers; the manuscript says the work was patent pending. Foundational protocol proposal rather than a neutral audit of a deployed product or an actual incident.

## Facts

- Evolving keys protect earlier entries only if the logger "overwrites and irretrieveably deletes the previous value." (§3, manuscript PDF p.3). As of the 1999 paper; original mechanism/assumption: one-way key derivation and deletion prevent reconstruction of predecessor keys from a later stolen key. ^f1
- After compromise the log can write "whatever the attacker wants it to write" (§1, PDF p.2). Same version; original threat boundary. Integrity of earlier entries cannot establish later truth. ^f2
- Detection depends on the logger "eventually manages to communicate with T" (§1, PDF p.2), the trusted verifier. Same version; original condition, not proof availability survives an attack. ^f3

## Views

- Schneier and Kelsey propose cross-linking log heads among machines and using verifier peers (§§4.4–4.5). This distributes earlier commitments and trust, but no real incident evaluation or measured assurance rate is supplied. ^v1

## Summary

The design combines a hash chain, evolving authentication keys, per-entry encryption keys and a separately trusted verifier holding the initial secret. Deleting predecessor keys can preserve pre-compromise assurance even after current logging secrets are stolen. A moderately trusted reviewer depends on the trusted verifier for authentication and authorized record access; this is not universally verifiable evidence from public keys alone.

Forensics must still identify what was observed and when compromise began. An attacker may omit an event, fabricate subsequent records or insert a misleading apparent compromise boundary (§6). A recorded alarm must actually occur for the proposed detection to work (§5). Protection of past entries and independent proof of continued safe operation are different properties.

## Key numbers

- No implementation-throughput measurement, field sample, detection recall or real incident-validation result in the sections read.

## Methods and limits

Cryptographic construction and threat analysis. Reliable secret deletion is assumed (§2) and difficult on nonvolatile storage (§4.1). Verification can expose missing history under the protocol assumptions but cannot ensure retained evidence remains available. The historical printer example is an analogy, not a deployment of this scheme.
