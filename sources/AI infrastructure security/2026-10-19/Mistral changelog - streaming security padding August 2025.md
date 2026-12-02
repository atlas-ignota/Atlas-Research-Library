---
type: source
kind: webpage
title: "Changelog — August 27, 2025 streaming security update"
author: ["Mistral AI"]
issued: 2025-08-27
publisher: "Mistral AI"
link: "https://docs.mistral.ai/resources/changelogs"
accessed: 2026-10-19
tier: 3
areas: ["AI infrastructure security"]
topics: ["Encrypted LLM traffic analysis and padding"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mistral changelog — streaming security update

**Provenance.** Official Mistral API changelog, found following Microsoft's mitigation disclosure. Read the August 27 entry, with the year established by the 2025 navigation and surrounding model-release entries. This is a dated entry in a live changelog, not an independently archived historical snapshot.

**Who is behind it.** The affected inference provider's own engineering documentation. It is authoritative about the stated API change, but does not provide a measured post-fix privacy result.

## Facts

- The August 27, 2025 entry says "Added a new parameter p to the chunks streamed back by the Completion API" (August 27; ending period omitted outside the quote). It labels the change a security API update. Original dated provider record. ^f1
- The purpose is "to prevent token-length side-channel attacks, as reported by Microsoft researchers" (same entry). Original provider attribution; it identifies a mitigation deployment, not an independently measured elimination of all timing/size leakage. ^f2
- The entry warns of "strict parsing of the chunks" and says official SDK users are unaffected; `mistral-common` users may need "1.8.4 or higher" (same entry). Original compatibility information, August 2025. ^f3

## Views

- Mistral describes the field as a security mitigation. No confidence bound or residual leakage result is supplied. The Whisper Leak preprint separately reports Mistral fixes in September 2025; the more precise provider entry says August 27, so both records should be retained rather than collapsed. ^v1
