---
type: source
kind: report
title: "Statement about Cyberattack in Poland, 29th December 2025"
author: ["Hitachi Energy PSIRT"]
issued: 2026-01-30
publisher: "Hitachi Energy"
link: "https://publisher.hitachienergy.com/preview?DocumentID=8DBD000236&LanguageCode=en&DocumentPartId=&Action=Launch"
report-number: "8DBD000236, revision 1"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Statement about Cyberattack in Poland, 29th December 2025

**Provenance.** Original OEM notification found in Hitachi's [alerts index](https://www.hitachienergy.com/africa/en/products-and-solutions/cybersecurity/alerts-and-notifications); read complete three-page PDF retrieved through the publisher's public document API after the preview returned a JavaScript shell. Header verifies revision 1, FINAL, January 30, 2026 and TLP:CLEAR.

**Who is behind it.** Hitachi Energy's product security team; collaborated with CERT Polska. The affected manufacturer has direct product expertise and a commercial interest in distinguishing deployment failures from product vulnerabilities.

## Facts

- Hitachi confirms affected RTU560 and Relion 650 v1.1 products; deployment used default credentials and lacked recommended security features (printed p.2, Summary / Root Cause Analysis). Quote: "configured with default credentials". Original OEM statement, January 30, 2026, referring to the December 29 incident and CERT's investigation. ^f1
- Relion 650 v1.1 was in limited lifecycle; the footnote specifies that no new features, defect fixes or "security patching is provided anymore" (p.3, footnote 1). Original OEM support-policy statement, as of January 30, 2026; continued support does not imply continuing security patches. ^f2

## Views

- Hitachi asserts "there were no vulnerabilities exploited on the affected products" (p.2, Summary). Preserve as the OEM's incident finding. CERT's hypothetical secure-update-bypass discussion does not establish that bypass was used; this statement does not deny vulnerable upstream firewalls. ^v1
- It recommends current RTU firmware, 13.8.1 as of publication, and enabling Secure Update (p.2, RTU Specific Mitigations). This is advice, not evidence that operators actually reflashed devices or restored communications that way. ^v2

## Summary

The notification corroborates affected product families and insecure deployments. It narrows the mechanism claim to unauthorized access/modification without exploitation of a product vulnerability. It does not supply a field-device inventory or recovery history.

## Key numbers

Four RTU560 firmware versions identified: 12.6.6.0, 12.7.3.0, 13.1.1.0 and 13.5.2.0 (p.2). These are versions, not device counts.

## Methods and limits

Manufacturer statement without underlying forensic artifacts; no repair times, replacement totals or completed firmware-recovery record.

## Full-text availability

No library reproduction: p.1 says "This document and parts hereof must not be reproduced or copied without written permission from Hitachi Energy" and also restricts imparting contents to third parties. TLP:CLEAR does not remove this document-specific notice.
