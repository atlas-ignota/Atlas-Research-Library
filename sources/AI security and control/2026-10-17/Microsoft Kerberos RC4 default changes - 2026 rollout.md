---
type: source
kind: webpage
title: "How to manage Kerberos KDC usage of RC4 for service account ticket issuance changes related to CVE-2026-20833"
author: ["Microsoft"]
issued: 2026-01-13
publisher: "Microsoft Support"
link: "https://support.microsoft.com/en-us/topic/how-to-manage-kerberos-kdc-usage-of-rc4-for-service-account-ticket-issuance-changes-related-to-cve-2026-20833-1ebcda33-720a-4da8-93c1-b0496e1910dc"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How to manage Kerberos KDC usage of RC4 for service account ticket issuance changes related to CVE-2026-20833

**Provenance.** Official technical update document found while checking whether Wyden's September 2025 complaint remained current. Read summary, timing, deployment guidance and exceptions. Original-publication field supplies the date, despite the redirected URL's 2025/11 path.

**Who is behind it.** Microsoft documenting a product change. Primary evidence for intended shipped behavior; independent installation, packet-level behavior and adoption were not tested in this run.

## Facts
- The page gives "Original publish date: January 13, 2026" (header). Original metadata; the current page incorporates later revisions. ^f1
- The April 14 enforcement phase changes the default to "AES-SHA1 only: 0x18" for KDC assumptions when service-account encryption types are unspecified (§Timing). As of the retrieved October 17, 2026 edition; original vendor behavior specification. ^f2
- July updates "will remove support for the registry subkey" used for the temporary rollout rollback (§July 2026 enforcement). Same edition; documented rollout milestone, not proof every organization installed it. ^f3

## Views
- Microsoft recommends updating, auditing compatibility, resolving dependencies and enforcing. It permits explicit account-level RC4 configuration and says pre-existing domain override values are not functionally changed (§Summary/Take action). ^v1

## Summary
The document supplies concrete later action after the September 2025 complaint: January auditing, April changed defaults with temporary rollback, and July removal of that rollback. Explicit RC4 configurations remain important exceptions, so the change is narrower than universal removal of RC4.

## Key numbers
- January 13 and April 14, 2026; July 2026 final phase (f1–f3).

## Methods and limits
Live documentation, not a customer-fleet measurement. It cannot establish that Ascension's particular configuration is remediated or that all Kerberoasting paths are closed. Do not equate the URL path, initial publication, later enforcement and installed adoption.
