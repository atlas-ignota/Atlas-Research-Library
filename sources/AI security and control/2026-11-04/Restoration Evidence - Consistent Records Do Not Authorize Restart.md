---
type: "source"
kind: "report"
title: "Restoration Evidence Records for AI Agent Incident Response"
author: ["Gilda, Sankalp"]
issued: "2026-11-02"
publisher: "IETF Datatracker"
link: "https://datatracker.ietf.org/doc/draft-gilda-audit-restoration-evidence/"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Restoration Evidence Records for AI Agent Incident Response

**Provenance.** Imported from dot escher 2026-11-04/Restoration Evidence - Consistent Records Do Not Authorize Restart.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://datatracker.ietf.org/doc/html/draft-gilda-audit-restoration-evidence-00).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "Which slots a relying party requires to carry a digest" (§5.3 Restart records). Record acceptance is decision-recorded; relying party supplies admission policy and may refuse notAddressed slots. Format conformance does not authorize restart. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "a record that declares a slot not addressed" (§5.3 Restart records). Omitted slot malformed, but explicit notAddressed can be recorded and refused; slot count16 not separately checked. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: It is work in progress rather than an IETF-endorsed standard, and implementation agreement or signatures do not independently prove correction, complete revocation or safe recovery. ^v1

## Summary

This individual Internet-Draft proposes records for documenting response and restoration decisions. A restart record can be structurally valid while explicitly acknowledging evidence that was not addressed. The relying party decides which fields require evidence digests and whether a declared absence is acceptable; the record format does not itself admit a restart. The author further distinguishes authenticating an assertion from establishing its truth. The useful contribution is therefore an auditable representation of what a decision cited and omitted. It is work in progress rather than an IETF-endorsed standard, and implementation agreement or signatures do not independently prove correction, complete revocation or safe recovery.

## Methods and limits

Read draft status, restart-record normative text and security heading; no implementation/tests or conformance-corpus audit.
