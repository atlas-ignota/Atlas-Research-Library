---
type: "source"
kind: "post"
title: "Unseeable prompt injections in screenshots: more vulnerabilities in Comet and other AI browsers"
author: ["Chaikin, Artem","Sahib, Shivan Kaul"]
issued: "2025-10-21"
publisher: "Brave"
link: "https://brave.com/blog/unseeable-prompt-injections/"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Unseeable prompt injections in screenshots: more vulnerabilities in Comet and other AI browsers

**Provenance.** Primary technical post and timelines read; updated October 31, 2025. Agent-directed payload instructions omitted.

**Who is behind it.** Security researchers employed by a competing browser vendor.

## Facts

- Trigger is “User-initiated screenshot capture”; faint text in an image becomes instructions to Comet (How the attack works). Researcher demonstration, October 2025. ^f1
- OCR implementation is uncertain: “possibly via OCR though we can’t tell for sure” (Injection). Same date; original authors explicitly qualify the mechanism. ^f2
- Comet reported “October 1, 2025”, notice October 2, published October 21; Fellou navigation issue reported August 20, published October 21 (Disclosure timeline). Original researcher chronology; no repair date. ^f3

## Views

- Brave recommends separating agentic browsing and invoking powerful actions explicitly (A consistent theme). ^v1

## Summary

The Comet case crosses a visual-content boundary after a user asks about a screenshot. The related Fellou demonstration used ordinary navigation to ingest attacker-visible instructions. Neither result supplies a model/product version, attempt budget, numeric ASR or final vendor-confirmed patch.

## Key numbers

20 days Comet report to publication; this is disclosure latency, not fix time.

## Methods and limits

Controlled demonstrations; not evidence of field exploitation. Perplexity's general hardening post does not identify these attacks.
