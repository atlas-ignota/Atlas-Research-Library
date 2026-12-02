---
type: source
kind: post
title: "The DigiNotar Debacle, and what you should do about it"
author: ["ioerror"]
issued: 2011-09-01
publisher: "The Tor Project"
link: "https://blog.torproject.org/diginotar-debacle-and-what-you-should-do-about-it/"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The DigiNotar Debacle, and what you should do about it

**Provenance.** Contemporary affected-party account, fetched and read through the article body; comments excluded. Found while checking whether an outsider actually tested an operator's response assurance.

**Who is behind it.** Tor Project author ioerror, an affected service and browser distributor. An unnamed DigiNotar telephone contact supplies the assurance; Tor's own observations and judgments are distinguishable from that secondhand statement. The article uses adversarial rhetoric and includes rumors elsewhere, which are not evidence here.

## Facts

- Tor reports a DigiNotar contact assured it known fraudulent certificates were "revoked by OCSP server" (The attack). As of 1 September 2011; Tor's original account of the conversation, not a published recording or direct OCSP result. ^f1
- DigiNotar supplied serials for "twelve certificates" but no certificate copies (The attack). Same date; original affected-party account; serials and expiry dates came from the operator's spreadsheet. ^f2

## Views

- After inspecting CRLs, ioerror disputed that the Tor certificates had been revoked during their validity, but acknowledged possible omission "after they have expired" (The attack). This is an attributed contemporary assessment, with an explicit evidentiary caveat. CRL absence does not establish OCSP nonrevocation; this is not a proven contradiction of the operator's specific OCSP claim. ^v1
