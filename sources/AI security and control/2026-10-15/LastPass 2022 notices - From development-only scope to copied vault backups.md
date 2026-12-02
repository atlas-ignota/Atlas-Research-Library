---
type: source
kind: post
title: "12-22-2022: Notice of Security Incident"
author: ["Toubba, Karim"]
issued: 2022-12-22
publisher: "LastPass"
link: "https://blog.lastpass.com/posts/notice-of-recent-security-incident"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 12-22-2022: Notice of Security Incident

**Provenance.** Read the preserved original August 25 post and September 15, November 30, December 22 updates. /posts/notice-of-security-incident contains substantially the same series; keep both URL versions here. Related March 2023 work already has its own library note.

**Who is behind it.** LastPass CEO, with Mandiant involved in investigation. Vendor's recovery and encryption assurances are not independently verified by this post.

## Facts

- August 25 reported no evidence of customer-data access; September 15 described investigation completion, still excluding customer data and encrypted vaults (dated updates). Quote: "no evidence". Original company accounts as of those dates. ^f1
- November 30 acknowledged access to "certain elements of our customers’ information" using information stolen in August (dated update). Original expanded account. ^f2
- December 22 disclosed a copied "backup of customer vault data", including unencrypted URLs and encrypted sensitive fields (What Information Was Accessed). Original more specific disclosure; not proof of plaintext-vault access. ^f3

## Views

- Toubba argues encryption protects stronger master passwords and advises additional action for weaker settings (December 22, customer advice). Conditional provider assessment, not a measured cracking result. ^v1

## Summary

Customer-information access was acknowledged 97 calendar days after August 25; detailed vault-backup copying after 119. Relative to September 15 completion, the intervals are 76 and 98 days. [[LastPass UK penalty notice - ICO 2025]] reconstructs an overlapping second foothold and AWS evidence rather than a wholly new post-response attack. Separate environment boundaries explain why the provider continued to characterize the first development incident as customer-data-free.

## Key numbers

- August 25→November 30: 97 days; →December 22: 119 days (^f1–^f3).

## Methods and limits

Continuation/linked compromise, not a precise increased customer-count estimate. AWS's December 15 confirmation, documented by ICO, preceded December 22 detail by seven days.
