---
type: "source"
kind: "report"
title: "Legal Process Guidelines: Government & Law Enforcement within the United States"
author: ["Apple"]
issued: "2025-10"
publisher: "Apple"
link: "https://www.apple.com/legal/privacy/law-enforcement-guidelines-us.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Compulsory evidence for incident investigations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Legal Process Guidelines: Government & Law Enforcement within the United States
**Provenance.** Live PDF dated Published October 2025, downloaded and read for preservation (§II.D), iCloud/ADP (§III.L), device extraction (§III.O) and relevant metadata/communications passages. This is the US guide; international process has a separate guide. No DOI/arXiv identifier shown.

**Who is behind it.** Apple's operational guidance states what it says it can provide and on what process. It is a party's public policy, not a judicial finding or response-time guarantee. The guide is product-specific and updateable.

## Facts
- For §2703(f) preservation Apple takes a "one-time data pull" of existing available requested data for 90 days, extendable once by 90 days (§II.D, PDF p.5). As of the October 2025 edition; original provider procedure. This is not continuous future capture. ^f1
- Apple does not retain the keys for customer end-to-end encrypted data. With ADP it "cannot decrypt certain iCloud content" including Photos, Drive, Backup and Notes (§III.L, PDF pp.13–14). Same edition; original provider capability claim. Email, contacts, calendars and limited metadata can still be available. ^f2
- Apple states it cannot extract typical sought data from iOS 8+ devices because it "does not possess the encryption key" (§III.O). Same edition; original provider claim, not proof no other actor can exploit a particular device. ^f3

## Views
- Apple's guide separates legally sufficient process from the information actually available. It provides no promise that preservation of an ADP account creates a decryptable copy. This is an interpretation of the inspected clauses, not an adjudicated preservation case. ^v1

## Summary
Apple accepts preservation requests for existing available customer data without presenting them as a decryption mechanism. Its stated process captures a one-time pull for ninety days, with a single additional ninety-day extension. New preservation requests and extensions have different handling. The document does not describe a live memory capture, continuing collection of future communications, or a method to reconstruct keys.

ADP changes the available content. The guide says Apple does not receive or retain the keys for end-to-end encrypted material and cannot decrypt several major iCloud categories protected by ADP. Other content, including email, contacts and calendars, remains potentially producible; account and connection information can also be available. Thus neither an encrypted-account label nor an order-complied statistic reveals how much plaintext an investigator received.

For confidential AI infrastructure this is a provider-policy analogy, not direct evidence of GPU preservation behavior. It supports asking separately what existing bytes are retained, what non-content records exist, who holds keys, whether retention outlasts key availability, and whether evidence can actually be read. The guide gives no ADP-specific guarantee that a preservation request retains all otherwise inaccessible ciphertext, and no deadline for successfully responding to every request.

## Key numbers
- Ninety days plus one ninety-day extension; one-time data pull (§II.D,p.5).
- iCloud connection/mail logs up to 25 days (§III.L,pp.13–14). Retention limits differ from preservation duration.

## Methods and limits
Self-reported current guide, read in specified sections. Issued is month-precision because no day is shown. No individual preservation outcome or confidential-computing guarantee.
