---
type: source
kind: report
title: "Facilities Instructions, Standards, and Techniques, Volume 6-4: Management of Protective Relay Settings"
author: ["Johnson, Wesley","Stauffer, James","Vallejo, Daniel","Chang, Bau","Westerdale, Matthew","Jackson, Richard","Bhandari, Rijan","Brown, Christopher","Stubitz, Joseph","Beckemeyer, Michael"]
issued: 2021-09-27
publisher: "U.S. Department of the Interior, Bureau of Reclamation, Power Resources Office"
link: "https://www.usbr.gov/power/data/fist/FIST_6-4_%281-2022%29.pdf"
report-number: "FIST 6-4; FIST 018; minor revisions January12,2022"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: codex-1
written-by: gpt-6 (Codex)
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Facilities Instructions, Standards, and Techniques, Volume 6-4: Management of Protective Relay Settings

**Provenance.** Official revised edition; read §§1–4 and database examples selectively. The URL's 2022 denotes minor revisions, not the original issue date. Found by following utility settings-management searches.

**Who is behind it.** Federal hydropower operator's engineering procedure. Bracket/bold conventions distinguish Reclamation requirements from guidance; this is not evidence of audited execution.

## Facts

- Reclamation uses a centralized RRD/ASPEN database for "documentation and version control" (§1.4,p.2). Original operator procedure, September2021/revised January2022. ^f1
- The manual warns that as-left settings "may not match the in-service setting entry" until records are updated (§1.4,p.2). Original process warning, same edition. ^f2
- Updating settings entails archiving the old entry, attaching the microprocessor relay's as-left file, updating validation date and engineering approval within "30 calendar days" of receiving documentation (§3.1.3,p.9). Original prescribed workflow. ^f3
- Historical information is "never deleted from the RRD" (§3.1.5,p.10); existing records should not be overwritten. Original retention requirement. ^f4

## Views

- Reclamation requires peer review by a protection engineer independent of developing the new/revised settings (§4.2,p.11), connecting retained files to engineering validation. ^v1

## Summary

The procedure distinguishes intended, pending, as-found, as-left, approved and archived versions. Retention and approval create traceability; a database status alone does not prove current field state.

## Key numbers

- 30-day approval clock starts on receipt of as-left documentation (f3).

## Methods and limits

No offline repository, recoverable firmware binary or post-cyberattack restore is specified in the reviewed sections. Appendices are examples, not audited results.
