---
type: "source"
kind: "post"
title: "Certificates stolen from Taiwanese tech-companies misused in Plead malware campaign"
author: ["Cherepanov, Anton"]
issued: "2018-07-09"
publisher: "ESET WeLiveSecurity"
link: "https://www.welivesecurity.com/2018/07/09/certificates-stolen-taiwanese-tech-companies-plead-malware-campaign/"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Certificates stolen from Taiwanese tech-companies misused in Plead malware campaign

## Provenance

Original discoverer analysis; read substantive article and indicator list from helper text. Paired with D-Link’s response notice. Stuxnet and BlackTech historical context is repeated from other publications and is not independently verified here.

## Who is behind it

Anton Cherepanov is identified by D-Link as an ESET senior malware researcher. ESET analyzed the suspicious files and notified the affected vendor; it also sells malware detection, so product visibility and attacker-skill framing have commercial incentives.

## Facts

- ESET’s systems detected suspicious files: "our systems marked several files as suspicious" (opening). Researchers then verified maliciousness and contacted D-Link. Neither detection nor contact is dated. Original discoverer account; as of July 9, 2018. ^f1

- The same certificate signed legitimate D-Link software and suspicious malware; ESET concludes "the certificate was likely stolen" (opening). This is explicitly an inference from signed artifacts, not a witnessed theft. Original analysis; as of July 9, 2018. ^f2

- ESET reports D-Link revoked its compromised certificate on "July 3, 2018" after being notified (opening). D-Link independently supplies that effective date in [[D-Link stolen signing certificates - Revocation and camera recovery]]. Original notification account, with vendor action reported secondhand; as of July 9, 2018. ^f3

- A different company’s certificate was revoked July 4, 2017, yet the group was "still using it to sign their malicious tools" (The malware). Continued signature production does not establish that clients accepted the signatures. Original researcher observation; as of July 9, 2018. ^f4

## Views

ESET argues that stolen signing identities can help malware appear legitimate and avoid suspicion (Why steal digital certificates?). This is a mechanism assessment grounded in analyzed samples; it provides no measured causal reduction in detection or quantified confidence. ^v1

## Summary

The useful discovery mechanism is external artifact analysis rather than an internal alarm on a key store. ESET found suspicious signed files, confirmed their malicious nature, compared their certificate with legitimate software and notified the affected vendor. D-Link’s own response supports the July 3 revocation date, although the precise discovery and notification timestamps remain absent.

The article also describes continued use of a separately revoked certificate. This is evidence that copying a signing secret allows the attacker to keep producing signatures after administrative revocation. Whether those signatures retain security value depends on the receiving software and its revocation checks; this article does not measure that endpoint.

Publishing indicators and certificate identifiers helps other defenders search for malicious artifacts. That is a transferable response practice for stolen weights only when a defender can identify copies or associated behavior reliably; fingerprints and exact hashes can lose coverage after modification. The source therefore supports an external-reporting and investigation exercise, not a claim that circulating artifacts become unusable after a notice.

## Key numbers

- D-Link effective revocation July 3, 2018; researcher publication July 9, six calendar days later (f3).

- Changing Information Technology certificate revocation July 4, 2017 predates the July 2018 observation of continued malicious signing by about one year (f4).

## Methods and limits

Selected malware samples from vendor telemetry. Theft mechanism inferred; undated first discovery/contact; no acceptance test on customer devices and no population-wide detection coverage.
