---
type: "source"
kind: "post"
title: "How to Hack Time, With C2PA"
author: ["Buchanan, David"]
issued: "2026-10-02"
publisher: "David Buchanan's Blog"
link: "https://www.da.vidbuchanan.co.uk/blog/hacking-time.html"
accessed: "2026-10-18"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits", "Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How to Hack Time, With C2PA

**Provenance.** Researcher's original proof-of-concept explanation, read in full from helper cache b7accd4f6d9f6588.txt. Demonstration asset/validators not independently run. A search found no primary C2PA response; absence of a found response does not establish no mitigation exists.

**Who is behind it.** Independent security researcher retr0id; follows his Android-camera critique and credits Neal Krawetz for identifying the exclusion issue earlier. Polemical framing and a selected demonstration, rather than a representative security audit.

## Facts

- The demonstration excludes the entire file from its data hash: "an entirely valid signature over an empty string" (It's Time-Hacking Time). As of 2026-10-02; original author-crafted example, requiring a malicious signer rather than breaking the timestamp authority. ^f1
- He says the verifier tools he could find "don't flag anything as unusual" (same section). Same as-of; author's tool observations, with no exhaustive tool list or independently reproduced check in this run. ^f2

## Views

- Buchanan recommends specifying permitted exclusions separately for each file format and requiring validators to enforce them. He acknowledges that removing all exclusions is impractical because embedded signatures can create circular dependencies with checksums. ^v1

## Summary

The attack highlights the difference between a valid signature and meaningful coverage of an asset. A deliberately crafted exclusion range allows later changes without invalidating the signed empty hash or its timestamp. The timestamp authority can behave correctly while the viewer is misled about what existed at that time. The post also explains why a simple ban on exclusions is not a complete fix: formats such as PNG have checksum dependencies. It proposes stricter format-aware validation. This finding is about what a retained credential binds, not whether a platform strips it. The source's criticism of tools is dated to October 2; this run did not test updated versions or confirm remediation status.

## Methods and limits

- Proof of concept reported by its author; no independent reproduction or current validator comparison.
- The required malicious signing behavior and file-coverage issue differ from post-capture edits to a normally produced fully bound image.
