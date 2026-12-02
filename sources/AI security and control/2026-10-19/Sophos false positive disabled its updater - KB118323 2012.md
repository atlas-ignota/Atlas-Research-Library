---
type: source
kind: webpage
title: "Fixing Sophos AutoUpdate after required files were deleted or moved by Sophos Anti-Virus due to a false positive"
author: ["Sophos"]
issued: 2012-11-26
publisher: "Sophos Knowledgebase"
link: "http://www.sophos.com/en-us/support/knowledgebase/118323.aspx"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Fixing Sophos AutoUpdate after required files were deleted or moved by Sophos Anti-Virus due to a false positive

**Provenance.** Sophos KB118323, updated November 26, 2012; complete seven-page preserved PDF read at [school-hosted mirror](https://s3.amazonaws.com/scschoolfiles/1236/fixissues.pdf). Original support route is unavailable. PDF page locations checked against the document's physical pages.

**Who is behind it.** Vendor-authored recovery instructions, preserved by a third party; provenance is weaker than a live vendor copy. No named author or independent review.

## Facts

- Cleanup left "files needed by Sophos AutoUpdate being deleted or moved" (PDF p. 1, Issue). Original vendor account, as of the document revision. Original vendor account revised November 26, 2012. ^f1
- This required a configuration other than "Deny access only" (PDF p. 1, note); the damaged updater was "hampering remediation efforts" (Cause). These are action-scope and repair-path limits. Original vendor account revised November 26, 2012. ^f2
- The script restores moved files, "but not the deleted files" (PDF p. 5, Technical Information). Sophos's own updater installation is separately repaired even after deletion. Original vendor account revised November 26, 2012. ^f3

## Views

- Sophos recommends testing its recovery script on a few machines before fleet deployment (PDF p. 5, step 6). ^v1

## Summary

False-positive cleanup broke the protection product's own update mechanism. Repair combines corrected detection data, replacement Sophos files, and log-driven restoration. Moved files and deleted third-party files have different recovery prospects; clearing alerts is another separate operation.

## Methods and limits

Recovery documentation, not a quantitative incident review. The revision date is not an incident-start date. No fleet denominator, outage duration, or whole-application restoration guarantee.
